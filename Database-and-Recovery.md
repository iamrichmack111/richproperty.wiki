# Database and Recovery

## Backup

```bash
mkdir -p db-backups

docker compose exec -T postgres \
  pg_dump -U richproperty -d richproperty \
  > db-backups/richproperty-$(date +%Y%m%d-%H%M%S).sql
```

## Persistent volumes

RichProperty data is designed to survive application-container recreation.

Do not use:

```bash
docker compose down -v
```

unless volume deletion is intentional.

## Invalid checkpoint recovery

If PostgreSQL reports:

```text
invalid checkpoint record
PANIC: could not locate a valid checkpoint record
```

make a raw volume backup before using `pg_resetwal`.

`pg_resetwal` is a last-resort recovery mechanism and can discard transaction information near the crash point.

After recovery, immediately create a logical `pg_dump` and inspect important records.
