# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Travel Planning & Itinerary · Created: 2026-05-25

## Philosophy

Core operational entities — users and trips — are relational tables with indexed columns for user-scoped queries and date-range filtering. Variable-structure data — itinerary days with activities, bookings with type-specific details, expenses with splits, packing lists, collaborators with votes, and weather data — lives in JSONB columns with GIN indexes.

Travel planners have a strongly trip-centric access pattern: the dominant UI operation is "load my trip dashboard showing the full day-by-day itinerary with activities, bookings, budget, and weather." Embedding the entire itinerary, bookings, expenses, and packing list on a single trip row means the dashboard is a single-row read. This is particularly valuable for offline-first operation — caching one row per trip gives the traveller everything they need without connectivity.

The trade-off is that cross-trip analytics (total travel spend across all trips, most-visited destinations) require JSONB extraction. But for a consumer travel app where each user typically has 1-3 active trips and the primary view is a trip dashboard with full detail, the schema simplicity and offline-sync friendliness (fewer tables to sync) pay for themselves.

**Best for:** Teams building an MVP where rapid iteration on trip features, minimal schema migrations, fast dashboard loading, and efficient offline-first sync for travellers without connectivity are priorities.

**Trade-offs:**
- Pro: 4 tables — simple schema, fast to deploy, easy offline sync
- Pro: Trip dashboard is a single-row read with full itinerary, bookings, and budget
- Pro: New activity types, booking providers, and expense categories require no migration
- Pro: Offline caching is one row per trip — ideal for PWA/native sync
- Con: Cross-trip analytics require JSONB extraction
- Con: Complex trips (30-day backpacking) can produce large JSONB
- Con: No FK enforcement on booking/activity references within JSONB
- Con: Concurrent collaborative editing on JSONB requires application-level conflict resolution

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 3166 | Country codes in destination and booking JSONB |
| ISO 4217 | Currency codes in expenses and budget fields |
| ISO 8601 | Timestamps and dates throughout |
| GeoJSON (RFC 7946) | Coordinates in activity JSONB for map rendering |
| iCalendar (RFC 5545) | Calendar export from itinerary JSONB |
| OpenAPI 3.1 | REST API documented in OpenAPI |
| JSON Schema 2020-12 | Trip data validation |
| OAuth 2.0 / OIDC | User auth; Gmail sync; GDS API authorisation |
| GDPR | Travel PII as sensitive personal data |
| OWASP Top 10 | Web application security baseline |
| MCP | AI assistant integration |

---

## Users

```sql
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               TEXT UNIQUE NOT NULL,
    display_name        TEXT NOT NULL,
    username            TEXT UNIQUE NOT NULL,
    avatar_url          TEXT,
    auth_provider       TEXT NOT NULL CHECK (auth_provider IN (
                            'email_password','google','apple'
                        )),
    timezone            TEXT NOT NULL DEFAULT 'America/New_York',
    locale              TEXT NOT NULL DEFAULT 'en-US',
    home_currency       TEXT NOT NULL DEFAULT 'USD',
    preferences_json    JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "home_airport": "SFO",
    --   "passport_country": "US",
    --   "travel_preferences": ["cultural","food","outdoor"],
    --   "dietary_restrictions": ["vegetarian"],
    --   "accessibility_needs": [],
    --   "preferred_cabin_class": "economy",
    --   "preferred_hotel_stars": 3
    -- }
    connected_accounts_json JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "provider": "gmail", "email": "user@gmail.com",
    --   "access_token": "...", "refresh_token": "...",
    --   "token_expires_at": "2026-06-01T00:00:00Z",
    --   "sync_enabled": true, "last_sync_at": "2026-05-25T10:00:00Z"
    -- }]
    settings_json       JSONB NOT NULL DEFAULT '{}',
    mcp_json            JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_users_username ON users (username);
```

---

## Trips

```sql
CREATE TABLE trips (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_by          UUID NOT NULL REFERENCES users(id),
    title               TEXT NOT NULL,
    description         TEXT,
    trip_type           TEXT CHECK (trip_type IN (
                            'leisure','business','road_trip','backpacking',
                            'cruise','family','honeymoon','group','solo'
                        )),
    status              TEXT NOT NULL CHECK (status IN (
                            'planning','confirmed','in_progress',
                            'completed','cancelled'
                        )) DEFAULT 'planning',
    start_date          DATE NOT NULL,
    end_date            DATE NOT NULL,
    cover_photo_url     TEXT,
    budget_cents        BIGINT,
    budget_currency     TEXT NOT NULL DEFAULT 'USD',
    spent_cents         BIGINT NOT NULL DEFAULT 0,
    traveller_count     INTEGER NOT NULL DEFAULT 1,
    is_ai_generated     BOOLEAN NOT NULL DEFAULT FALSE,
    ai_prompt           TEXT,
    visibility          TEXT NOT NULL CHECK (visibility IN (
                            'private','shared','public'
                        )) DEFAULT 'private',
    collaborators_json  JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "user_id": "uuid", "display_name": "Alice",
    --   "avatar_url": "...", "role": "editor",
    --   "invite_status": "accepted", "joined_at": "2026-05-20"
    -- }]
    destinations_json   JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "name": "Paris", "country_code": "FR",
    --   "city": "Paris", "latitude": 48.8566, "longitude": 2.3522,
    --   "arrival_date": "2026-07-01", "departure_date": "2026-07-04",
    --   "timezone": "Europe/Paris", "sort_order": 1
    -- }, {
    --   "id": "uuid", "name": "Barcelona", "country_code": "ES",
    --   "arrival_date": "2026-07-04", "departure_date": "2026-07-08",
    --   "sort_order": 2
    -- }]
    itinerary_json      JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "date": "2026-07-01", "day_number": 1, "destination_id": "uuid",
    --   "title": "Arrival in Paris",
    --   "weather": {"high_c": 28, "low_c": 18, "condition": "sunny", "precip_pct": 5},
    --   "activities": [{
    --     "id": "uuid", "name": "Eiffel Tower",
    --     "category": "sightseeing",
    --     "start_time": "10:00", "end_time": "12:00",
    --     "latitude": 48.8584, "longitude": 2.2945,
    --     "address": "Champ de Mars, 5 Avenue Anatole France",
    --     "estimated_cost_cents": 2900, "cost_currency": "EUR",
    --     "is_booked": true, "booking_id": "uuid",
    --     "is_ai_suggested": false,
    --     "vote_score": 3, "votes": [
    --       {"user_id": "uuid", "vote": 1},
    --       {"user_id": "uuid", "vote": 1}
    --     ],
    --     "sort_order": 1, "notes": "Book skip-the-line tickets"
    --   }, {
    --     "id": "uuid", "name": "Lunch at Le Comptoir",
    --     "category": "food", "start_time": "12:30", "end_time": "14:00",
    --     "sort_order": 2
    --   }]
    -- }]
    bookings_json       JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "type": "flight", "status": "confirmed",
    --   "provider": "amadeus", "provider_ref": "ABC123",
    --   "confirmation_code": "XYZABC",
    --   "title": "SFO → CDG — Air France AF83",
    --   "start_datetime": "2026-07-01T10:30:00-07:00",
    --   "end_datetime": "2026-07-02T07:15:00+02:00",
    --   "cost_cents": 85000, "cost_currency": "USD",
    --   "source": "email_parsed",
    --   "details": {
    --     "airline": "AF", "flight_number": "AF83",
    --     "departure_airport": "SFO", "arrival_airport": "CDG",
    --     "cabin_class": "economy", "seat": "23A"
    --   },
    --   "documents": [
    --     {"type": "e_ticket", "url": "s3://...", "filename": "boarding_pass.pdf"}
    --   ]
    -- }, {
    --   "id": "uuid", "type": "hotel", "status": "confirmed",
    --   "title": "Hôtel de Ville — 3 nights",
    --   "start_datetime": "2026-07-01T15:00:00+02:00",
    --   "end_datetime": "2026-07-04T11:00:00+02:00",
    --   "cost_cents": 45000, "cost_currency": "EUR",
    --   "details": {
    --     "hotel_name": "Hôtel de Ville",
    --     "room_type": "double", "stars": 3,
    --     "check_in": "15:00", "check_out": "11:00"
    --   }
    -- }]
    expenses_json       JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "category": "food",
    --   "description": "Dinner at Le Comptoir",
    --   "amount_cents": 8500, "currency": "EUR",
    --   "amount_home_cents": 9200, "exchange_rate": 1.0824,
    --   "paid_by": "uuid", "paid_at": "2026-07-01",
    --   "receipt_url": "s3://...",
    --   "split_type": "equal",
    --   "splits": [
    --     {"user_id": "uuid", "share_cents": 4600, "is_settled": false},
    --     {"user_id": "uuid", "share_cents": 4600, "is_settled": false}
    --   ]
    -- }]
    budget_summary_json JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "total_spent_home_cents": 142000,
    --   "by_category": {
    --     "accommodation": 45000, "transportation": 85000,
    --     "food": 8500, "activities": 3500
    --   },
    --   "budget_remaining_cents": 58000,
    --   "per_person_avg_cents": 71000,
    --   "settlements": [
    --     {"from": "uuid", "to": "uuid", "amount_cents": 12500}
    --   ]
    -- }
    packing_json        JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "user_id": "uuid",
    --   "category": "clothing", "name": "Rain jacket",
    --   "quantity": 1, "is_packed": false,
    --   "is_ai_suggested": true, "sort_order": 1
    -- }]
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_trips_creator ON trips (created_by);
CREATE INDEX idx_trips_dates ON trips (start_date, end_date);
CREATE INDEX idx_trips_status ON trips (status)
    WHERE status IN ('planning','confirmed','in_progress');
CREATE INDEX idx_trips_itinerary ON trips USING GIN (itinerary_json);
CREATE INDEX idx_trips_bookings ON trips USING GIN (bookings_json);
CREATE INDEX idx_trips_collaborators ON trips USING GIN (collaborators_json);
```

---

## AI Suggestions

```sql
CREATE TABLE ai_suggestions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    trip_id             UUID REFERENCES trips(id),
    suggestion_type     TEXT NOT NULL CHECK (suggestion_type IN (
                            'itinerary','activity','replan_weather',
                            'budget_optimization','packing_list',
                            'booking','local_briefing','query_response'
                        )),
    title               TEXT NOT NULL,
    body                TEXT NOT NULL,
    suggestion_data     JSONB,
    is_applied          BOOLEAN NOT NULL DEFAULT FALSE,
    is_dismissed        BOOLEAN NOT NULL DEFAULT FALSE,
    llm_model           TEXT,
    tokens_used         INTEGER,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ai_user ON ai_suggestions (user_id, created_at DESC);
CREATE INDEX idx_ai_trip ON ai_suggestions (trip_id)
    WHERE trip_id IS NOT NULL;
```

---

## Audit Log

```sql
CREATE TABLE audit_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID REFERENCES users(id),
    actor_type          TEXT NOT NULL CHECK (actor_type IN (
                            'user','system','ai','email_parser',
                            'booking_api'
                        )),
    action              TEXT NOT NULL,
    entity_type         TEXT NOT NULL,
    entity_id           UUID NOT NULL,
    changes_json        JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_user ON audit_log (user_id, created_at);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
```

---

## Example Queries

### Trip dashboard — single row read

```sql
SELECT title, trip_type, status, start_date, end_date,
       budget_cents, spent_cents, budget_currency,
       collaborators_json, destinations_json,
       itinerary_json, bookings_json,
       expenses_json, budget_summary_json, packing_json
FROM trips
WHERE id = 'trip-uuid' AND created_by = 'user-uuid';
```

### All bookings for a trip from JSONB

```sql
SELECT b->>'type' AS booking_type,
       b->>'title' AS title,
       b->>'confirmation_code' AS confirmation,
       (b->>'start_datetime')::TIMESTAMPTZ AS start_dt,
       (b->>'cost_cents')::BIGINT / 100.0 AS cost,
       b->>'cost_currency' AS currency,
       b->>'status' AS status
FROM trips t,
     jsonb_array_elements(t.bookings_json) AS b
WHERE t.id = 'trip-uuid'
ORDER BY (b->>'start_datetime')::TIMESTAMPTZ;
```

### Budget by category across all trips

```sql
SELECT t.title,
       (t.budget_summary_json->>'total_spent_home_cents')::BIGINT / 100.0 AS total_spent,
       t.budget_summary_json->'by_category' AS category_breakdown
FROM trips t
WHERE t.created_by = 'user-uuid'
  AND t.status = 'completed'
ORDER BY t.start_date DESC;
```

### Activities on a rainy day for replanning

```sql
SELECT d->>'date' AS day_date,
       a->>'name' AS activity,
       a->>'category' AS category,
       (d->'weather'->>'precip_pct')::INTEGER AS rain_pct
FROM trips t,
     jsonb_array_elements(t.itinerary_json) AS d,
     jsonb_array_elements(d->'activities') AS a
WHERE t.id = 'trip-uuid'
  AND (d->'weather'->>'precip_pct')::INTEGER > 50
ORDER BY d->>'date', (a->>'sort_order')::INTEGER;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Users | 1 | users (embeds preferences, connected accounts, settings, MCP) |
| Trips | 1 | trips (embeds collaborators, destinations, itinerary, bookings, expenses, budget, packing) |
| AI | 1 | ai_suggestions |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **4** | |

---

## Key Design Decisions

1. **`itinerary_json` with nested activities on trips** — a trip typically has 3-14 days with 3-8 activities each. Embedding the full day-by-day itinerary with activities, times, coordinates, and votes means the trip dashboard and map view are a single-row read.

2. **`bookings_json` with type-specific `details` on trips** — flights, hotels, activities, and restaurants are embedded as a JSONB array with a `type` discriminator. Type-specific fields (IATA codes, room type, OCTO ID) live in a nested `details` object.

3. **`expenses_json` with embedded `splits` on trips** — expenses with per-person splits and multi-currency conversion are embedded on the trip row. Pre-computed `budget_summary_json` with settlement amounts avoids real-time aggregation.

4. **`destinations_json` on trips** — multi-destination trips embed their destination list with arrival/departure dates and coordinates, keeping the route visualization within the trip row.

5. **`collaborators_json` on trips** — group trip members (typically 2-8 people) are embedded with their roles and invite status, enabling the collaboration UI as part of the trip dashboard.

6. **`packing_json` on trips** — AI-generated and manually added packing items are embedded per-user, keeping the packing checklist within the trip context.

7. **Top-level `budget_cents` and `spent_cents` on trips** — these are the most frequently queried budget fields (dashboard progress bar) and benefit from being indexed relational columns rather than computed from JSONB.

8. **`connected_accounts_json` on users** — OAuth tokens for email and calendar sync (typically 1-3 providers) are embedded on the user row, simplifying account management.

9. **`budget_summary_json` with settlement calculations** — pre-computed per-category totals, per-person averages, and settlement amounts (who owes whom) are stored to avoid real-time aggregation across expenses.

10. **4 tables** — travel planning has a strongly trip-centric data model; embedding all trip components (itinerary, bookings, expenses, packing, collaborators) into a single trip row minimises joins for the dominant dashboard view and enables offline-first sync by caching one row per trip.
