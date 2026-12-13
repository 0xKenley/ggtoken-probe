# ggtoken-probe

Read-only web security audit endpoint. It performs a single GET per target,
follows redirects manually, and adds passive DNS/TLS inspection plus header,
cookie, CSP, CORS and page-content checks.

It deliberately does not fuzz, enumerate directories, guess credentials, or
send state-changing requests.

## Endpoints

- `GET /` - small dashboard to trigger a scan.
- `GET /api/scan?url=https://example.com` - JSON report.
- `GET /healthz` - liveness probe.
- `GET /docs` - OpenAPI UI.

## Local run

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/uvicorn main:app --reload
```

## Safety boundaries

- Only `http`/`https` schemes are accepted.
- Hostnames resolving to private, loopback, link-local, reserved or multicast
  addresses are rejected, and every redirect hop is re-checked (SSRF guard).
- One scan per target per 30 seconds, one scan at a time globally.
- Request timeout is 15 seconds and the redirect chain is capped at 5 hops.
