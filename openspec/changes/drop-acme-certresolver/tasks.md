# Tasks: drop-acme-certresolver

## 1. Router labels (docker-compose.prod.yml)

- [ ] 1.1 `caddy` service: replace `traefik.http.routers.zvonok.tls.certresolver=le` with `traefik.http.routers.zvonok.tls=true`; verify `git grep certresolver -- docker-compose.prod.yml` returns nothing for the `zvonok` router
- [ ] 1.2 `docs` service: replace `traefik.http.routers.zvonok-docs.tls.certresolver=le` with `traefik.http.routers.zvonok-docs.tls=true`; verify `docker compose -f docker-compose.prod.yml config` parses and both routers read `tls=true`

## 2. Documentation

- [ ] 2.1 `docs/deployment.md`: architecture diagram, gateway overview, add-a-site example and certificate note, prerequisites, ports table, DNS step, `SITE_ADDRESS` row, "Custom Domain" and troubleshooting describe production as Cloudflare Origin Certificate on the gateway + `tls=true`; verify `git grep -niE "let.?s encrypt|acme|certresolver" -- docs/deployment.md` hits only standalone-Caddy passages
- [ ] 2.2 `README.md`: quick-start note no longer implies production uses Let's Encrypt; verify the line names the gateway Origin Certificate for the VPS path

## 3. Verification

- [ ] 3.1 `pnpm openspec:validate` passes with `skip_specs: true`
- [ ] 3.2 No `certresolver` left in `docker-compose.prod.yml`; `Caddyfile*`, app code, CI workflows and domains untouched (`git diff --stat main` lists only the compose file, docs, README and `openspec/changes/drop-acme-certresolver/`)

## Workflow follow-up

- After merge, on the VPS: `docker compose -f docker-compose.prod.yml up -d` recreates `caddy` and `docs`; confirm `docker logs traefik` shows no resolver error for `zvonok` / `zvonok-docs`.
- Follow-ups outside this change: remove ACME from the gateway (`infra/gateway/*`, `scripts/setup-traefik-gateway.sh`) and swap `tls.certresolver=le` for `tls=true` on the `kuma`, `grafana` and `glitchtip` routers in `infra/monitoring/docker-compose.monitoring.yml`.
- Archive the change after merge so the tasks record lands in `openspec/changes/archive/`.
