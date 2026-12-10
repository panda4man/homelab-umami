# Umami on VM 201

Self-hosted Umami analytics for the public sites. Runs on VM 201 (`docker-public`, DMZ VLAN 60,
`192.168.60.10`), deployed by Dokploy (remote server `pve2-docker-public`) from this repo on Gitea.

Moved from Unraid (Dockge) on 2026-12-10, HOMELAB-78. Full design: `proxmox` repo,
`docs/runbooks/pve2-vm201-docker-public.md`.

## How it is reached

| Who | Path |
| --- | --- |
| Public sites (portfolio, sword-and-trowel, chainbreakers) | Same-origin: each site's nginx proxies `/assets/m.js` and `/assets/api/send` to `http://umami:3000` over the external internal-only network `homelab_analytics`. |
| Dashboard (LAN only) | `http://umami.homelab` → pi5 Caddy → `192.168.60.10:3000` (firewall rule A3 allows only pi5). |
| Internet | Nothing. No tunnel hostname, no port forward. |

PostgreSQL is only on the internal `backend` network, with no published port. Only `umami`
joins `homelab_analytics`, never `postgres`.

## Secrets

Not in git, not in Dokploy, not in a `.env` beside the compose file. On VM 201:

```text
/opt/secrets/umami/          ubuntu:ubuntu 0700
├── umami.env               APP_SECRET, DATABASE_URL   0600
└── postgres.env            POSTGRES_PASSWORD          0600
```

Create them once (prints nothing; both files get the same DB password):

```bash
sudo install -d -o ubuntu -g ubuntu -m 0700 /opt/secrets/umami
( umask 077
  pw=$(openssl rand -hex 32); app=$(openssl rand -hex 32)
  printf 'POSTGRES_PASSWORD=%s\n' "$pw" > /opt/secrets/umami/postgres.env
  printf 'APP_SECRET=%s\nDATABASE_URL=postgresql://umami:%s@postgres:5432/umami\n' "$app" "$pw" > /opt/secrets/umami/umami.env )
```

Hex values on purpose: the password sits inside a URL. Escrow both files in the password manager.

`POSTGRES_PASSWORD` is only applied when the data volume is first initialised. To rotate it later,
`ALTER USER umami PASSWORD '...'` inside postgres, then update both files and redeploy.

## Dokploy

- Compose service, server **`pve2-docker-public`** (chosen at creation, cannot change later).
- Git `ssh://git@192.168.50.46:2222/aclinton/<this repo>.git`, branch `main`, compose path
  `./docker-compose.yml`, read-only deploy key.
- No environment variables, no domains.

Prerequisite on VM 201: `docker network create --internal homelab_analytics` (already done).

## Data

PostgreSQL data is the named volume `homelab-umami-pgdata`, not a path in the repo: Dokploy
re-clones the repo on every deploy.

Restore a logical dump (custom format) into a fresh deploy, with umami stopped:

```bash
docker stop <project>-umami-1
docker exec -i <project>-postgres-1 pg_restore -U umami -d umami --clean --if-exists --no-owner < umami.dump
docker start <project>-umami-1
```

## Backups

- VM level: vzdump of VM 201.
- Logical: `pg_dump -Fc` from the postgres container. Scheduling it from homelab-backup needs its own
  firewall rule (not decided yet).

A physical data restore needs the same PostgreSQL major version (15). Do not change the `postgres:15`
line during a restore.

## Updates

Images are pinned; never use `latest`.

1. Take a `pg_dump -Fc` first.
2. Read the Umami release notes for database migrations.
3. Change only the intended image tag, commit, push, redeploy in Dokploy.
4. Check the heartbeat, dashboard login and a test pageview from one site.

PostgreSQL patch releases within 15 can reuse the volume. A major upgrade needs dump and restore.

## Routine checks (on VM 201)

```bash
docker ps --filter name=umami
docker logs --tail 100 <project>-umami-1
curl --fail http://192.168.60.10:3000/api/heartbeat
docker system df -v | grep homelab-umami-pgdata
```
