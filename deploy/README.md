# cost-tracking-family — VPS deploy

This app does **not** bind public ports. The public proxy (`edge-nginx`) reaches `cost-tracking-backend:3000` and `cost-tracking-frontend:80` by those unique names on the external Docker network `edge`. HTTP Basic Auth still applies at the proxy. Frontend nginx serves the SPA only; it does not proxy `/api`.

App containers also join a private compose-owned network named `family_internal` (this project's default). They do **not** join the shared `quickdish_default` network.

A normal `docker compose -f docker-compose-prod.yml up -d` applies compose and network membership changes (Compose recreates the app containers). Do **not** run `down` or `down -v`: container names, the named volume `sqlite_data`, and WAL SQLite files must stay.

## Prerequisites

1. External Docker network `edge` exists on the VPS. Create it once before this compose is used in production:

   ```bash
   docker network create edge
   ```

   `docker compose up` fails if `edge` is missing (`external: true`). Skip this command if the network already exists. Compose creates `family_internal` itself; do not create it by hand.
2. DNS: **A** record **`family.ai-eos.it`** → same VPS IP as QuickDish. Apex **`ai-eos.it`** and **`www`** stay on that IP and serve AEOS.
3. Docker Compose v2 on the VPS.
4. Repo on the server (compose needs this project + the external `edge` network).

## Architecture

```
Internet :80/:443
        │
   edge-nginx (public proxy on Docker network `edge`)
        │
        ├── resolves unique container names on `edge`
        ├── family containers join family_internal AND edge
        ├── family public host + Basic Auth
        │       ├── /api/ → cost-tracking-backend:3000
        │       └── /     → cost-tracking-frontend:80
        │                   └── SQLite volume sqlite_data
        └── other hostnames on this proxy are out of scope for this compose
```

## 1 — Create Basic Auth password (QuickDish deploy)

On the VPS, in the **QuickDish** `deploy/` directory:

```bash
cd /path/to/QuickDish/deploy

# Install apache2-utils if needed (htpasswd)
sudo apt-get install -y apache2-utils

htpasswd -c nginx/.htpasswd-family family
# Enter a strong shared family password when prompted.
# To add another user later (without -c): htpasswd nginx/.htpasswd-family otheruser
```

`nginx/.htpasswd-family` is gitignored. Compose mounts it into `nginx-proxy`.

## 2 — Start the family app

```bash
cd /path/to/cost-tracking-family/deploy
docker compose -f docker-compose-prod.yml up -d --build
```

Confirm containers are on `family_internal` and `edge`, and not on the shared network:

```bash
docker network inspect family_internal --format '{{range .Containers}}{{.Name}} {{end}}'
docker network inspect edge --format '{{range .Containers}}{{.Name}} {{end}}'
# both should list cost-tracking-backend and cost-tracking-frontend
docker network inspect quickdish_default --format '{{range .Containers}}{{.Name}} {{end}}'
# must NOT list cost-tracking-backend or cost-tracking-frontend
```

## 3 — Enable family routing on nginx (HTTP bootstrap)

Create Basic Auth (step 1), then apply the **family overlay** so QuickDish nginx mounts the family config without changing the base compose for other hosts:

```bash
cd /path/to/QuickDish/deploy

# Optional in deploy/.env (default is family.http-bootstrap.conf):
# FAMILY_NGINX_CONF=family.http-bootstrap.conf

docker compose -f docker-compose-prod.yml -f docker-compose.family.yml up -d nginx
```

If **zenner.ai-eos.it** is also live, include that overlay or nginx drops it:

```bash
docker compose -f docker-compose-prod.yml \
  -f docker-compose.family.yml \
  -f docker-compose.zenner.yml \
  -f docker-compose.aeos.yml \
  up -d nginx
```

Test HTTP (expect Basic Auth challenge, then the app). Before the hostname switch this is still the apex:

```bash
curl -I http://ai-eos.it/
curl -u family:'YOUR_PASSWORD' http://ai-eos.it/api/health
```

## 4 — Issue Let’s Encrypt certificate

```bash
cd /path/to/QuickDish/deploy
set -a && source .env && set +a

docker compose -f docker-compose-prod.yml --profile certbot run --rm certbot certonly \
  --webroot -w /var/www/certbot \
  -d family.ai-eos.it \
  --email "$CERTBOT_EMAIL" --agree-tos --non-interactive
```

Cert files land under `live/family.ai-eos.it/`. The apex cert at `live/ai-eos.it/` stays in place so `ai-eos.it` and `www` can redirect over HTTPS. `family.conf` must be the mounted nginx file before this command, because that file is what answers the ACME challenge. Do not mount `family.host.conf` yet.

## 5 — Switch family nginx to HTTPS

In QuickDish `deploy/.env` (only after `live/family.ai-eos.it/` exists):

```bash
FAMILY_NGINX_CONF=family.host.conf
```

Then:

```bash
cd /path/to/QuickDish/deploy
docker compose -f docker-compose-prod.yml \
  -f docker-compose.family.yml \
  -f docker-compose.zenner.yml \
  -f docker-compose.aeos.yml \
  up -d nginx
```

(Omit `-f docker-compose.zenner.yml` only if Zenner is not deployed yet. Omit `-f docker-compose.aeos.yml` only if AEOS is not deployed yet.)

Verify:

```bash
curl -I https://family.ai-eos.it/
curl -u family:'YOUR_PASSWORD' https://family.ai-eos.it/api/health
# expect {"status":"ok"}
# https://ai-eos.it serves AEOS.
```

Also confirm `https://quickdishapp.com` and `https://zenner.ai-eos.it/api/v1/health` are still healthy.

## Redeploy family app only

```bash
cd /path/to/cost-tracking-family/deploy
docker compose -f docker-compose-prod.yml up -d --build
bash reload-public-proxy.sh
```

Use `up -d` only. Do **not** `docker compose down` or `down -v`. Compose recreates the app containers when networks, images, or config change; it keeps `container_name` values and the named volume `sqlite_data`.

Recreating the containers can change their IPs. Today's `nginx-proxy` family config uses a static `upstream` that caches those IPs until nginx reloads, which can 502 until then. During switch-over, unpublished `edge-nginx` may already be running while `nginx-proxy` is still live, so `reload-public-proxy.sh` reloads **each** of `nginx-proxy` and `edge-nginx` that is running (independently; a failed reload of one does not skip the other). For each running proxy it runs `nginx -t` first and only reloads if that config test passes; otherwise it logs a warning and skips that proxy. If neither is running it logs and continues. It never fails the redeploy. Automatic deploy runs the same helper after a successful `up -d`.

## Backup SQLite

```bash
docker run --rm -v cost-tracking-family_sqlite_data:/data -v "$(pwd)":/backup alpine \
  cp /data/transactions.db /backup/transactions-$(date +%Y%m%d).db
```

(Also back up `transactions.db-wal` / `transactions.db-shm` if present while the app is stopped, or use SQLite `.backup` for a consistent copy.)

## Security notes

| Layer | Control |
|-------|---------|
| Edge | Public proxy on `edge` publishes 80/443; app containers do not bind public ports |
| Access | HTTP Basic Auth on the whole family site (SPA + API) |
| TLS | Let’s Encrypt cert for `family.ai-eos.it`. Apex cert `live/ai-eos.it/` is used by AEOS |
| API | Swagger disabled when `NODE_ENV=production`; no mock seed data |
| Data | Named Docker volume `sqlite_data` |

Change the Basic Auth password periodically with `htpasswd` and restart `nginx-proxy`.
