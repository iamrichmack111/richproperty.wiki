# Background Synchronization

RichProperty synchronizes county records in resumable batches.

## Why resumable synchronization?

A county dataset can contain many thousands of parcels. Repeatedly restarting from the first page wastes time and county-service requests.

RichProperty stores synchronization state such as:

- county
- next offset
- cycle count
- last batch size
- total processed
- last error
- timestamps

## Services

The refresher handles scheduled county refresh work.

The worker processes asynchronous jobs.

Inspect:

```bash
docker compose logs -f refresher
docker compose logs -f worker
```

## Future improvements

Roadmap work includes:

- source schema monitoring
- geometry caching
- stronger rate-limit handling
- persistent PostGIS geometry
- improved incremental change detection
