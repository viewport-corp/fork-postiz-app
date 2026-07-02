# Viewport internal overlay — postiz-app

Viewport-internal deployment overlay for [postiz-app](https://github.com/gitroomhq/postiz-app)
(open-source social media scheduling).

This overlay does **not** modify upstream. It adds a `deploy/` folder with a
minimally-adapted copy of the upstream production `docker-compose.yaml`:

- **Pinned** postiz app image to `ghcr.io/gitroomhq/postiz-app:v2.21.10` (upstream ships `:latest`).
- **Internal-only:** every host-published port is bound to `127.0.0.1` (loopback) instead of
  `0.0.0.0`. Only the main postiz port (`4007`) is meant to be reached later via the Viewport
  reverse proxy. No service is exposed on the public interface directly.
- The full upstream production stack is **reproduced faithfully** — no services dropped, no
  restructuring: `postiz` + `postiz-postgres` + `postiz-redis` + `spotlight` + the complete
  **Temporal** stack (`temporal`, `temporal-postgresql`, `temporal-elasticsearch`,
  `temporal-admin-tools`, `temporal-ui`) with **Elasticsearch**.

## License

postiz-app is licensed **AGPL-3.0**. See the repository `LICENSE`. This overlay inherits the
same license.

## Deploy (dokploy-new)

Deploy as a Docker Compose application on **dokploy-new**:

- **Source:** this fork (`viewport-corp/fork-postiz-app`)
- **Compose path:** `deploy/docker-compose.yml`
- Provide environment via `deploy/.env.example` (copy to `.env`, fill in real values — never commit secrets).

## Required environment

See `deploy/.env.example`. Minimum required keys:

- `MAIN_URL`
- `FRONTEND_URL`
- `NEXT_PUBLIC_BACKEND_URL`
- `JWT_SECRET`
- `DATABASE_URL`
- `REDIS_URL`
- `BACKEND_INTERNAL_URL`
- `TEMPORAL_ADDRESS`
- `IS_GENERAL`

Optional (commented in `.env.example`): social OAuth keys, `STRIPE_*`, `RESEND_API_KEY`, `OPENAI_API_KEY`.

## Process

Follows the locked Viewport external-OSS process:
**fork → clone → upstream → viewport/deploy overlay → PR.**
