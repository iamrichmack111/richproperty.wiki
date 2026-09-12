# API and Operations

## Health

```bash
curl -s http://localhost:8035/health | python3 -m json.tool
```

## Container state

```bash
docker compose ps -a
```

## API logs

```bash
docker compose logs -f api
```

## PostgreSQL logs

```bash
docker compose logs -f postgres
```

## Redis

```bash
docker compose logs -f redis
```

## Worker

```bash
docker compose logs -f worker
```

## County refresher

```bash
docker compose logs -f refresher
```

## GIS endpoint

```text
/map
```

## Example property map API workflow

The interactive explorer sends the visible map bounding box to RichProperty, which queries the corresponding official county geometry service and returns locally matched properties as GeoJSON.
