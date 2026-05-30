# Travel Planning & Itinerary — Phased Development Plan

> Project: 364-travel-planning-itinerary · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three data-model suggestions. It adopts **data-model-suggestion-1 (Entity-Centric Normalized Relational, 14 tables)** as the canonical schema, because booking integration with GDS/OTA partners, multi-currency per-person expense splitting, collaborative group editing, and fine-grained offline sync are first-class requirements that a normalized schema serves best. JSONB is used selectively (booking `details_json`, weather, documents) per that suggestion.

The core value proposition: an **AI-native, offline-first trip planner** that generates personalised day-by-day itineraries from natural language, connects live booking, parses confirmation emails, supports real-time group collaboration, and remains fully usable once connectivity drops. Primary personas: independent leisure travellers, group-trip organisers, road-trip/RV users, and privacy-conscious users seeking an open alternative to surveillance-model commercial tools.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language (backend) | **Python 3.12** | The product is LLM-heavy (itinerary generation, email parsing, packing lists, replanning, RAG). Python has the strongest LLM tooling (Anthropic/OpenAI SDKs, LangChain-free direct usage, `instructor` for structured output) and mature travel-API clients (Amadeus `amadeus` SDK). |
| API framework | **FastAPI** | Async-native (critical for fanning out to booking/weather/maps APIs and streaming LLM responses), generates **OpenAPI 3.1** specs automatically (a standards requirement), and integrates with Pydantic v2 for request/response validation. |
| Frontend language | **TypeScript 5.x** | Type safety across a large PWA codebase; shared types generated from the backend OpenAPI spec. |
| Frontend framework | **React 18 + Vite** delivered as a **PWA** (`vite-plugin-pwa` / Workbox) | README mandates Progressive Web App as the primary delivery vehicle for offline reliability without app-store friction. React has the richest mapping and collaborative-editing ecosystem. |
| Offline storage (client) | **IndexedDB via Dexie.js** + **Workbox** service worker | Itinerary, bookings, documents, and map tiles must be cached at plan-confirmation time. Dexie gives a queryable offline store; Workbox precaches the app shell and runtime-caches tiles. |
| Real-time collaboration | **Yjs** (CRDT) over a **y-websocket** provider, persisted to Postgres | Wanderlog-class Google-Docs collaboration is a differentiator. CRDTs give conflict-free offline-then-merge editing, which aligns with offline-first far better than OT or last-write-wins. |
| Database | **PostgreSQL 16** | The normalized 14-table model needs referential integrity, multi-currency aggregation, partial indexes, JSONB with GIN, and table partitioning (audit log). Postgres provides all of these. `pgvector` extension enables RAG over curated travel content. |
| ORM / migrations | **SQLAlchemy 2.0 (async) + Alembic** | Async ORM matching FastAPI; Alembic for versioned migrations (Definition of Done requires migrations per phase). |
| Task queue | **Celery + Redis** (Redis also used for caching and rate-limit buckets) | Async workloads: Gmail inbox polling, email parsing, booking-status polling, flight-delay alerts, AI generation jobs, map-tile prefetch. Redis doubles as the FastAPI cache and the y-websocket presence store. |
| LLM provider | **Anthropic Claude (via `anthropic` SDK)** with a provider-abstraction layer | AI-native itinerary construction, structured extraction (email parsing), and conversational replanning. The abstraction layer allows OpenAI/local models for self-hosters. Structured output via tool-use / JSON schema. |
| RAG vector store | **pgvector** in the same Postgres instance | Avoids a second datastore for the MVP; curated destination content embedded and retrieved for grounded recommendations. |
| Maps & tiles | **Leaflet** + **OpenStreetMap** tiles, **Nominatim** geocoding, **Overpass** POI | Open-licence (ODbL) avoids Google billing and lock-in; aligns with the open/privacy positioning. Google Maps Platform supported as an optional pluggable provider. |
| Weather | **Open-Meteo** | Free, no API key, 16-day forecast, CC BY 4.0; powers weather-adaptive replanning and packing lists. |
| Booking — flights/hotels | **Amadeus Self-Service API** (primary), pluggable adapters for **Skyscanner** and **Booking.com Demand API** | Amadeus has an official Python SDK, published OpenAPI specs, OAuth 2.0, and IATA NDC compliance. Adapter pattern isolates each provider behind one internal interface. |
| Booking — activities | **OCTO 1.x** interface, with **Viator** and **GetYourGuide** adapters | OCTO is the open standard for tours/activities (130+ members incl. Viator, GetYourGuide); implementing OCTO once consolidates both suppliers. |
| Currency conversion | **exchangerate.host** / ECB reference rates, cached daily in Redis | Multi-currency expense splitting needs daily rates; ECB data is free and authoritative. ISO 4217 codes throughout. |
| Auth | **OAuth 2.1 + OIDC** (Authlib), TOTP 2FA (`pyotp`), Google/Apple social sign-in | README references TREK's OIDC/TOTP/PWA architecture. OAuth 2.1 (PKCE-mandatory) is the recommended baseline; OIDC enables SSO; TOTP secures self-hosted accounts. |
| Email parsing | Gmail/Outlook OAuth (RFC 6749) + IMAP fallback + LLM structured extraction | TripIt-class confirmation parsing; LLM extracts structured bookings from any email format, validated against a Pydantic schema. |
| MCP server | **`mcp` Python SDK** exposing trip tools (backlog phase) | Standards doc flags MCP as the path to AI-assistant control and agentic booking; exposed as an optional server. |
| Calendar export | **`icalendar`** (RFC 5545) | "Add to Calendar" for flights, check-ins, activities. |
| Geo format | **GeoJSON (RFC 7946)** for stops, routes, overlays | Standard wire format for Leaflet/map data. |
| Containerisation | **Docker + docker-compose** | README cites Docker self-hosting (TREK precedent) as the target deployment. Compose wires Postgres, Redis, API, worker, web, and y-websocket. |
| Testing (backend) | **pytest + pytest-asyncio + respx (HTTP mocking) + testcontainers** | Unit, mocked-integration, and real-integration (ephemeral Postgres/Redis) tiers. |
| Testing (frontend) | **Vitest + React Testing Library + Playwright** | Unit/component tests plus E2E including offline-mode simulation. |
| Code quality | **ruff** (lint+format), **mypy** (types) for Python; **eslint + prettier + tsc** for TS | Enforced in CI; part of Definition of Done. |
| Package managers | **uv** (Python), **pnpm** (JS) | Fast, reproducible installs. |
| CI | **GitHub Actions** | Lint, type-check, test, Docker build per push. |
| Licence | **AGPL-3.0** | README notes any TREK reuse imposes AGPL; aligns with the open, share-alike, privacy-first positioning. Third-party data attribution (OSM ODbL, Open-Meteo CC BY 4.0) surfaced in-app. |

### Project Structure

```
travel-planner/
├── README.md
├── LICENSE                         # AGPL-3.0
├── docker-compose.yml              # postgres, redis, api, worker, web, ywebsocket
├── docker-compose.dev.yml
├── .github/workflows/ci.yml
├── ATTRIBUTION.md                  # OSM (ODbL), Open-Meteo (CC BY 4.0)
│
├── backend/
│   ├── pyproject.toml              # uv-managed; ruff, mypy, pytest config
│   ├── Dockerfile
│   ├── alembic.ini
│   ├── migrations/                 # Alembic versioned migrations
│   ├── src/travelplanner/
│   │   ├── main.py                 # FastAPI app factory, router mounting
│   │   ├── config.py               # Pydantic Settings (env-driven)
│   │   ├── db/
│   │   │   ├── base.py             # async engine, session, Base
│   │   │   ├── models/             # SQLAlchemy ORM models (one file per domain)
│   │   │   └── repositories/       # data-access layer per aggregate
│   │   ├── schemas/                # Pydantic request/response models
│   │   ├── api/
│   │   │   ├── deps.py             # auth, db-session, rate-limit dependencies
│   │   │   └── routers/            # auth, trips, itinerary, bookings, expenses,
│   │   │                           # packing, collab, ai, search, sync
│   │   ├── services/               # business logic (trip_service, expense_service…)
│   │   ├── integrations/
│   │   │   ├── llm/                # provider abstraction + Anthropic impl + prompts
│   │   │   ├── booking/            # base.py + amadeus.py, skyscanner.py, octo.py…
│   │   │   ├── maps/               # nominatim.py, overpass.py, google.py
│   │   │   ├── weather/            # openmeteo.py
│   │   │   ├── currency/           # rates.py
│   │   │   └── email/              # gmail.py, outlook.py, imap.py
│   │   ├── rag/                    # embedding, retrieval over curated content
│   │   ├── workers/                # celery app + tasks (parse_email, alerts, prefetch)
│   │   ├── realtime/               # Yjs persistence hooks, websocket auth
│   │   ├── mcp/                    # MCP server (backlog)
│   │   └── core/                   # security, errors, logging, currency, geo utils
│   └── tests/
│       ├── unit/
│       ├── integration/            # respx-mocked
│       ├── integration_real/       # testcontainers, marked @real
│       ├── e2e/
│       └── fixtures/               # sample emails, API responses, GeoJSON
│
├── frontend/
│   ├── package.json                # pnpm
│   ├── vite.config.ts              # vite-plugin-pwa / Workbox
│   ├── Dockerfile
│   ├── src/
│   │   ├── main.tsx
│   │   ├── api/                    # generated OpenAPI client + hooks
│   │   ├── db/                     # Dexie schema + sync engine
│   │   ├── sw/                     # service-worker config, tile caching
│   │   ├── features/
│   │   │   ├── trips/  itinerary/  map/  bookings/  budget/
│   │   │   ├── packing/  collab/   ai-chat/  alerts/
│   │   ├── collab/                 # Yjs doc binding
│   │   └── components/  hooks/  lib/  types/
│   └── tests/                      # vitest + playwright (incl. offline.spec.ts)
│
└── docs/
    ├── architecture.md
    └── api/                        # exported openapi.json
```

---

## Phase 1: Foundation & Project Skeleton

### Purpose
Establish the repository, tooling, containerised dev environment, configuration, and the empty-but-running FastAPI + Postgres + Redis + React stack. After this phase a developer can `docker compose up`, hit a health endpoint, load a blank PWA shell, and run the full test/lint/type pipeline. Nothing domain-specific exists yet, but every later phase plugs into a working harness.

### Tasks

#### 1.1 — Repository, tooling, and CI
**What**: Scaffold backend (uv/FastAPI) and frontend (pnpm/Vite) projects with linting, type-checking, and a CI workflow.

**Design**:
- `backend/pyproject.toml` declares deps: `fastapi`, `uvicorn[standard]`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `pydantic-settings`, `redis`, `celery`, `anthropic`, `authlib`, `pyotp`, `httpx`, `icalendar`; dev: `pytest`, `pytest-asyncio`, `respx`, `testcontainers`, `ruff`, `mypy`.
- `ruff` config: line length 100, target py312, rules `E,F,I,UP,B`. `mypy` strict on `src/`.
- `frontend/package.json`: `react`, `react-dom`, `react-router`, `@tanstack/react-query`, `leaflet`/`react-leaflet`, `dexie`, `yjs`/`y-websocket`, `vite-plugin-pwa`; dev: `vitest`, `@testing-library/react`, `@playwright/test`, `eslint`, `prettier`, `typescript`.
- `.github/workflows/ci.yml` matrix: backend job (`ruff check`, `ruff format --check`, `mypy`, `pytest`), frontend job (`eslint`, `tsc --noEmit`, `vitest run`, `playwright test`), and a `docker build` job for each image.

**Testing**:
- `Unit: import travelplanner.main → app object instantiates without error`.
- `CI: ruff/mypy/eslint/tsc all pass on the empty skeleton` (gate the merge).
- `CI: docker build succeeds for backend, worker, and web images`.

#### 1.2 — Configuration and secrets management
**What**: Central `Settings` object loading all config from environment variables with sane defaults.

**Design**:
```python
class Settings(BaseSettings):
    database_url: str = "postgresql+asyncpg://tp:tp@db:5432/travelplanner"
    redis_url: str = "redis://redis:6379/0"
    llm_provider: Literal["anthropic", "openai", "local"] = "anthropic"
    anthropic_api_key: SecretStr | None = None
    llm_model: str = "claude-sonnet-4-5"
    jwt_secret: SecretStr
    oidc_issuer: str | None = None
    maps_provider: Literal["osm", "google"] = "osm"
    google_maps_api_key: SecretStr | None = None
    amadeus_client_id: SecretStr | None = None
    amadeus_client_secret: SecretStr | None = None
    default_currency: str = "USD"          # ISO 4217
    cors_origins: list[str] = ["http://localhost:5173"]
    model_config = SettingsConfigDict(env_prefix="TP_", env_file=".env")
```
- A `.env.example` documents every variable. Missing required secrets (`jwt_secret`) raise at startup with a clear message.

**Testing**:
- `Unit: env with TP_DATABASE_URL set → Settings.database_url reflects it`.
- `Unit: missing TP_JWT_SECRET → ValidationError naming jwt_secret`.
- `Unit: invalid llm_provider value → ValidationError listing allowed values`.

#### 1.3 — Database engine, Alembic, health checks
**What**: Async SQLAlchemy engine/session, Alembic baseline, and `/healthz` / `/readyz` endpoints.

**Design**:
- `db/base.py`: `create_async_engine(settings.database_url)`, `async_sessionmaker`, declarative `Base`. `get_session()` FastAPI dependency yields a session per request.
- Alembic configured for async; an empty baseline migration `0001_baseline`.
- `GET /healthz` → `{"status":"ok"}` (liveness). `GET /readyz` → checks Postgres `SELECT 1` and Redis `PING`, returns 200/503.

**Testing**:
- `Integration (real, testcontainers): /readyz with live db+redis → 200`.
- `Integration: /readyz with redis down → 503, body names the failing dependency`.
- `Unit: /healthz → 200 {"status":"ok"} without touching db`.

#### 1.4 — PWA shell and offline service worker baseline
**What**: A React app shell that installs as a PWA and precaches the app shell for offline load.

**Design**:
- `vite-plugin-pwa` in `injectManifest` mode; `sw/sw.ts` precaches the app shell, runtime-caches map tiles (`CacheFirst`, max 500 tiles, 30-day expiry) and API GETs (`StaleWhileRevalidate`).
- `manifest.webmanifest`: name, icons, `display: standalone`, theme colour.
- App shell renders an offline indicator bound to `navigator.onLine` + a `online`/`offline` event listener.

**Testing**:
- `Component: offline indicator shows "Offline" when navigator.onLine=false`.
- `E2E (Playwright, offline context): load app, go offline, reload → app shell still renders from cache`.
- `Build: vite build emits a valid manifest and service worker (assert files exist)`.

---

## Phase 2: Identity, Users & Trips Core

### Purpose
Implement authentication and the two foundational aggregates — `users` and `trips` — plus collaborators and destinations. This is the spine every other feature hangs from: you cannot have an itinerary, booking, or expense without a trip and an authenticated owner. Ships full CRUD and the trip-dashboard read path (still without itinerary content).

### Tasks

#### 2.1 — User model and authentication
**What**: `users` table, email/password + OIDC + Google/Apple sign-in, JWT sessions, and optional TOTP 2FA.

**Design**:
- ORM mirrors `data-model-suggestion-1` `users` (id UUID, email, display_name, username, avatar_url, auth_provider ∈ {email_password,google,apple}, timezone, locale, home_currency [ISO 4217], home_airport [IATA], passport_country [ISO 3166], travel_preferences[], dietary_restrictions[], accessibility_needs[], mcp_enabled, timestamps).
- Auth via **Authlib**; OAuth 2.1 with PKCE for social/OIDC; passwords hashed with `argon2`. JWT access (15 min) + refresh (30 day) tokens.
- TOTP: `pyotp`; endpoints `POST /auth/2fa/enable` (returns provisioning URI), `POST /auth/2fa/verify`.
- Endpoints: `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `GET /auth/oidc/{provider}`, `GET /auth/oidc/{provider}/callback`, `GET/PATCH /users/me`.
- `get_current_user` dependency decodes JWT, loads user, 401 on failure.

**Testing**:
- `Unit: register with weak password → 422 with policy message`.
- `Integration (real db): register then login → JWT returned; /users/me with it → 200 user payload`.
- `Integration: login with 2FA enabled and no code → 401 requires_totp; with valid code → 200`.
- `Integration (mocked OIDC): callback with valid code → user upserted, session issued`.
- `Unit: expired JWT → 401`.

#### 2.2 — Trips aggregate and CRUD
**What**: `trips` table and CRUD scoped to the authenticated user/collaborators.

**Design**:
- ORM mirrors suggestion-1 `trips` (status state machine: `planning → confirmed → in_progress → completed | cancelled`; budget_cents/budget_currency, traveller_count, is_ai_generated, ai_prompt, visibility ∈ {private,shared,public}, offline_cached, country_codes[]).
- Pydantic `TripCreate`, `TripUpdate`, `TripRead`. Date validation: `end_date >= start_date`.
- Endpoints: `POST /trips`, `GET /trips` (paginated, filter by status), `GET /trips/{id}`, `PATCH /trips/{id}`, `DELETE /trips/{id}`, `POST /trips/{id}/status` (validates legal transitions).
- Authorization: only owner or collaborator may read; only owner/editor may write; transition rules enforced in `trip_service`.

**Testing**:
- `Unit: status transition planning→completed is rejected (must pass through in_progress)`.
- `Unit: end_date < start_date → 422`.
- `Integration: GET /trips returns only trips where caller is owner or collaborator`.
- `Integration: viewer role PATCH /trips/{id} → 403`.

#### 2.3 — Collaborators and destinations
**What**: `trip_collaborators` (invite/accept) and `destinations` (multi-city) tables and endpoints.

**Design**:
- `trip_collaborators` mirrors suggestion-1 (role ∈ {owner,editor,viewer}, invite_status ∈ {pending,accepted,declined}, invite_email). Owner auto-inserted on trip create.
- `destinations` mirrors suggestion-1 (name, country_code [ISO 3166], city, lat/lng, arrival_date, departure_date, sort_order, timezone). Validation: destination dates fall within trip dates; sort_order unique per trip.
- Endpoints: `POST /trips/{id}/collaborators` (sends invite), `POST /collaborators/{id}/accept|decline`, `GET/POST/PATCH/DELETE /trips/{id}/destinations`.

**Testing**:
- `Integration: invite collaborator by email → pending row; accept → role active, trip appears in their GET /trips`.
- `Unit: destination arrival_date outside trip range → 422`.
- `Integration: deleting a trip cascades to collaborators and destinations`.

#### 2.4 — Trip dashboard read endpoint
**What**: A single aggregated `GET /trips/{id}/dashboard` returning trip + destinations + collaborators (itinerary/bookings/expenses added in later phases).

**Design**:
- `dashboard` assembles a `TripDashboard` schema via eager-loaded queries; later phases extend the response object additively (no breaking changes).
- Sets `ETag` for client cache validation and offline-sync conditional requests.

**Testing**:
- `Integration: dashboard returns nested destinations sorted by sort_order and accepted collaborators`.
- `Integration: conditional GET with matching If-None-Match → 304`.

---

## Phase 3: AI Itinerary Generation (Core Value)

### Purpose
The heart of the product. Build the LLM integration layer and generate a full, structured, day-by-day itinerary from natural-language input plus structured trip parameters, persisting `itinerary_days` and `activities`. After this phase the headline promise — "describe your trip, get a personalised plan" — works end to end. This intentionally ships before booking and collaboration integrations.

### Tasks

#### 3.1 — LLM provider abstraction and structured output
**What**: A provider-agnostic LLM client that returns schema-validated structured output.

**Design**:
```python
class LLMClient(Protocol):
    async def complete(self, system: str, messages: list[Msg]) -> str: ...
    async def structured[T: BaseModel](
        self, system: str, messages: list[Msg], schema: type[T]
    ) -> T: ...
    async def stream(self, system: str, messages: list[Msg]) -> AsyncIterator[str]: ...
```
- `AnthropicClient` implements this via the `anthropic` SDK using tool-use to force JSON conforming to the Pydantic schema; retries with repair prompt on validation failure (max 2).
- Token usage and model recorded for every call (feeds `ai_suggestions.tokens_used`).
- Provider selected by `settings.llm_provider`.

**Testing**:
- `Unit (mocked SDK): structured() returns parsed Pydantic model from a valid tool-call response`.
- `Unit (mocked): malformed JSON then valid on retry → succeeds, retry counted`.
- `Unit (mocked): persistent malformed output → raises LLMStructuredError after max retries`.

#### 3.2 — Itinerary generation service
**What**: Generate `itinerary_days` + `activities` for a trip from its parameters and a natural-language prompt.

**Design**:
- Input: trip (dates, destinations, budget, traveller_count, preferences) + free-text `prompt`.
- System prompt template (stored in `integrations/llm/prompts/itinerary.py`):
  > "You are an expert local travel planner. Produce a realistic day-by-day plan. For each day output ordered activities with name, category (one of {enum}), approximate start/end times, a one-line description, an estimated cost in the trip currency, and lat/lng when known. Respect the budget of {budget} {currency} across {traveller_count} travellers, the stated interests {preferences}, opening hours, and avoid backtracking across the map. Output only valid structured data."
- Output schema:
```python
class GeneratedActivity(BaseModel):
    name: str; category: ActivityCategory
    start_time: time | None; end_time: time | None
    description: str; estimated_cost_cents: int | None
    cost_currency: str = "USD"; latitude: float | None; longitude: float | None
class GeneratedDay(BaseModel):
    day_number: int; day_date: date; title: str
    activities: list[GeneratedActivity]
class GeneratedItinerary(BaseModel):
    days: list[GeneratedDay]
```
- Persist to `itinerary_days` and `activities` (`is_ai_suggested=True`, `is_ai_generated=True` on trip; store `ai_prompt`). Records an `ai_suggestions` row (type `itinerary`).
- Endpoint `POST /trips/{id}/generate` supports `stream=true` (SSE) to render days incrementally, matching the chat-first UX of Layla/Mindtrip.
- Coordinates missing from the LLM are backfilled via geocoding (Phase 6 maps; until then nullable).

**Testing**:
- `Unit (mocked LLM): 3-day Paris trip → 3 itinerary_days persisted with activities, day_numbers 1..3`.
- `Unit: generated day_date outside trip range → clamped/rejected, logged`.
- `Integration (mocked LLM, real db): POST /generate then GET /dashboard → itinerary present`.
- `Integration: stream=true → SSE emits day events in order, final event closes stream`.

#### 3.3 — Itinerary days and activities CRUD
**What**: Manual editing of days and activities (add, edit, reorder, delete) so users can adjust the AI plan.

**Design**:
- ORM mirrors suggestion-1 `itinerary_days` (weather_json nullable JSONB) and `activities` (category enum, times, lat/lng, place_id, costs, is_booked, booking_id, is_ai_suggested, sort_order, vote_score, notes).
- Endpoints: `POST/PATCH/DELETE /days/{id}`, `POST/PATCH/DELETE /activities/{id}`, `POST /days/{id}/activities/reorder` (accepts ordered id list → updates sort_order transactionally).
- `dashboard` response extended with `itinerary` (days→activities).

**Testing**:
- `Integration: reorder activities → sort_order persisted in given order`.
- `Unit: delete day cascades to its activities`.
- `Integration: edit AI activity → is_ai_suggested stays true but content updates`.

---

## Phase 4: Maps, Weather, Geocoding & Local Recommendations

### Purpose
Make the itinerary spatial and contextual: render every stop on a map, geocode places, attach weather per day, and surface authentic local recommendations via RAG. This phase turns a text plan into the visual, map-centred experience users expect and supplies the data that weather-replanning and packing lists (later) depend on.

### Tasks

#### 4.1 — Geocoding and POI search
**What**: Geocode activity addresses and provide a place-search endpoint backed by Nominatim/Overpass (Google optional).

**Design**:
- `integrations/maps/base.py`:
```python
class MapsProvider(Protocol):
    async def geocode(self, query: str, near: LatLng | None) -> list[Place]: ...
    async def reverse(self, point: LatLng) -> Place | None: ...
    async def search_poi(self, near: LatLng, category: str, radius_m: int) -> list[Place]: ...
```
- `Place` carries name, lat/lng, address, `place_id`, category. Selected via `settings.maps_provider`.
- Endpoint `GET /search/places?q=&lat=&lng=`. Results cached in Redis (24 h). Nominatim usage respects the 1 req/s policy via a Redis token-bucket limiter.
- Activities with null coordinates are backfilled on save by geocoding `name + destination city`.

**Testing**:
- `Unit (respx-mocked Nominatim): geocode("Eiffel Tower","Paris") → Place with expected lat/lng`.
- `Integration: saving an activity without coords triggers a geocode and stores lat/lng`.
- `Unit: rate limiter blocks the 2nd call within 1s and retries after the window`.

#### 4.2 — Map rendering and GeoJSON route
**What**: Frontend map view plotting stops and a day route, and a backend GeoJSON endpoint.

**Design**:
- `GET /trips/{id}/geojson?day=` returns a **GeoJSON (RFC 7946)** `FeatureCollection`: one `Point` per activity (properties: name, category, sort_order, start_time) and an optional `LineString` connecting the day's stops in order.
- Frontend `react-leaflet` map with OSM tiles, numbered markers, day filter, and split-pane list+map (Wanderlog/Mindtrip pattern). Tiles runtime-cached by the service worker for offline use.
- OSM attribution control rendered (ODbL requirement).

**Testing**:
- `Unit: geojson endpoint → valid FeatureCollection; activities without coords omitted from features`.
- `Component: map renders one marker per geocoded activity; day filter hides others`.
- `E2E (offline): previously viewed trip map renders cached tiles offline`.

#### 4.3 — Weather integration
**What**: Attach a daily weather forecast to each itinerary day via Open-Meteo.

**Design**:
- `integrations/weather/openmeteo.py`: `async def forecast(lat, lng, start, end) -> list[DayWeather]` returning high/low °C, WMO condition code → label, precip %.
- A Celery task `refresh_trip_weather(trip_id)` runs on trip create/update and daily for in-progress trips, writing `itinerary_days.weather_json` (`{"high_c","low_c","condition","precip_pct"}`).
- Open-Meteo only forecasts ~16 days ahead; for further-out trips weather is fetched lazily as the date enters range. CC BY 4.0 attribution surfaced.

**Testing**:
- `Unit (respx-mocked): forecast maps WMO code 61 → "rain", populates precip_pct`.
- `Integration: refresh_trip_weather writes weather_json for each in-range day`.
- `Unit: trip > 16 days out → no forecast written, no error`.

#### 4.4 — RAG over curated destination content
**What**: Ground recommendations in curated, attributable content using pgvector retrieval.

**Design**:
- `destination_docs(id, destination_key, title, body, source_url, embedding vector(1536))`. Curated/seed content (OSM POI descriptions, public-domain guides) ingested by an embedding pipeline.
- `rag/retrieve.py`: embed the query, `ORDER BY embedding <=> :q LIMIT k`, return chunks + sources.
- Itinerary generation (3.2) and a `local_briefing` AI feature inject retrieved chunks into the prompt, improving on generic "top-10" lists (an identified opportunity in features.md).

**Testing**:
- `Unit (mocked embeddings, real pgvector): retrieve returns nearest chunks for a seeded destination`.
- `Integration: generation prompt for a destination with docs includes a retrieved snippet (assert on prompt build)`.

---

## Phase 5: Real-Time Collaboration & Group Voting

### Purpose
Deliver the Wanderlog-class differentiator: Google-Docs-style multi-user itinerary editing plus group voting on activities. CRDT-based collaboration also underpins offline-then-merge sync (Phase 8). After this phase a group can plan a trip together in real time and reach consensus by voting.

### Tasks

#### 5.1 — Yjs collaboration server and persistence
**What**: A y-websocket endpoint per trip with Postgres persistence and auth.

**Design**:
- `realtime/`: y-websocket server (or FastAPI WebSocket bridging Yjs updates) keyed by `room = trip:{id}`. JWT validated on connect; collaborator role checked (viewers join read-only).
- The shared Yjs doc holds the editable itinerary (days/activities ordering, titles, notes). A debounced server hook projects the Yjs doc into relational `itinerary_days`/`activities` (source of truth for queries, search, export) every ~2 s of quiescence.
- Presence (cursors, who's online) via the Yjs awareness protocol; presence state held in Redis.

**Testing**:
- `Integration: two clients edit the same trip doc → both converge to identical state (CRDT merge)`.
- `Integration: viewer connects → receives updates but writes are rejected`.
- `Integration: doc change → after debounce, relational activities reflect the new order`.

#### 5.2 — Activity voting and consensus
**What**: `activity_votes` table and group voting endpoints with aggregate scoring.

**Design**:
- ORM mirrors suggestion-1 `activity_votes` (vote ∈ {-1,0,1}, unique per (activity,user)). `activities.vote_score` is the maintained sum.
- Endpoints: `POST /activities/{id}/vote {vote}`, `GET /trips/{id}/votes` (per-activity tallies).
- `vote_score` updated transactionally on each vote (upsert + recompute) and broadcast over the trip's Yjs awareness channel so tallies update live.

**Testing**:
- `Unit: changing a vote from +1 to -1 adjusts vote_score by -2, not -1`.
- `Integration: second vote by same user on same activity upserts (no duplicate row)`.
- `Integration: vote → updated tally pushed to connected clients`.

#### 5.3 — AI group preference reconciliation
**What**: An AI feature that proposes a balanced consensus itinerary from collaborators' differing preferences and votes.

**Design**:
- `POST /trips/{id}/ai/reconcile`: gathers each accepted collaborator's `travel_preferences`/`dietary_restrictions` and current `vote_score`s, prompts the LLM to propose adjustments (swap low-vote activities, balance interests), returns a diff as an `ai_suggestions` row (type `activity`) the group can apply.
- Applying a suggestion writes through the collaboration doc so all members see the change live.

**Testing**:
- `Unit (mocked LLM): two travellers (food vs. outdoor) → suggestion includes at least one of each category`.
- `Integration: apply reconciliation suggestion → activities updated and is_applied=true`.

---

## Phase 6: Booking Integration & Confirmation Email Parsing

### Purpose
Connect live booking and capture existing reservations. Build the provider-abstracted booking layer (flights/hotels via Amadeus; activities via OCTO/Viator/GetYourGuide) and the TripIt-class email parser that turns confirmation emails into structured `bookings`. After this phase the app covers research → search → book → confirmation in one place — the full-lifecycle gap identified in research.

### Tasks

#### 6.1 — Bookings model and manual entry
**What**: `bookings` table and manual CRUD (the baseline every source maps onto).

**Design**:
- ORM mirrors suggestion-1 `bookings`: booking_type enum, status state machine (`pending → confirmed → completed | cancelled | no_show`), provider, provider_ref, confirmation_code, start/end datetime (TIMESTAMPTZ, ISO 8601), location + lat/lng, cost_cents/currency, `source` enum, `raw_email_id`, `documents_json` (`[{type,url,filename}]`), and type-specific `details_json` (flight: airline/flight_number/IATA airports/cabin/seat; hotel: name/room_type/check_in/check_out/stars; activity: octo_booking_id/ticket_count).
- Linking an activity to a booking sets `activities.is_booked` and `booking_id`.
- Endpoints: `POST/GET/PATCH/DELETE /trips/{id}/bookings`; `dashboard` extended with a bookings timeline.

**Testing**:
- `Unit: flight booking with details_json validated against FlightDetails schema → 201`.
- `Unit: illegal status transition confirmed→pending → 422`.
- `Integration: link booking to activity → activity.is_booked=true`.

#### 6.2 — Booking provider abstraction + Amadeus adapter
**What**: One internal interface over flight/hotel suppliers, implemented first for Amadeus self-service.

**Design**:
```python
class BookingProvider(Protocol):
    async def search_flights(self, q: FlightQuery) -> list[FlightOffer]: ...
    async def search_hotels(self, q: HotelQuery) -> list[HotelOffer]: ...
    async def price(self, offer_id: str) -> PricedOffer: ...
    async def book(self, offer_id: str, travellers: list[Traveller]) -> BookingResult: ...
```
- `AmadeusProvider` uses the `amadeus` SDK; OAuth 2.0 client-credentials token cached in Redis until expiry. IATA NDC-compatible references stored in `bookings.provider_ref`.
- Endpoints: `POST /search/flights`, `POST /search/hotels` (live pricing, cached briefly), `POST /trips/{id}/bookings/from-offer`.
- Skyscanner and Booking.com Demand adapters scaffolded behind the same Protocol (config-selectable); only Amadeus is wired live in MVP-plus.

**Testing**:
- `Unit (respx-mocked Amadeus): search_flights maps API response → FlightOffer list`.
- `Unit: token cached and reused; expired token triggers refresh`.
- `Integration: from-offer → booking persisted with source=amadeus, provider_ref set`.
- `Integration_real (@real, optional, Amadeus sandbox): live search returns ≥1 offer`.

#### 6.3 — OCTO activity booking adapter
**What**: Book tours/activities through an OCTO-compliant interface (Viator/GetYourGuide).

**Design**:
- `integrations/booking/octo.py` implements the OCTO 1.x core flow: `get_products`, `get_availability`, `create_booking`, `confirm_booking`. Viator and GetYourGuide are thin adapters supplying credentials/base URLs.
- `octo_booking_id` stored in `bookings.details_json`; status mapped to the internal booking state machine.

**Testing**:
- `Unit (mocked OCTO): availability + create + confirm → confirmed booking with octo_booking_id`.
- `Unit: OCTO error (sold out) → 409 surfaced, no booking row created`.

#### 6.4 — Confirmation email parsing (Gmail/Outlook + LLM)
**What**: Auto-import bookings from forwarded emails or connected inboxes via LLM structured extraction.

**Design**:
- `connected_accounts` table (suggestion-1) stores Gmail/Outlook OAuth tokens (RFC 6749). A Celery task `poll_inbox(account_id)` runs on a schedule; also a forwarding address (`plans+{user}@…`) ingests forwarded mail.
- `parse_confirmation(raw_email)`: heuristically pre-filter travel emails, then LLM `structured()` extraction into a `ParsedBooking` schema (type, provider, confirmation_code, datetimes, locations, cost, details). The raw email id is stored in `bookings.raw_email_id` for re-parsing; `source=email_parsed`.
- De-duplication: match on `confirmation_code` + type before insert.
- Endpoints: `POST /accounts/connect/{provider}` (OAuth), `POST /trips/{id}/bookings/parse-email` (manual paste/forward), `GET /accounts`.

**Testing**:
- `Fixture: 6 committed sample emails (airline, hotel, OTA, car, rail, activity) → each parses to correct booking_type and confirmation_code`.
- `Unit: duplicate confirmation_code → no second booking inserted`.
- `Unit (mocked LLM): non-travel email → classified non-booking, skipped`.
- `Integration (mocked Gmail API): poll_inbox enqueues parse tasks for new travel mail only`.

---

## Phase 7: Budget, Expenses, Packing & Calendar Export

### Purpose
Round out the trip lifecycle with money and logistics: multi-currency expense tracking with per-person splitting and settlement, an AI packing-list generator from itinerary context, and iCalendar export. These are the "should-have" features that distinguish a full platform from a plan generator.

### Tasks

#### 7.1 — Expenses, splitting, and multi-currency
**What**: `expenses` + `expense_splits` tables with per-person splitting and home-currency conversion.

**Design**:
- ORM mirrors suggestion-1: `expenses` (category enum, amount_cents/currency [ISO 4217], amount_home_cents, exchange_rate, paid_by, paid_at, receipt_url, booking_id, split_type ∈ {equal,custom,solo}, is_reimbursed) and `expense_splits` (user_id, share_cents, is_settled).
- `currency/rates.py` fetches daily ECB/exchangerate.host rates into Redis; conversion to the user's `home_currency` computes `amount_home_cents` + `exchange_rate` at entry time.
- On `split_type=equal`, splits auto-generated across accepted collaborators; `custom` accepts explicit shares summing to the total (validated).
- `GET /trips/{id}/budget` returns per-category totals (home currency), per-person paid/owes/balance, and minimal settlement transfers ("who pays whom").
- `trips.spent_cents` maintained on expense write.

**Testing**:
- `Unit: equal split of 8500 cents across 3 → [2834,2833,2833] (no lost cents)`.
- `Unit: custom shares not summing to total → 422`.
- `Unit (mocked rates): EUR expense for USD-home user → amount_home_cents uses cached rate`.
- `Integration: settlement output nets transfers to the minimum number of payments`.

#### 7.2 — AI packing-list generator
**What**: Generate a packing list from itinerary context (climate, activities, duration) into `packing_items`.

**Design**:
- ORM mirrors suggestion-1 `packing_items` (category enum, name, quantity, is_packed, is_ai_suggested, sort_order, per user).
- `POST /trips/{id}/packing/generate`: prompt includes destinations, trip length, activity categories, and per-day weather; LLM returns categorised items via `structured()`; persisted with `is_ai_suggested=true`. Records an `ai_suggestions` row (type `packing_list`).
- Manual CRUD + `PATCH /packing/{id}` to toggle `is_packed`.

**Testing**:
- `Unit (mocked LLM): rainy 7-day cold-climate trip → list includes "rain jacket" and warm layers`.
- `Integration: generate then GET → items present, grouped by category`.
- `Unit: toggle is_packed persists`.

#### 7.3 — iCalendar and PDF/shareable export
**What**: Export bookings + activities as `.ics` (RFC 5545) and the itinerary as a shareable link / PDF.

**Design**:
- `GET /trips/{id}/calendar.ics`: emits VEVENTs for flights (with airports), hotel check-in/out, and timed activities, using the `icalendar` lib and TIMESTAMPTZ → floating/zoned times.
- `GET /trips/{id}/share`: creates a read-only public token (respects `visibility`); a server-rendered shareable page. PDF generated from the same view (headless render) for offline sharing parity with competitors.

**Testing**:
- `Unit: ics export validates against an iCalendar parser; flight VEVENT has correct DTSTART/DTEND in UTC`.
- `Integration: share link for a private trip → 403 unless visibility=shared/public`.
- `E2E: export PDF → non-empty PDF with the trip title`.

---

## Phase 8: Offline-First Sync & In-Trip Alerts

### Purpose
Deliver the project's signature differentiator — a genuinely offline-first app, not a PDF fallback — plus real-time in-trip alerts. The client caches the full trip (itinerary, bookings, documents, map tiles) at confirmation time and supports offline edits that merge on reconnect; the backend pushes flight/check-in alerts and weather-adaptive replanning.

### Tasks

#### 8.1 — Sync protocol and offline cache
**What**: A delta-sync API and a Dexie-backed client store enabling full offline use and offline edits.

**Design**:
- `GET /sync/trips/{id}?since=<cursor>` returns changed entities since a cursor (per-entity `updated_at` + tombstones for deletes); `POST /sync/trips/{id}` accepts a batch of client mutations with client-generated UUIDs.
- Conflict policy: itinerary edits flow through the Yjs CRDT (Phase 5), so they merge automatically; non-CRDT entities (expenses, packing toggles, bookings) use last-write-wins by `updated_at` with a server-returned conflict list for the rare clash.
- Client: Dexie mirrors the trip aggregate; a sync engine flushes a mutation queue on reconnect. "Cache for offline" on a trip precaches its map tiles and `documents_json` files into the service-worker cache; sets `trips.offline_cached=true`.

**Testing**:
- `Integration: edit offline (queued), reconnect → mutations POSTed, server state updated`.
- `Integration: concurrent expense edit on two devices → conflict reported, last-write-wins applied`.
- `E2E (Playwright offline): cache trip, go offline, view itinerary+bookings+map, toggle a packing item; reconnect → toggle persisted server-side`.

#### 8.2 — Alerts: flight status, gate changes, check-in reminders
**What**: Background monitoring that pushes flight delay/gate and hotel check-in alerts.

**Design**:
- Celery beat schedules `poll_flight_status(booking_id)` for upcoming flight bookings (via Amadeus flight-status or an airline status feed), comparing against stored `details_json`; changes create a notification and update the booking.
- Check-in reminders scheduled from hotel `start_datetime`/check-in time.
- Delivery via Web Push (service worker `push` handler) and an in-app inbox; an `audit_log` entry records each alert.

**Testing**:
- `Unit (mocked status API): gate change detected → notification created, details_json updated`.
- `Unit: check-in reminder scheduled at (check_in_date − configurable lead time)`.
- `Integration: Web Push payload delivered to a subscribed service worker (mocked push service)`.

#### 8.3 — Weather-adaptive replanning
**What**: AI re-routes a day when weather turns bad (e.g. surface indoor alternatives), conversationally.

**Design**:
- `POST /trips/{id}/ai/replan {day_id, instruction?}`: if a day's `weather_json.precip_pct` is high (or per explicit instruction like "it's raining, suggest indoor alternatives"), the LLM proposes swapping outdoor activities for indoor ones (RAG-grounded), returned as an `ai_suggestions` row (type `replan_weather`) with a before/after diff.
- Applying writes through the collaboration doc; original AI plan preserved in `ai_suggestions` for comparison.

**Testing**:
- `Unit (mocked LLM): rainy day with 2 outdoor activities → suggestion replaces ≥1 with an indoor category`.
- `Integration: apply replan → day activities updated, suggestion is_applied=true, original retained`.

---

## Phase 9: Security, Compliance, Audit & Hardening

### Purpose
Travel data is sensitive PII (passport, location history, companions). This phase implements the audit log, GDPR workflows, OWASP hardening, and rate limiting before any public deployment. It is additive and can be hardened incrementally but must complete before launch.

### Tasks

#### 9.1 — Audit log
**What**: Append-only, partitioned `audit_log` capturing every mutation across actors (user/system/ai/email_parser/booking_api).

**Design**:
- ORM mirrors suggestion-1 `audit_log` (PARTITION BY RANGE(created_at), monthly partitions auto-created by a Celery task). A SQLAlchemy event hook / service-layer wrapper writes entries with `entity_type`, `entity_id`, and a JSONB `changes_json` diff.

**Testing**:
- `Integration: update an activity → audit_log row with actor_type=user and field diff`.
- `Unit: AI-applied change → actor_type=ai`.
- `Integration: monthly partition auto-created for the current month`.

#### 9.2 — GDPR: consent, export, erasure
**What**: Consent management, data export, and right-to-erasure for EU compliance.

**Design**:
- `GET /users/me/export` → a complete JSON (and zip with documents) of the user's trips, bookings, expenses, and account data.
- `DELETE /users/me` → soft-delete then a scheduled hard-purge (anonymises audit rows, revokes `connected_accounts` tokens, removes from collaborator lists, drops documents). Consent flags stored on the user record; data-minimisation review on PII fields (passport optional, encrypted at rest).

**Testing**:
- `Integration: export contains all trips/bookings/expenses for the user and nothing belonging to others`.
- `Integration: erasure revokes OAuth tokens and removes the user from shared trips while preserving co-owners' data`.
- `Unit: passport_country/number stored encrypted (ciphertext != plaintext at rest)`.

#### 9.3 — OWASP hardening and rate limiting
**What**: Address the OWASP Top 10 risks most relevant to travel PII and add API rate limiting.

**Design**:
- Broken access control (A01): centralised authorization checks on every trip-scoped route (owner/collaborator + role), covered by tests. Injection (A03): exclusively parameterised SQLAlchemy queries; Pydantic validation on all input. Security misconfig: strict CORS from `settings.cors_origins`, security headers (CSP, HSTS), secrets only via env. Redis token-bucket rate limiting per user/IP on auth, search, and AI endpoints.
- Dependency scanning (`pip-audit`, `npm audit`) in CI.

**Testing**:
- `Integration: user A cannot read/modify user B's trip (403) across every trip-scoped endpoint (parametrised)`.
- `Integration: exceeding the AI-endpoint rate limit → 429 with Retry-After`.
- `Unit: response includes CSP and HSTS headers`.
- `CI: pip-audit/npm audit fail the build on a known-vulnerable dependency`.

---

## Phase 10: MCP Server & Agentic Booking (Backlog / Differentiator)

### Purpose
Expose the platform to AI assistants and lay groundwork for agentic end-to-end booking — the emerging frontier flagged in research (Mindtrip/Sabre/PayPal) and standards (MCP). Optional and clearly separated so the core product ships without it.

### Tasks

#### 10.1 — MCP server
**What**: An MCP server exposing trip read/write tools, OAuth 2.1-protected.

**Design**:
- `mcp/server.py` (Python `mcp` SDK) exposes tools mirroring the REST surface: `list_trips`, `get_trip`, `create_trip`, `generate_itinerary`, `add_activity`, `add_booking`, `generate_packing_list`, `get_budget`. Scopes map to OAuth 2.1 access (PKCE, per-tool scopes à la TREK's 27 scopes). Gated by `users.mcp_enabled`.

**Testing**:
- `Integration: MCP client calls get_trip with a valid token → trip returned; missing scope → denied`.
- `Unit: create_trip tool validates the same Pydantic schema as the REST route`.

#### 10.2 — Agentic booking flow (experimental)
**What**: A guarded multi-step flow where an assistant searches, prices, and books on the user's behalf with explicit confirmation.

**Design**:
- A stateful `booking_session` (pending → priced → awaiting_confirmation → booked|abandoned) requiring an explicit user confirmation step before `book()`; payment delegated to the OTA/partner checkout (keeps the app out of PCI scope, mirroring Google Travel's no-payment-processing model). Every step audit-logged.

**Testing**:
- `Integration (mocked provider): full search→price→confirm→book session reaches booked with an audit trail`.
- `Unit: book() called without the awaiting_confirmation→confirm step → rejected`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Skeleton          ─── required by everything
    │
Phase 2: Identity, Users & Trips        ─── requires Phase 1
    │
Phase 3: AI Itinerary Generation        ─── requires Phase 2   ◀ core value ships here
    │
    ├── Phase 4: Maps, Weather, RAG      ─── requires Phase 3   ┐ can parallel
    ├── Phase 5: Collaboration & Voting  ─── requires Phase 3   ┘ (4 and 5 concurrent)
    │
Phase 6: Booking & Email Parsing        ─── requires Phase 3 (links activities→bookings);
    │                                        benefits from Phase 4 geocoding
    │
    ├── Phase 7: Budget, Packing, Export ─── requires Phase 6 (expenses link bookings),
    │                                        Phase 4 (packing uses weather)  ┐ can parallel
    └── Phase 8: Offline Sync & Alerts   ─── requires Phase 5 (CRDT) + 6 (bookings)
         │                                   + 4 (tiles/weather)              ┘ (7 and 8 concurrent)
         │
Phase 9: Security, GDPR, Hardening       ─── requires 2–8 (cross-cutting; complete before launch)
    │
Phase 10: MCP & Agentic Booking          ─── requires Phase 6; optional/backlog
```

**Parallelism opportunities**
- Phases **4 and 5** can be built concurrently once Phase 3 lands (different subsystems: maps/weather/RAG vs. realtime collaboration).
- Phases **7 and 8** can be built concurrently once Phase 6 (and 4/5) land.
- Phase 9 hardening can begin incrementally alongside Phase 6+ but must be fully signed off before public launch.

**MVP cut line:** Phases 1–5 plus the email-parsing and manual-booking parts of Phase 6 deliver the features.md "Must-have (MVP)" set (AI itinerary, editable day-by-day + map, offline-first shell, collaboration, confirmation parsing, export). Phases 6 (live booking) + 7 are the "Should-have (v1.1)" tier. Phase 10 is "Nice-to-have (backlog)".

---

## Definition of Done (per phase)

A phase is complete only when all of the following hold:

1. All tasks in the phase are implemented.
2. All unit and mocked-integration tests pass; real-integration tests pass where dependencies are configured (others skip cleanly, marked `@real`).
3. Linting and formatting pass: `ruff check`, `ruff format --check` (backend); `eslint`, `prettier --check` (frontend).
4. Type checking passes: `mypy` (backend, strict on `src/`); `tsc --noEmit` (frontend).
5. `docker compose build` succeeds for all changed images and `docker compose up` reaches a healthy `/readyz`.
6. The phase's headline capability works end-to-end (demonstrated by at least one E2E test).
7. New configuration options are documented in `.env.example`.
8. New API endpoints appear in the auto-generated OpenAPI 3.1 spec exported to `docs/api/openapi.json`.
9. Alembic migration(s) created and reversible for any schema change (`alembic upgrade head` then `downgrade -1` clean).
10. New third-party data sources have attribution recorded in `ATTRIBUTION.md` (OSM ODbL, Open-Meteo CC BY 4.0).
11. Security-relevant routes have an authorization test; no new `pip-audit`/`npm audit` high-severity findings.
```
