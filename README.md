# Umami on Unraid

A Dockge-managed Umami stack for tracking multiple sites. Umami is exposed
publicly through the existing Cloudflare Tunnel container on Unraid, reached
over the shared `homelab_stack` docker network. PostgreSQL remains isolated
on an internal Docker network, with no published port at all.

## Layout on Unraid

Install the project as:

```text
/mnt/user/appdata/dockge/stacks/homelab-umami/
├── docker-compose.yml
├── .env
└── data/
    └── postgres/
```

The PostgreSQL bind mount is relative to `docker-compose.yml`, so its data remains
inside the Dockge stack directory. No named volumes or paths outside the stack
are used.

## Prerequisites

- Dockge is configured with `/mnt/user/appdata/dockge/stacks` as its stacks
  directory.
- The external Docker networks already exist. `homelab_stack` is the network
  the `cloudflared` tunnel container and other public-serving sites use;
  `homelab_analytics` is the shared network other services use to reach Umami
  directly by container name:

  ```sh
  docker network inspect homelab_stack >/dev/null 2>&1 ||
    docker network create homelab_stack

  docker network inspect homelab_analytics >/dev/null 2>&1 ||
    docker network create homelab_analytics
  ```

- The Cloudflare Tunnel container (`cloudflared`) is already running on
  Unraid and attached to `homelab_stack`.
- No port is forwarded through the router for this stack. Umami is never
  bound to a LAN-reachable address; the tunnel reaches it by container name
  over the internal docker network.

## First deployment

From `/mnt/user/appdata/dockge/stacks/homelab-umami`:

1. Create the runtime environment file:

   ```sh
   cp .env.example .env
   chmod 600 .env
   ```

2. Generate URL-safe secrets and place the resulting values in `.env`:

   ```sh
   openssl rand -hex 32
   openssl rand -hex 32
   ```

   Use one value for `APP_SECRET` and the other for `POSTGRES_PASSWORD`.

3. Prepare the database directory:

   ```sh
   mkdir -p data/postgres
   chmod 700 data/postgres
   ```

   The PostgreSQL image initializes ownership on first startup. If Unraid
   prevents that change, set the directory owner to UID/GID `70:70`.

4. Validate and deploy:

   ```sh
   docker compose config --quiet
   docker compose pull
   docker compose up -d
   docker compose ps
   ```

   These operations can also be run from Dockge.

5. Confirm the heartbeat returns successfully:

   ```sh
   curl --fail http://127.0.0.1:3000/api/heartbeat
   ```

6. `UMAMI_BIND_ADDRESS` defaults to `127.0.0.1`, so port 3000 is not reachable
   from the LAN at all — only from Unraid itself and from other containers on
   `homelab_stack`. To sign in for the first time and change the initial
   credentials (`admin` / `umami`), either:

   - Open an SSH tunnel from your workstation:
     `ssh -L 3000:127.0.0.1:3000 UNRAID_HOST`, then browse to
     `http://127.0.0.1:3000`, or
   - Complete the Cloudflare Tunnel setup below first, then sign in through
     the public hostname.

   Change the password immediately either way.

## Cloudflare Tunnel

Umami is reached through the Cloudflare Tunnel container (`cloudflared`)
already running on Unraid, not through a published host port. Both are
attached to the external `homelab_stack` network, so the tunnel reaches
Umami by container name.

In the Cloudflare Zero Trust dashboard, add a **Public Hostname** entry on
the existing tunnel:

- **Subdomain/hostname**: the analytics hostname (e.g.
  `analytics.yourdomain.com`)
- **Service**: `http://umami:3000`

No LAN IP, port forward, or reverse proxy container is needed — this mirrors
how the tunnel already exposes your other public-serving sites.

After the hostname is added, verify:

```sh
curl --fail https://ANALYTICS_HOSTNAME/api/heartbeat
```

TLS, HTTP security headers, and DNS are handled by Cloudflare at the edge.

## Add websites

Create one website entry in Umami for each site. Each entry receives a unique
website ID. Add the tracker to the corresponding site:

```html
<script
  defer
  src="https://ANALYTICS_HOSTNAME/script.js"
  data-website-id="WEBSITE_ID"
></script>
```

All sites use the same Umami service; their website IDs keep analytics
separate. Confirm each site records a test page view before considering the
deployment complete.

## Backup and restore

The existing appdata backup is the backup mechanism for this stack. It must:

1. Stop Umami.
2. Stop PostgreSQL and wait for it to exit cleanly.
3. Copy the complete `homelab-umami` directory, including `.env`.
4. Restart PostgreSQL and then Umami.

The 60-second PostgreSQL shutdown grace period allows active writes to finish.
Check for `database system is shut down` in the PostgreSQL logs during the
first backup:

```sh
docker compose logs postgres
```

Do not treat a copy taken while PostgreSQL is running as a valid backup.

To test a restore:

1. Stop the stack.
2. Rename the current stack directory instead of deleting it.
3. Restore the complete directory from QNAP.
4. Confirm `.env` is present with mode `600`.
5. Start PostgreSQL first and inspect its logs:

   ```sh
   docker compose up -d postgres
   docker compose logs --tail=100 postgres
   ```

6. Start Umami and confirm historical analytics:

   ```sh
   docker compose up -d
   ```

A physical PostgreSQL data backup must be restored with the same PostgreSQL
major version. Keep the `postgres:15` image line unchanged during a restore.

## Updates

Images use explicit versions; do not replace them with `latest`.

Before an update:

1. Complete and verify a QNAP backup.
2. Review the Umami release notes and database migration notes.
3. Change only the intended image version in `docker-compose.yml`.
4. Pull and recreate the stack:

   ```sh
   docker compose pull
   docker compose up -d
   docker compose ps
   ```

5. Verify the heartbeat, login, and collection from at least one site.

PostgreSQL patch releases within major version 15 can use the existing data
directory. A PostgreSQL major upgrade requires a logical dump/restore or
`pg_upgrade`; never point a new major version directly at this directory.

## Routine checks

```sh
docker compose ps
docker compose logs --tail=100 umami postgres
docker stats --no-stream
du -sh data/postgres
curl --fail https://ANALYTICS_HOSTNAME/api/heartbeat
```

Increase the memory or CPU limits in `.env` only when metrics show sustained
pressure. Session replay should remain disabled unless its additional storage
and privacy implications are explicitly accepted.
