# Proposal: drop-acme-certresolver

## Why

The VPS now sits behind Cloudflare: TLS to the browser terminates at the
Cloudflare edge, and the origin Traefik gateway presents a Cloudflare Origin
Certificate (valid until 2041) configured in the gateway's dynamic config.
ACME is no longer used and is being removed from the gateway. The `zvonok` and
`zvonok-docs` routers in `docker-compose.prod.yml` still carry
`tls.certresolver=le`, so once the `le` resolver is gone Traefik logs an error
for each of them on every config reload and the stack's TLS configuration
points at a resolver that does not exist.

## What Changes

- `docker-compose.prod.yml`: replace `traefik.http.routers.zvonok.tls.certresolver=le`
  with `traefik.http.routers.zvonok.tls=true`; same for the `zvonok-docs`
  router. TLS stays on at the gateway - the certificate is the gateway's Origin
  Certificate, not an ACME-issued one.
- `docs/deployment.md`: the production TLS model becomes "Cloudflare Origin
  Certificate managed on the gateway, proxied DNS, sites opt in with
  `tls=true` only". The add-a-site example, prerequisites, ports table, DNS
  step, `SITE_ADDRESS` row, "Custom Domain" and troubleshooting entries drop
  the Let's Encrypt / ACME wording for the prod path. Standalone Caddy mode
  (no Traefik) still uses Let's Encrypt and keeps its wording.
- `README.md`: the quick-start note no longer implies production uses Let's
  Encrypt.
- Deliberately not touched: `Caddyfile*`, application code, CI deploy steps,
  domains, the gateway's own config (`infra/gateway/*`,
  `scripts/setup-traefik-gateway.sh`) and the `infra/monitoring` compose - see
  design.md "Non-Goals".

## Capabilities

### New Capabilities

- none

### Modified Capabilities

- none

No spec under `openspec/specs/` mentions ACME or Let's Encrypt, and nothing
user-observable changes: HTTPS keeps being terminated at the shared gateway
exactly as the `docs-site` and `monitoring` specs already describe. Only the
certificate source changes, which is deployment configuration documented in
`docs/deployment.md`. Same posture as the archived `server-host-network`
deployment change (`skip_specs: true`).

## Impact

- `docker-compose.prod.yml` (`caddy` and `docs` service labels)
- `docs/deployment.md`, `README.md`
- VPS operations (after merge, manual): `docker compose -f docker-compose.prod.yml up -d`
  recreates the `caddy` and `docs` containers so Traefik picks up the new
  labels. Safe to deploy before or after the `le` resolver is removed from the
  gateway: the routers no longer depend on it.
- Rollback: `git revert` + `up -d`
