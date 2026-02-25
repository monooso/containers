# Containers

Docker Compose services for local development. Things I need running locally, but don't want installed directly on my machine.

## Services

### PostgreSQL

Local PostgreSQL 18 instance.

- **Port:** 5432
- **User:** `postgres`
- **Password:** `postgres`

```sh
cd postgres
docker compose up -d
```

### RustFS

S3-compatible object storage, powered by [RustFS](https://github.com/rustfs/rustfs).

- **S3 API port:** 9000
- **Console port:** 9001

```sh
cd rustfs
docker compose up -d
```

## Licence

[AGPL-v3](LICENSE)
