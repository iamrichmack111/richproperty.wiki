# Troubleshooting

## Port 8035 is already allocated

Find the owner:

```bash
docker ps --filter publish=8035 \
  --format 'table {{.Names}}\t{{.Ports}}\t{{.Status}}'
```

Remove only the stale application container, not data volumes.

## PostgreSQL exits immediately

Inspect:

```bash
docker compose logs --tail=100 postgres
```

Do not delete the database volume as a first troubleshooting step.

## GIS map loads but no properties appear

Check:

- selected county
- current viewport
- minimum score
- absentee-only filter
- browser console
- `/api/map/search` response geometry

## Google Maps opens an error

Verify the running version is current:

```bash
curl -s http://localhost:8035/health
```

## CI fails because `.env` is missing

CI should create it from:

```text
.env.example
```

before running:

```bash
docker compose config
```
