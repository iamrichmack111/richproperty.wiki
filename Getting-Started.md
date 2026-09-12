# Getting Started

## Clone

```bash
git clone git@github.com:iamrichmack111/richproperty.git
cd richproperty
```

## Configure

```bash
cp .env.example .env
```

## Start the platform

```bash
docker compose build
docker compose up -d
```

## Verify health

```bash
curl -s http://localhost:8035/health | python3 -m json.tool
```

Open the dashboard:

```text
http://localhost:8035
```

Open GIS Explorer:

```text
http://localhost:8035/map
```

## Containers

```bash
docker compose ps -a
```

Follow logs:

```bash
docker compose logs -f api
docker compose logs -f worker
docker compose logs -f refresher
docker compose logs -f postgres
```

## Persistent data warning

Do not run:

```bash
docker compose down -v
```

unless deleting the persistent RichProperty database is intentional.
