# vask Changelog

A detailed record of the last 10 commits in `vask`, summarizing what is working, what changed, and why—styled after the [Neon changelog](https://neon.com/docs/changelog).

---

### Dec 23, 2026 – Added project changelog

#### Fixes & improvements
- **Docs (`8df5b6d`):** Added the initial changelog documenting recent releases and changes, and renamed the file to `CHANGELOG.md`.

---

### Jul 14, 2026 (`v1.1.3`) – Draft model swap to keep compose-assist live in production

**Compose-assist draft generation restored with `gemma-sea-lion-v4-27b-it`**

Cloudflare retired `@cf/google/gemma-3-12b-it` from the Workers AI catalog, causing every draft request in production to fail with a misleading HTTP 403 (`"account is not allowed to access this model"`, code `5018`). Compose-assist has now been migrated to `@cf/aisingapore/gemma-sea-lion-v4-27b-it`, which is built on Gemma 3 27B IT and preserves the non-reasoning behavior and JSON response shape expected by the parser.

Verified against the live API using the real `draftSystem` prompt: 3/3 successful parses, full compliance with prompt rules (lowercase, title/body word counts, tag cap, trailing question), and 1.3–2.3s per draft. Alternative models were ruled out:
- `llama-3.3-70b` and `mistral-small-3.1-24b` return `result.response` as a JSON array, breaking `json.Unmarshal` against the string field.
- `gemma-4-26b-a4b-it` is a reasoning model that consumes the entire 600-token budget on thinking and returns empty content (and still fails half the time at 2,500 tokens while taking 14–16s).

Embeddings (`@cf/baai/bge-m3`) were unaffected and continue to work cleanly.

#### Fixes & improvements
- **Models (`919dc9e`):** Replaced `@cf/google/gemma-3-12b-it` with `@cf/aisingapore/gemma-sea-lion-v4-27b-it` in `internal/embed/draft.go` and updated the documented model slug in `TOS.md` and `deploy/README.md`.

---

### May 2–3, 2026 (`v1.1.0`–`v1.1.2`) – Public HTTP mirror (`vask-web`), SEO metadata, and same-origin manifest fix

**`vask-web`: read-only public web mirror for the SSH forum**

Added a new `cmd/vask-web` binary that exposes a read-only public HTTP mirror of the SSH forum (`2db3f12`), followed by a full production bundle (`b938090`). The mirror includes per-page Open Graph and Twitter cards, canonical URLs, `/sitemap.xml`, CSP and `X-Frame-Options` middleware, brand-asset links to `vosslabs.org`, libsql warmup with a 60s keepalive, and an in-process LRU cache (`cmd/vask-web/lru.go`).

The accompanying deploy bundle ships a hardened `deploy/vask-web.service` systemd unit, an auto-TLS `deploy/Caddyfile`, `deploy/setup-vask-web.sh`, updated `.env.example` / `Makefile` variables (`VASK_BASE_URL`, `VASK_OG_IMAGE`, `CADDY_EMAIL`), and an extended `.github/workflows/release.yml` pipeline that builds and ships `vask`, `vask-web`, and Caddy together.

#### Fixes & improvements
- **Web (`9083646`):** Served `/site.webmanifest` same-origin from `cmd/vask-web/main.go` and updated the template reference to bypass CORS errors on cross-origin manifests.
- **Security / Deploy (`e04f10a`):** Added CSP `manifest-src` for cross-origin manifest handling and removed the redundant Caddy `header_up X-Forwarded-For` directive in `deploy/Caddyfile`.
- **Web (`b938090`, `2db3f12`):** Added HTML templates (`cmd/vask-web/templates.go`), in-process LRU cache (`cmd/vask-web/lru.go`), SEO routes, and deployment automation.

---

### Apr 30, 2026 – Operator moderation console (`vask-mod`), v1.0.0 splash redesign, and draft UX polish

**`vask-mod`: operator console for moderation and observability**

Introduced the `cmd/vask-mod` binary (`1d2390c`) to handle moderation actions (hide/unhide posts and comments with an audit trail) and live observability (`stats`, `recent-posts`, `top-posts`, `users`, and `watch` live tail). Seed users are filtered out by default; pass `--include-seeds` for the raw view. Access follows a trust-the-operator model backed by `TURSO_*` credentials, with `VASK_MOD_USER` required for audit rows on moderation actions.

#### Fixes & improvements
- **CLI / Store (`1d2390c`):** Added `Stats`, `PostStats`, `PostsWithStats`, `ActiveUsers`, `EventsSince`, `MaxEventIDs`, and `FeedEvent` helpers to `internal/store/store.go` alongside the new `cmd/vask-mod` subcommands.
- **Misc (`f19908d`):** Routine updates across configuration and source files.
- **UI (`b1991e6`):** Shipped `v1.0.0` splash redesign with line-by-line centering and a clickable repository URL.
- **Forum (`2210799`):** Fixed deletion foreign-key handling, enforced a tags cap, removed the similar-posts rail, and sharpened the first-post copy.
- **Compose-assist (`4e5f452`):** Switched to Gemma 3 with single-variant draft generation, reroll support, and capital-`S` skip.
