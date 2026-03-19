<div align="center">
    <h1><b>Docmost</b></h1>
    <p>
        Open-source collaborative wiki and documentation software.
        <br />
        <a href="https://docmost.com"><strong>Website</strong></a> | 
        <a href="https://docmost.com/docs"><strong>Documentation</strong></a> |
        <a href="https://twitter.com/DocmostHQ"><strong>Twitter / X</strong></a>
    </p>
</div>
<br />

## Getting started

To get started with Docmost, please refer to our [documentation](https://docmost.com/docs) or try our [cloud version](https://docmost.com/pricing) .

## Features

- Real-time collaboration
- Diagrams (Draw.io, Excalidraw and Mermaid)
- Spaces
- Permissions management
- Groups
- Comments
- Page history
- Search
- File attachments
- Embeds (Airtable, Loom, Miro and more)
- Translations (10+ languages)

### Screenshots

<p align="center">
<img alt="home" src="https://docmost.com/screenshots/home.png" width="70%">
<img alt="editor" src="https://docmost.com/screenshots/editor.png" width="70%">
</p>

## Trial setup with Docker and Caddy

The quickest way to run Docmost with HTTPS is to add [Caddy](https://caddyserver.com/) as a reverse proxy alongside the default Docker Compose services. Caddy automatically provisions and renews TLS certificates via Let's Encrypt — no manual cert management needed.

**Prerequisites:** a domain pointing at your server and ports 80/443 open.

**`Caddyfile`** (place next to `docker-compose.yml`):

```
your.domain.com {
    reverse_proxy docmost:3000
}
```

**`docker-compose.yml`** — add Caddy as a service and update `APP_URL`, then remove the direct port mapping from `docmost` (Caddy handles ingress):

```yaml
services:
  docmost:
    image: docmost/docmost:latest
    depends_on:
      - db
      - redis
    environment:
      APP_URL: 'https://your.domain.com'
      APP_SECRET: 'REPLACE_WITH_LONG_SECRET'
      DATABASE_URL: 'postgresql://docmost:STRONG_DB_PASSWORD@db:5432/docmost'
      REDIS_URL: 'redis://redis:6379'
    # no ports: block — Caddy handles ingress
    restart: unless-stopped
    volumes:
      - docmost:/app/data/storage

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config

  db:
    image: postgres:18
    environment:
      POSTGRES_DB: docmost
      POSTGRES_USER: docmost
      POSTGRES_PASSWORD: STRONG_DB_PASSWORD
    restart: unless-stopped
    volumes:
      - db_data:/var/lib/postgresql

  redis:
    image: redis:8
    command: ["redis-server", "--appendonly", "yes", "--maxmemory-policy", "noeviction"]
    restart: unless-stopped
    volumes:
      - redis_data:/data

volumes:
  docmost:
  db_data:
  redis_data:
  caddy_data:
  caddy_config:
```

Start everything with:

```bash
docker compose up -d
```

Caddy will obtain a certificate on first startup. All data is stored in Docker-managed volumes — suitable for a trial but not for VM portability (see the Linode section below for that).

## Deploying on Linode (persistent storage)

Docmost has two storage concerns: **file attachments** and **Postgres** (all document content). Redis is transient and safe to lose.

### Option A: Linode Object Storage (recommended — app stays stateless)

Set these env vars on the `docmost` service and remove its named volume:

```yaml
environment:
  STORAGE_DRIVER: 's3'
  AWS_S3_ACCESS_KEY_ID: 'your-access-key'
  AWS_S3_SECRET_ACCESS_KEY: 'your-secret-key'
  AWS_S3_BUCKET: 'your-bucket-name'
  AWS_S3_REGION: 'us-east-1'                          # match your bucket's region
  AWS_S3_ENDPOINT: 'https://us-east-1.linodeobjects.com'
  AWS_S3_FORCE_PATH_STYLE: 'true'
  AWS_S3_URL: 'https://your-bucket.us-east-1.linodeobjects.com'
```

Postgres still runs in Docker. To migrate between VMs, dump and restore:

```bash
# on old VM
docker exec docmost-db-1 pg_dump -U docmost docmost | gzip > backup.sql.gz

# on new VM (after postgres container is running)
gunzip -c backup.sql.gz | docker exec -i docmost-db-1 psql -U docmost docmost
```

### Option B: Linode Block Storage (bind-mount, detach and reattach)

Replace named volumes with bind mounts pointing at the mounted block volume (`/mnt/blocks`):

```yaml
services:
  docmost:
    volumes:
      - /mnt/blocks/docmost:/app/data/storage
  db:
    volumes:
      - /mnt/blocks/postgres:/var/lib/postgresql
```

Remove the `volumes:` section at the bottom of the compose file. When moving VMs, detach the block volume from the old Linode and attach it to the new one at `/mnt/blocks` before starting the containers.

### Important: APP_SECRET

`APP_SECRET` is used for JWT signing. Store it outside the VM (e.g. in a password manager or secrets store) and reuse the same value on rebuild — losing it invalidates all active sessions.

### License
Docmost core is licensed under the open-source AGPL 3.0 license.  
Enterprise features are available under an enterprise license (Enterprise Edition).  

All files in the following directories are licensed under the Docmost Enterprise license defined in `packages/ee/License`.
  - apps/server/src/ee
  - apps/client/src/ee
  - packages/ee

### Contributing

See the [development documentation](https://docmost.com/docs/self-hosting/development)

## Thanks
Special thanks to;

<img width="100" alt="Crowdin" src="https://github.com/user-attachments/assets/a6c3d352-e41b-448d-b6cd-3fbca3109f07" />

[Crowdin](https://crowdin.com/) for providing access to their localization platform.


<img width="48" alt="Algolia-mark-square-white" src="https://github.com/user-attachments/assets/6ccad04a-9589-4965-b6a1-d5cb1f4f9e94" />

[Algolia](https://www.algolia.com/) for providing full-text search to the docs.

