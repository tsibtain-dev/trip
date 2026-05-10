# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is a three-part monorepo for **TRIP**, a self-hostable POI map tracker and trip planner:

- `src/` — Angular 21 frontend (PrimeNG + Tailwind v4 + Leaflet + Transloco i18n). Note the unusual nesting: the Angular workspace lives at `src/` and Angular's own `sourceRoot` is `src/src/`.
- `backend/` — FastAPI app (`backend/trip/`), with `backend/alembic.ini` at the workspace root.
- `docs/` — Docusaurus site, deployed to GitHub Pages on tag pushes.

Production is a single Docker image: the Angular bundle is built in a Node stage, copied into the Python image as `./frontend`, and served as static files by the FastAPI app (see `Dockerfile`).

## Common commands

### Frontend (`src/`)
```bash
npm install
npm start              # ng serve, dev server
npm run build          # ng build, outputs to src/dist/trip/browser
npm test               # ng test (Karma)
```

### Backend (`backend/`)
```bash
pip install -r trip/requirements.txt
fastapi dev trip/main.py             # dev server with reload
fastapi run trip/main.py             # production-style run (what Docker uses)

# Alembic (run from backend/ so alembic.ini is found):
alembic revision --autogenerate -m "describe change"
alembic upgrade head
alembic downgrade -1
```
The backend auto-runs `alembic upgrade head` on startup via `db/core.py:init_and_migrate_db`, and stamps pre-Alembic databases at revision `b2ed4bf9c1b2`. There is no separate test suite for the backend.

### Docs (`docs/`)
```bash
npm install && npm start             # local Docusaurus server
npm run build                        # static site build
```

### Full app via Docker
```bash
docker compose up -d                 # uses ghcr.io/itskovacs/trip:1
# or build locally from the repo root:
docker build -t trip .
```

## Architecture notes

### Backend (FastAPI + SQLModel + SQLite)
- Entry point `backend/trip/main.py` mounts routers from `backend/trip/routers/` (`auth`, `categories`, `places`, `providers`, `settings`, `trips`, `token`, `admin`) and serves the Angular SPA from `FRONTEND_FOLDER`. A custom HTTP middleware rewrites any non-`/api`, non-`/assets` 404 to `index.html` so client-side routes work on hard refresh.
- `__version__` lives in `backend/trip/__init__.py` and is exposed via `GET /api/info`.
- Settings are pydantic-settings driven (`backend/trip/config.py`), loaded from `storage/config.env`. `update_config()` rewrites that file in place while preserving comments and only writing non-default values. A legacy `storage/config.yml` is auto-migrated to `config.env` on startup. Use `get_settings()` (cached) and `reload_settings()` to invalidate.
- Storage paths are all under `storage/`: `trip.sqlite`, `assets/` (POI/trip images), `attachments/` (trip files), `backups/`. Folders are created on startup; `FRONTEND_FOLDER` must already exist or the app refuses to boot.
- Models are a single file: `backend/trip/models/models.py`. SQLModel metadata uses an explicit naming convention so Alembic autogenerate produces stable constraint names. A SQLAlchemy `after_commit` listener consumes `session._images_to_delete` / `_attachments_to_delete` / `_backups_to_delete` to remove files only after a successful commit — when deleting rows that own files, append the filename/object to those session attributes rather than calling `remove_image`/`remove_attachment` directly.
- Auth (`backend/trip/security.py`): Argon2 password hashing, PyJWT access + refresh tokens (settings `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_MINUTES`), TOTP via `pyotp`, OIDC via `authlib` (discovery URL + client id/secret in config). `verify_exists_and_owns(username, obj)` is the standard ownership check used across routers. API tokens map to users via `User.api_token`.
- Two layers of migrations: Alembic for schema (`backend/trip/alembic/versions/`), and post-upgrade data fixes in `backend/trip/db/migrations.py:run_migrations` (e.g. backfilling `Image.file_size`, removing orphan asset files, auto-promoting a single user to admin). Add new data fixes there as `_NNN_*` functions and call them from `run_migrations` in order.
- POI providers (`backend/trip/utils/providers/`): `base.py` defines the interface; `osm.py` and `google.py` are concrete implementations selected per-user.

### Frontend (Angular 21)
- Standalone components, routes in `src/src/app/app.routes.ts`. Top-level routes: `/auth`, `/home` (Dashboard/map), `/trips`, `/trips/:id`, and a public shared-trip route at `/s/t/:token`. All non-shared routes go through `AuthGuard`.
- Component layout under `src/src/app/`: `components/` (page-level: `auth`, `dashboard`, `trip`, `trips`, `shared-trip`), `modals/` (one folder per dialog), `services/` (API, auth, interceptor, route manager, utils), `shared/` (Leaflet helpers, pipes, reusable place/trip widgets).
- HTTP goes through `services/interceptor.service.ts` (token attach + refresh) and `api.service.ts`. Auth state lives in `services/auth.service.ts`.
- Styling: Tailwind v4 via `@tailwindcss/postcss` (config in `src/tailwind.config.js`, `src/.postcssrc.json`), PrimeNG theme tokens in `src/src/mytheme.ts`. Leaflet + markercluster CSS is wired in via `angular.json` styles.
- Production builds enable the service worker (`ngsw-config.json`) and bundle budgets (1MB warning / 4MB error initial).

### Build/release flow
- `.github/workflows/docker-publish.yml` builds and pushes multi-arch (amd64/arm64) images to `ghcr.io/itskovacs/trip` and signs them with cosign — triggered on **any tag push**.
- `.github/workflows/gh-pages.yml` builds and deploys `docs/` to GitHub Pages on tag pushes.
- There is no CI for tests or linting; the only quality gates are local.
