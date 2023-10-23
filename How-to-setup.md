# Intro
This guide will help you setup a local environment where you can create subsidies in loket with a local producer-consumer delta sync. It's a short version of the [How to setup producer-consumer locally](https://github.com/lblod/app-digitaal-loket/wiki/How-to-setup-producer%E2%80%90consumer-locally) guide with some extra additions for the file sync.

# Config of app-digitaal-loket - Producer side
First make sure to create the docker network `deltas-sync` by running `docker network create deltas-sync`

While changes haven't been merged to main, use the following snippet for the `docker-compose.override.yml`

```
networks:
  deltas-sync:
    external:
      name: deltas-sync

services:
  # You want to add the identifier to the deltas-sync network
  # In the delta-sync network this will alias the identifier as: "producer-identifier"
  identifier:
    networks:
      deltas-sync:
        aliases:
          - producer-identifier
      default:
        aliases:
          - identifier

  delta-producer-publication-graph-maintainer-subsidies:
    environment:
      WAIT_FOR_INITIAL_SYNC: 'false' # dont preform an initial sync, just start ingesting data from now()
      KEY: "subsidy-key" # the key that protects the publication endpoint from unauthorized access

  delta-files-share:
    image: wolfderechter/file-share-sync-service:latest
    volumes:
      - ./data/files:/share
      - ./data/files/subsidies:/data # used to access the meta ttl files

  # OPTIONAL: allows you to access the frontend on port 99
  loket:
    ports:
      - "99:80"

  # OPTIONAL: allows you to inspect healing/dump jobs on port 85
  dashboard:
    ports:
      - "85:80"

```

And add this snippet to the dispatcher.ex

```
  match "/job-initiator/*path" do
    forward conn, path, "http://delta-producer-background-jobs-initiator-subsidies/"
  end
```

Start the producer with `docker-compose -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.override.yml up -d`

# Config of app-subsidiedatabank - Consumer side

Add the following `docker-compose.override.yml`:
```
services:
  subsidies-consumer:
    environment:
      BATCH_SIZE: "500"
      DCR_SYNC_BASE_URL: 'http://producer-identifier'
      DCR_DISABLE_INITIAL_SYNC: "false" # We want to ingest all data from the start.
      DCR_WAIT_FOR_INITIAL_SYNC: "true" # The service will not start ingesting until the initial sync is done. We want to wait.
      DCR_SECRET_KEY: "subsidy-key" # This has to match the one one the producer side!!
      DCR_SYNC_LOGIN_ENDPOINT: "http://producer-identifier/sync/subsidies/login" # login endpoint. Check the dispatcher of loket
      DCR_START_FROM_DELTA_TIMESTAMP: "2023-01-01" # doesn't really matter for us 
    networks:
      - default
      - deltas-sync

networks:
  deltas-sync:
    external:
      name: deltas-sync

```

Before starting the consumer, make sure to run the [initial sync](https://github.com/lblod/app-subsidiedatabank/wiki/How-to-setup#initial-sync-process) commands.

# Start the frontend-subsidiedatabank
We are currently using 2 branches while finishing the detail view:
 - the `backup/subsidy-detailview` is the original branch we are aiming to keep working on
 - the `subsidy-detailview` branch is a direct copy of loket which can be useful to verify if things are working 

So just run either one of the branches with `ember serve --proxy http://localhost:81`

# initial sync process
Before starting the consumer, we need to run an intial sync with these commands, make sure to keep an eye on `subsidie-publication-graph-maintainer` logs after each request before doing the next to confirm the previous step has finished:

1. REMOVE INITIAL-SYNC:
```
curl --location --request DELETE 'http://localhost:90/job-initiator/initial-sync-jobs' \
--header 'Accept: application/ld+json' \
--data-raw ''
```

2. START NEW INITIAL SYNC
```
curl --location --request POST 'http://localhost:90/job-initiator/initial-sync-jobs' \
--header 'Accept: application/ld+json' \
--data-raw ''
```

3. CREATE DUMP FILE
```
curl --location --request POST 'http://localhost:90/job-initiator/dump-publication-graph-jobs' \
--header 'Content-Type: application/vnd.api+json'
```


# Start fresh

While developing it can be useful to start fresh again, a possible workflow:

First remove everything in `app-subsidiedatabank` by doing a `docker compose down -v --remove-orphans` and remove the `/data` folder, followed by a `git restore ./data`.

In the producer side you will also want to re-run the [initial sync](https://github.com/lblod/app-subsidiedatabank/wiki/How-to-setup#initial-sync-process) commands.

# Check if everything works

Finally you can visit loket [http://localhost:99](http://localhost:99) and create a few subsidies. After a minute these subsidies will start syncing over to subsidiedatabank. 

You should be seeing these subsidies in the frontend [http://localhost:81](http://localhost:81). The meta ttl files should be appearing in `/data/subsidies/meta-files/`, `/data/subsidies/tailored-meta-files/` and the attachments files in `/data/files/`. 

If these files and/or subsidies did not appear after a few minutes something went wrong. For the files you should check the logs of the `app-subsidiedatabank-subsidies-consumer` container