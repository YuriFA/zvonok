# Design: drop-acme-certresolver

## Context

See proposal.md - Why. The production labels today are:

```yaml
- "traefik.http.routers.zvonok.rule=Host(`${SITE_ADDRESS}`)"
- "traefik.http.routers.zvonok.entrypoints=websecure"
- "traefik.http.routers.zvonok.tls.certresolver=le"
```

There is no explicit `tls=true` on either router. A router on the
`websecure` entrypoint does **not** get TLS automatically (the gateway does
not set `--entrypoints.websecure.http.tls=true`); today TLS is enabled only
because `tls.certresolver` implies it. The gateway's certificate is a
Cloudflare Origin Certificate in its dynamic config; the `le` ACME resolver is
being removed.

## Goals / Non-Goals

**Goals:**

- The `zvonok` and `zvonok-docs` routers keep terminating TLS at the gateway
  after the `le` resolver disappears, with no Traefik errors.
- Docs describe the real production TLS model in one place.

**Non-Goals (separate follow-ups):**

- The gateway itself: `infra/gateway/docker-compose.yml` (ACME flags,
  `acme.json`), `infra/gateway/.env.example` (`ACME_EMAIL`), its README and
  `scripts/setup-traefik-gateway.sh` still provision ACME. The live gateway's
  dynamic config (Origin Certificate file, file provider) is owned on the VPS
  and is not mirrored in this repository.
- `infra/monitoring/docker-compose.monitoring.yml`: the `kuma`, `grafana` and
  `glitchtip` routers also carry `tls.certresolver=le` and need the same
  `tls=true` swap before the resolver is removed.
- `Caddyfile*`, application code, CI deploy steps, domains.

## Decisions

### 1. Replace `tls.certresolver=le` with an explicit `tls=true`

Deleting the line alone would leave the routers without TLS: `websecure` is
just a listener on `:443`, and without a `tls` section Traefik serves plain
HTTP on it, so the TLS handshake from Cloudflare would fail. `tls=true` keeps
TLS on and lets the gateway select the Origin Certificate by SNI from its
dynamic config.

Alternatives considered:

- Keep `certresolver=le` until the gateway changes, then delete only -
  rejected: deleting alone breaks TLS (above), and the target state is
  `tls=true`.
- `--entrypoints.websecure.http.tls=true` on the gateway so routers need no
  TLS label - rejected: a gateway change outside this change's scope, and the
  label keeps each stack self-describing.

### 2. Docs describe the model from the site's point of view

`docs/deployment.md` is the only living description of production TLS. It now
states: Cloudflare-proxied DNS, Origin Certificate on the gateway, sites opt
in with `tls=true` and never name a resolver. Let's Encrypt wording stays only
where it is still true: standalone Caddy mode (no Traefik).

## Risks / Trade-offs

- [Someone later removes `tls=true` again] -> the label is the only TLS
  switch per router; the add-a-site example in docs/deployment.md shows it.
- [Origin Certificate is trusted only by Cloudflare] -> DNS records must stay
  proxied (orange cloud); the DNS step and troubleshooting in
  docs/deployment.md say so.
- [Monitoring routers still reference `le`] -> flagged as a follow-up; they
  are independent containers and fail independently of this stack.
- [Deploy order relative to the gateway ACME removal] -> none: with
  `tls=true` the routers work with or without the `le` resolver.

## Migration Plan

1. Merge; deploy as usual (`docker compose -f docker-compose.prod.yml up -d`
   recreates `caddy` and `docs` because their labels changed).
2. Verify: `docker logs traefik` shows no resolver error for `zvonok` /
   `zvonok-docs`; `curl -sI https://<site>` returns 200 via Cloudflare;
   `openssl s_client -connect <origin-ip>:443 -servername <site>` shows the
   Origin Certificate.
3. Rollback: `git revert` + `up -d`.

## Open Questions

None.
