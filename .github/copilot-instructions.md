<!-- Auto-generated guidance for Copilot-style agents working on Open WebUI -->
# Open WebUI — Copilot Instructions

Purpose: give an AI coding assistant the minimal, actionable knowledge to be immediately productive in this repository.

**Big Picture**
- **Backend:** FastAPI app lives in `backend/open_webui` (primary entry: `backend/open_webui/main.py`). Routers are registered from `open_webui/routers/*`. Websockets live in `open_webui/socket/main.py` and are mounted into the main app as `socket_app`.
- **Frontend:** Svelte + Vite lives in `src/`. Frontend build artifacts are served from `FRONTEND_BUILD_DIR` (see `backend/open_webui/config.py` / `open_webui/env.py`). Pyodide assets are prepared by `scripts/prepare-pyodide.js` (invoked by `npm run pyodide:fetch`).
- **Storage & DB:** SQLAlchemy + Alembic used for relational data (migrations run automatically at startup via `config.run_migrations()`); Redis is optional (see `open_webui/env.py`/`config.py`). Persistent UI/runtime config is stored in DB via `PersistentConfig` (see `backend/open_webui/config.py`).

**Primary Files to Inspect**
- `backend/open_webui/main.py` — app creation, middleware, router mounting, static file serving.
- `backend/open_webui/config.py` — feature gates, `PersistentConfig`, migration bootstrapping, many env-driven flags.
- `backend/open_webui/__init__.py` — Typer CLI with `serve`, `dev` commands used in development.
- `backend/open_webui/socket/main.py` — websocket/socket logic and shared `MODELS` state.
- `backend/open_webui/routers/*` — REST endpoints split by feature (e.g., `ollama.py`, `retrieval.py`, `images.py`).
- `src/` and `package.json` — frontend app and dev/build scripts.
- `pyproject.toml` — Python packaging, dependencies, and `open-webui` CLI entrypoint.

**Developer Workflows & Commands**
- Frontend dev: `npm install` then `npm run dev` (or `npm run dev:5050`). Note: `npm run pyodide:fetch` runs automatically from other scripts.
- Frontend build: `npm run build` (calls pyodide fetch first).
- Backend dev (reload): from project root run `python -m open_webui dev` (or `python -m open_webui dev --reload`). This runs `uvicorn` pointing at `open_webui.main:app`.
- Backend serve (production): `python -m open_webui serve --host 0.0.0.0 --port 8080` or the installed CLI `open-webui serve` (entry: `pyproject.toml`/`[project.scripts]`).
- Docker: `./run.sh` builds image; there are multiple `docker-compose.*.yaml` files and example `docker run` commands in `README.md`.
- Windows dev helper: `backend/start_windows.bat` sets secrets and runs `uvicorn`.
- Lint / format / tests:
  - Frontend lint/format: `npm run lint`, `npm run format`.
  - Backend format: `npm run format:backend` (runs `black`).
  - Backend lint: `npm run lint:backend` (runs `pylint backend/`).
  - Frontend tests: `npm run test:frontend` (vitest). E2E: `npm run cy:open`.

**Project-specific Patterns & Conventions**
- Routers are thin and registered centrally: add new REST endpoints under `open_webui/routers/` and import them in `main.py` so they mount at startup.
- Persistent runtime settings: `PersistentConfig` wraps env defaults and DB-stored overrides. To change runtime config programmatically, call `save_config()` or use the `PersistentConfig.save()` API — changes are propagated via `PERSISTENT_CONFIG_REGISTRY`.
- Feature flags and integration toggles are environment-driven and declared in `config.py` (examples: `ENABLE_OLLAMA_API`, `ENABLE_OPENAI_API`, `ENABLE_IMAGE_GENERATION`). Prefer using those flags rather than adding ad-hoc env parsing.
- Alembic migrations are auto-run on import (`config.run_migrations()`); be cautious when modifying migrations or DB models — startup may alter DB schema.
- Socket and background tasks: socket app exports `get_event_emitter()` and `MODELS` (shared model usage state). Use these exports when adding real-time features.

**Integration Points & External Dependencies**
- Model runners & APIs: Ollama and OpenAI-compatible endpoints (configured via env vars in `config.py`).
- Image engines: ComfyUI, AUTOMATIC1111, OpenAI/Gemini image endpoints — look in `config.py` for base URLs and keys.
- RAG & vector DBs: multiple vector backends supported; check `pyproject.toml` optional deps and `open_webui/routers/retrieval.py` for usage patterns.
- Third-party services are almost always configured with environment variables and `PersistentConfig` overrides — search `config.py` for the canonical variable name.

**Small Implementation Tips / Examples**
- Add a new router: create `backend/open_webui/routers/myfeature.py`, implement a FastAPI `APIRouter`, then import it in `main.py` and call `app.include_router(...)` (follow existing router modules).
- Read a persistent setting: use `from open_webui.config import get_config` or the `PersistentConfig` wrapper — the repo relies on `get_config()` and `CONFIG_DATA` to expose current values.
- Start dev server with hot reload: `python -m open_webui dev` (this runs uvicorn with `reload=True`).

If anything above is unclear or you want more detail in a particular area (e.g., how websockets emit events, or how RAG embeddings are wired), tell me which area to expand and I will iterate.
