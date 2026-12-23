# train — barbell workout tracker

iPhone-only mobile web app for tracking barbell workouts with automatic weight
progression, rest timer, charts, and a StrongLifts import. Live at train.mchugh.au.

After any UI change, verify it in the browser (use the chrome-devtools MCP tools if
available) before reporting done. Do not claim a fix works without exercising the flow.
UI is designed for iPhone — check changes in Chrome DevTools iPhone emulation.

## Skills
Use `go-htmx-skill` for any template/HTMX/UI work and `sqlc-sqlite` for any query work.

## Stack
Go 1.26, stdlib `net/http` + html/template (flat `package main`), HTMX 4.0.2 (vendored at
`static/htmx.min.js`), sqlc + modernc.org/sqlite (pure Go, CGO_ENABLED=0), Google OAuth
(coreos/go-oidc + golang.org/x/oauth2), Gmail SMTP for the /contact form.

## Build / test / run (Windows)
```
build.bat     # go build -o train.exe, loads .env, runs on http://localhost:8992
run.bat       # runs existing train.exe (builds first if missing)
go test ./...
```
Dev setup: `cp .env.example .env`, set `SESSION_KEY` (64 hex chars) and Google OAuth
creds (redirect URI `http://localhost:8992/auth/google/callback`). Leave SMTP_USER/PASS
blank locally — contact submissions log to stdout instead of sending.

## sqlc
`sqlc generate` — reads `db/schema.sql` + `db/queries.sql` → `db/` package
(`db.go`, `models.go`, `queries.sql.go`; generated files are committed).
Hand-written `db/migrate.go` and `db/seed.go` live in the same package.

## Layout
```
train.go                 entry, config, template loading, router
handlers.go home.go admin.go auth.go settings.go contact.go theme.go
barbell.go progression.go charts.go    domain logic (plates, auto-progression, charts)
db/                      schema.sql, queries.sql, sqlc output, migrate.go, seed.go
templates/ (+partials/)  on-disk html/template files
static/                  vendored htmx.min.js, css, assets
scripts/                 server-setup.sh, deploy-train
```

## Deployment
- Repo: `exploded/train` (GitHub), default branch `master`.
- Push to `master` → GitHub Actions "Test and Deploy". Templates are NOT embedded:
  bundle ships `train` binary + `templates/` + `static/` + `scripts/deploy-train`.
- Prod: systemd unit `train` on `127.0.0.1:8992` behind Caddy at
  `https://train.mchugh.au`. Config: `/var/www/train/.env`
  (`PROD=True`, OAuth redirect `https://train.mchugh.au/auth/google/callback`).

## Gotchas (verified in code / git history)
- **Templates load from disk** (`ParseGlob("templates/*.html")` + `templates/partials/`)
  — run the binary from the repo root; template edits need a restart, not a rebuild.
- **Migrations**: `db/schema.sql` is embedded (`go:embed` in `db/migrate.go`) and run on
  every startup with `CREATE TABLE IF NOT EXISTS`. That does NOT add columns to existing
  tables — a new column on an existing table must be added to the `columnAdds` list in
  `db/migrate.go` (idempotent via `PRAGMA table_info`) AND to `schema.sql`.
- Admin pages are hard-coded to `adminEmail = "james67@gmail.com"` in `admin.go`;
  non-admins get a 404, not a redirect.
- Display timezone comes from `APP_TIMEZONE` (default Australia/Sydney).
- iOS Safari quirks have bitten before: the rest-timer beep needed a fix to play on iOS
  (8ca45da) and the timer state is persisted across reloads/session resume (4b98dda) —
  regression-test the rest timer on any workout-page change.
- Security hardening in b4f0a5c: per-user sort, proxy-aware rate limiting, and the dev
  auth bypass was removed — don't reintroduce one.
- Never commit `.env` or `train.db*` (gitignored); stray local exes
  (`clear_sessions.exe`, `import_stronglifts.exe`) are build artifacts.
