# genlayer_global_monitor

Global monitoring stack with Prometheus (as a remote_write receiver), Grafana, and a secure Caddy proxy.

What you get:
- A public, TLS-terminated remote_write endpoint at `https://$PROM_PUBLIC_HOST/api/v1/write`
- Grafana served at `https://$GRAFANA_HOST` pre-provisioned with the Prometheus datasource
- Basic auth on the remote_write ingress; optional IP allowlist

## Quick start

1) Prereqs
- Docker and Docker Compose
- DNS A/AAAA records for: `$PROM_PUBLIC_HOST`, `$GRAFANA_HOST`

2) Configure
- Copy `.env.example` to `.env` and set values:
  - `PROM_PUBLIC_HOST`, `GRAFANA_HOST`
  - Basic auth for remote_write (Caddy requires bcrypt):
    - Generate hash: `docker run --rm caddy:2.8 caddy hash-password --plaintext 'your-password'`
    - Set `REMOTE_WRITE_USER` and `REMOTE_WRITE_BCRYPT` accordingly
  - Adjust `PROM_RETENTION` if needed
  - Set ports if not using 80/443: `HTTP_PORT`, `HTTPS_PORT`
  - Tune request size cap for writes: `REMOTE_WRITE_MAX_BODY`

3) Launch
```
docker compose up -d
```

Caddy will request Let’s Encrypt certificates automatically (ports 80/443 must be reachable).

## Configure senders (remote_write)

On each Prometheus (or Prometheus Agent) that should ship metrics to this global instance, add something like the following to its config:

```
global:
  external_labels:
    source: node-1            # unique per sender
    chain: mainnet            # e.g., network/tenant/project

remote_write:
  - url: https://${PROM_PUBLIC_HOST}/api/v1/write
    basic_auth:
      username: global        # matches REMOTE_WRITE_BASIC_AUTH user
      password: <your-password>
    queue_config:
      capacity: 20000
      max_shards: 16
      max_samples_per_send: 10000
      max_backoff: 5m
```

Important: Ensure each sender has distinguishing `external_labels` to avoid series collisions and to make queries useful (e.g., `source`, `chain`, `project`).

## Security notes
- Only the remote_write path is exposed publicly. Prometheus UI is not exposed.
- Remote write requires Basic Auth. Optionally add an IP allowlist by enabling the `remote_ip` matcher example in `caddy/Caddyfile` and providing your ranges.
- You can also cap request body size in `caddy/Caddyfile` with `request_body { max_size 25MB }` to mitigate abuse.
- Size disk and adjust `PROM_RETENTION` according to expected metric volume and cardinality.

## File layout
- `docker-compose.yml` — services: Caddy, Prometheus, Grafana
- `caddy/Caddyfile` — host routing, basic auth, TLS via Let’s Encrypt
- `prometheus/prometheus.yml` — minimal config; receiver is enabled by flag
- `grafana/provisioning/datasources/datasource.yml` — pre-provisioned Prometheus datasource
- `.env.example` — copy to `.env` and fill

 
