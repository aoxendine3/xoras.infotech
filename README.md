# XORAS Systems — Portal & Agent Notary (`xoras.infotech`)

> **Evidence over claims.** Cryptographic, replayable proof for AI agent actions.

This repository deploys [aoxendine3.github.io/xoras.infotech](https://aoxendine3.github.io/xoras.infotech/) on GitHub Pages (`main`, root `/`).

## What the site ships

| Route | Purpose |
|---|---|
| `/` (`index.html`) | Diagnostic Advisor / SPA landing (uses TanStack Router; loads Google Identity Services & Google Fonts) |
| `/teams/`, `/docs/`, `/whitepaper/`, `/pricing/`, `/security/`, `/privacy/`, `/terms/`, `/auth/`, `/account/` | Static route entry points (`index.html` copies so direct GitHub Pages navigation returns HTTP 200 instead of 404) |
| `/product.html` | Static product brief with evidence table |
| `/security.html` | Static security model & honest scope |
| `/download/xoras-notary-v0.1.0.tar.gz` | **xoras-notary v0.1.0** — stdlib-only Python CLI |
| `/download/xoras-notary.py` | Same CLI as a single file, for direct reading/audit |
| `/download/xoras-notary-v0.1.0.tar.gz.sha256` | Published checksum |
| `/favicon.ico` | Site icon |
| `/404.html` | SPA fallback copy of `index.html` |

## xoras-notary v0.1.0

Issues and verifies tamper-evident receipts binding an agent action to a cryptographic fingerprint, in a WORM chain: every receipt commits to the hash of the previous one.

- Stdlib-only Python 3.8+. No dependencies. No network. No telemetry.
- v0.1 uses HMAC-SHA256 (**symmetric attestation**: the verifier holds the same key).

## Deployment

GitHub Pages, source `main`, folder `/ (root)`. Push to `main`; Pages rebuilds. Verify with `curl -s https://aoxendine3.github.io/xoras.infotech/`.

*© 2026 XORAS Systems LLC.*
