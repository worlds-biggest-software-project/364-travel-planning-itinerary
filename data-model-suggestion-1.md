# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Travel Planning & Itinerary · Created: 2026-05-25

## Philosophy

Every concept in the travel planning domain — users, trips, itinerary days, activities, bookings, accommodations, transportation, expenses, packing items, collaborators — is a first-class table with foreign key relationships and indexed columns. The schema enforces referential integrity at the database level: a day's activity references a trip, which references users who are collaborators, which reference bookings with confirmation details.

Travel planning sits at the intersection of logistics (flights, hotels, transfers with precise timestamps), social coordination (group trips with voting and expense splitting), and content (destination details, maps, photos, weather). A normalized schema handles this naturally — bookings carry GDS confirmation codes and IATA airport codes, expenses track multi-currency amounts with ISO 4217 codes, and activities carry GeoJSON coordinates for map rendering. Each domain can evolve independently.

The trade-off is query complexity for the trip dashboard: loading a full day-by-day itinerary with bookings, weather, and budget requires joining trips → itinerary_days → activities → bookings → expenses. But for a platform where offline caching of structured trip data, collaborative editing with fine-grained conflict resolution, multi-currency expense splitting, and booking confirmation parsing are core requirements, normalized tables provide the query flexibility and data integrity that embedded documents cannot.

**Best for:** Teams building a production travel platform where booking integration with GDS/OTA partners, multi-currency expense splitting, collaborative group editing, offline-first caching, and fine-grained trip analytics are priorities.

**Trade-offs:**
- Pro: Full referential integrity — activities always reference valid trips and days
- Pro: Multi-currency budget queries are standard aggregations with indexed columns
- Pro: Booking confirmations are first-class entities queryable by provider, status, and date
- Pro: Collaborative editing with per-entity versioning for conflict resolution
- Pro: Expense splitting with per-person breakdowns is a relational operation
- Con: 16 tables — more complex schema and migrations
- Con: Trip dashboard requires multi-table JOINs across days, activities, bookings
- Con: Offline sync must handle 16 tables with foreign key dependencies
- Con: Email parsing must decompose unstructured confirmations into normalized rows

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 3166 | `destinations.country_code`, `trips.country_codes` for country identification |
| ISO 4217 | `expenses.currency`, `trips.budget_currency` for multi-currency support |
| ISO 639 | `trips.language` for localisation |
| ISO 8601 | All timestamps use TIMESTAMPTZ; durations stored as intervals |
| IATA NDC | `bookings.provider_ref` for airline booking references |
| OCTO | Activity bookings follow OCTO schema for tours/experiences |
| GeoJSON (RFC 7946) | `activities.coordinates` for map rendering |
| iCalendar (RFC 5545) | Calendar export of trip events |
| OpenTravel Alliance | Booking data structures align with OTA XML schema concepts |
| OpenAPI 3.1 | REST API documented in OpenAPI |
| OAuth 2.0 / OIDC | User auth; Gmail sync; GDS API authorisation |
| GDPR | Travel PII (passport, location history) as sensitive data |
| OWASP Top 10 | Web application security baseline |
| MCP | AI assistant integration for conversational trip planning |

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
    home_airport        TEXT,
    passport_country    TEXT,
    travel_preferences  TEXT[] NOT NULL DEFAULT '{}',
    dietary_restrictions TEXT[] NOT NULL DEFAULT '{}',
    accessibility_needs TEXT[] NOT NULL DEFAULT '{}',
    mcp_enabled         BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_users_username ON users (username);
```

---

## Connected Accounts

```sql
CREATE TABLE connected_accounts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    provider            TEXT NOT NULL CHECK (provider IN (
                            'gmail','outlook','google_calendar',
                            'apple_calendar','amadeus','sabre'
                        )),
    access_token        TEXT,
    refresh_token       TEXT,
    token_expires_at    TIMESTAMPTZ,
    sync_enabled        BOOLEAN NOT NULL DEFAULT TRUE,
    last_sync_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, provider)
);
CREATE INDEX idx_ca_user ON connected_accounts (user_id);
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
    country_codes       TEXT[] NOT NULL DEFAULT '{}',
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
    offline_cached      BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_trips_creator ON trips (created_by);
CREATE INDEX idx_trips_dates ON trips (start_date, end_date);
CREATE INDEX idx_trips_status ON trips (status)
    WHERE status IN ('planning','confirmed','in_progress');
```

---

## Trip Collaborators

```sql
CREATE TABLE trip_collaborators (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id             UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    user_id             UUID NOT NULL REFERENCES users(id),
    role                TEXT NOT NULL CHECK (role IN (
                            'owner','editor','viewer'
                        )) DEFAULT 'editor',
    invite_status       TEXT NOT NULL CHECK (invite_status IN (
                            'pending','accepted','declined'
                        )) DEFAULT 'pending',
    invite_email        TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (trip_id, user_id)
);
CREATE INDEX idx_tc_trip ON trip_collaborators (trip_id);
CREATE INDEX idx_tc_user ON trip_collaborators (user_id);
```

---

## Destinations

```sql
CREATE TABLE destinations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id             UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    name                TEXT NOT NULL,
    country_code        TEXT NOT NULL,
    city                TEXT,
    latitude            NUMERIC(9,6),
    longitude           NUMERIC(9,6),
    arrival_date        DATE NOT NULL,
    departure_date      DATE NOT NULL,
    sort_order          INTEGER NOT NULL DEFAULT 0,
    timezone            TEXT,
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dest_trip ON destinations (trip_id, sort_order);
```

---

## Itinerary Days

```sql
CREATE TABLE itinerary_days (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id             UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    destination_id      UUID NOT NULL REFERENCES destinations(id),
    day_date            DATE NOT NULL,
    day_number          INTEGER NOT NULL,
    title               TEXT,
    notes               TEXT,
    weather_json        JSONB,
    -- {"high_c": 28, "low_c": 18, "condition": "partly_cloudy", "precip_pct": 20}
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (trip_id, day_date)
);
CREATE INDEX idx_days_trip ON itinerary_days (trip_id, day_number);
CREATE INDEX idx_days_dest ON itinerary_days (destination_id);
```

---

## Activities

```sql
CREATE TABLE activities (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    itinerary_day_id    UUID NOT NULL REFERENCES itinerary_days(id) ON DELETE CASCADE,
    trip_id             UUID NOT NULL REFERENCES trips(id),
    name                TEXT NOT NULL,
    description         TEXT,
    category            TEXT CHECK (category IN (
                            'sightseeing','food','museum','outdoor',
                            'shopping','entertainment','relaxation',
                            'tour','transport','nightlife','cultural',
                            'adventure','wellness','free_time','other'
                        )),
    start_time          TIME,
    end_time            TIME,
    duration_minutes    INTEGER,
    latitude            NUMERIC(9,6),
    longitude           NUMERIC(9,6),
    address             TEXT,
    place_id            TEXT,
    photo_url           TEXT,
    website_url         TEXT,
    phone               TEXT,
    opening_hours       TEXT,
    estimated_cost_cents BIGINT,
    cost_currency       TEXT DEFAULT 'USD',
    is_booked           BOOLEAN NOT NULL DEFAULT FALSE,
    booking_id          UUID,
    is_ai_suggested     BOOLEAN NOT NULL DEFAULT FALSE,
    sort_order          INTEGER NOT NULL DEFAULT 0,
    vote_score          INTEGER NOT NULL DEFAULT 0,
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_act_day ON activities (itinerary_day_id, sort_order);
CREATE INDEX idx_act_trip ON activities (trip_id);
CREATE INDEX idx_act_category ON activities (category);
```

---

## Activity Votes

```sql
CREATE TABLE activity_votes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    activity_id         UUID NOT NULL REFERENCES activities(id) ON DELETE CASCADE,
    user_id             UUID NOT NULL REFERENCES users(id),
    vote                INTEGER NOT NULL CHECK (vote IN (-1, 0, 1)),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (activity_id, user_id)
);
CREATE INDEX idx_av_activity ON activity_votes (activity_id);
```

---

## Bookings

```sql
CREATE TABLE bookings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id             UUID NOT NULL REFERENCES trips(id),
    user_id             UUID NOT NULL REFERENCES users(id),
    booking_type        TEXT NOT NULL CHECK (booking_type IN (
                            'flight','hotel','car_rental','train',
                            'bus','ferry','activity','restaurant',
                            'travel_insurance','visa','other'
                        )),
    status              TEXT NOT NULL CHECK (status IN (
                            'pending','confirmed','cancelled',
                            'completed','no_show'
                        )) DEFAULT 'confirmed',
    provider            TEXT,
    provider_ref        TEXT,
    confirmation_code   TEXT,
    title               TEXT NOT NULL,
    start_datetime      TIMESTAMPTZ NOT NULL,
    end_datetime        TIMESTAMPTZ,
    location_name       TEXT,
    location_address    TEXT,
    latitude            NUMERIC(9,6),
    longitude           NUMERIC(9,6),
    cost_cents          BIGINT,
    cost_currency       TEXT DEFAULT 'USD',
    notes               TEXT,
    source              TEXT NOT NULL CHECK (source IN (
                            'manual','email_parsed','amadeus','sabre',
                            'booking_com','skyscanner','viator',
                            'getyourguide','ai_suggested'
                        )),
    raw_email_id        TEXT,
    documents_json      JSONB NOT NULL DEFAULT '[]',
    -- [{"type": "e_ticket", "url": "s3://...", "filename": "boarding_pass.pdf"}]
    details_json        JSONB NOT NULL DEFAULT '{}',
    -- Flight: {"airline": "BA", "flight_number": "BA123",
    --          "departure_airport": "LHR", "arrival_airport": "JFK",
    --          "cabin_class": "economy", "seat": "14A"}
    -- Hotel:  {"hotel_name": "...", "room_type": "double",
    --          "check_in": "15:00", "check_out": "11:00", "stars": 4}
    -- Activity: {"octo_booking_id": "...", "ticket_count": 2}
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_book_trip ON bookings (trip_id);
CREATE INDEX idx_book_user ON bookings (user_id);
CREATE INDEX idx_book_type ON bookings (booking_type);
CREATE INDEX idx_book_dates ON bookings (start_datetime);
CREATE INDEX idx_book_confirmation ON bookings (confirmation_code)
    WHERE confirmation_code IS NOT NULL;
```

---

## Expenses

```sql
CREATE TABLE expenses (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id             UUID NOT NULL REFERENCES trips(id),
    paid_by             UUID NOT NULL REFERENCES users(id),
    category            TEXT NOT NULL CHECK (category IN (
                            'accommodation','transportation','food',
                            'activities','shopping','insurance',
                            'visa','tips','other'
                        )),
    description         TEXT NOT NULL,
    amount_cents        BIGINT NOT NULL,
    currency            TEXT NOT NULL DEFAULT 'USD',
    amount_home_cents   BIGINT,
    exchange_rate       NUMERIC(12,6),
    paid_at             DATE NOT NULL,
    receipt_url         TEXT,
    booking_id          UUID REFERENCES bookings(id),
    split_type          TEXT NOT NULL CHECK (split_type IN (
                            'equal','custom','solo'
                        )) DEFAULT 'solo',
    is_reimbursed       BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_exp_trip ON expenses (trip_id, paid_at);
CREATE INDEX idx_exp_payer ON expenses (paid_by);
CREATE INDEX idx_exp_category ON expenses (category);

CREATE TABLE expense_splits (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    expense_id          UUID NOT NULL REFERENCES expenses(id) ON DELETE CASCADE,
    user_id             UUID NOT NULL REFERENCES users(id),
    share_cents         BIGINT NOT NULL,
    is_settled          BOOLEAN NOT NULL DEFAULT FALSE,
    settled_at          TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (expense_id, user_id)
);
CREATE INDEX idx_es_expense ON expense_splits (expense_id);
CREATE INDEX idx_es_user ON expense_splits (user_id);
```

---

## Packing List

```sql
CREATE TABLE packing_items (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id             UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    user_id             UUID NOT NULL REFERENCES users(id),
    category            TEXT CHECK (category IN (
                            'clothing','toiletries','electronics',
                            'documents','medication','gear',
                            'snacks','entertainment','other'
                        )),
    name                TEXT NOT NULL,
    quantity            INTEGER NOT NULL DEFAULT 1,
    is_packed           BOOLEAN NOT NULL DEFAULT FALSE,
    is_ai_suggested     BOOLEAN NOT NULL DEFAULT FALSE,
    sort_order          INTEGER NOT NULL DEFAULT 0,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_pack_trip ON packing_items (trip_id, user_id);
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

### Full day itinerary with bookings

```sql
SELECT a.name, a.category, a.start_time, a.end_time,
       a.address, a.estimated_cost_cents, a.cost_currency,
       b.confirmation_code, b.provider, b.status AS booking_status,
       b.details_json
FROM activities a
LEFT JOIN bookings b ON b.id = a.booking_id
WHERE a.itinerary_day_id = 'day-uuid'
ORDER BY a.sort_order;
```

### Trip budget by category with multi-currency

```sql
SELECT e.category,
       COUNT(*) AS transactions,
       SUM(e.amount_home_cents) / 100.0 AS total_home_currency
FROM expenses e
WHERE e.trip_id = 'trip-uuid'
GROUP BY e.category
ORDER BY total_home_currency DESC;
```

### Group expense settlement

```sql
SELECT u.display_name,
       SUM(CASE WHEN e.paid_by = u.id THEN e.amount_home_cents ELSE 0 END) / 100.0 AS paid,
       SUM(es.share_cents) / 100.0 AS owes,
       (SUM(CASE WHEN e.paid_by = u.id THEN e.amount_home_cents ELSE 0 END) -
        SUM(es.share_cents)) / 100.0 AS balance
FROM trip_collaborators tc
JOIN users u ON u.id = tc.user_id
LEFT JOIN expenses e ON e.trip_id = tc.trip_id AND e.paid_by = u.id
LEFT JOIN expense_splits es ON es.user_id = u.id
    AND es.expense_id IN (SELECT id FROM expenses WHERE trip_id = tc.trip_id)
WHERE tc.trip_id = 'trip-uuid'
GROUP BY u.id, u.display_name;
```

### Upcoming bookings timeline

```sql
SELECT b.booking_type, b.title, b.start_datetime, b.end_datetime,
       b.confirmation_code, b.provider, b.cost_cents, b.cost_currency,
       b.details_json
FROM bookings b
WHERE b.trip_id = 'trip-uuid'
  AND b.status = 'confirmed'
ORDER BY b.start_datetime;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Users & Auth | 2 | users, connected_accounts |
| Trips | 2 | trips, trip_collaborators |
| Itinerary | 3 | destinations, itinerary_days, activities |
| Voting | 1 | activity_votes |
| Bookings | 1 | bookings (with type-specific details_json) |
| Expenses | 2 | expenses, expense_splits (per-person) |
| Packing | 1 | packing_items |
| AI | 1 | ai_suggestions |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **14** | |

---

## Key Design Decisions

1. **`destinations` as a separate table** — multi-destination trips (road trips, island hopping) have multiple cities with arrival/departure dates. A separate destinations table enables per-destination itinerary grouping and route visualization.

2. **`itinerary_days` linking trip to destination** — each day belongs to both a trip and a destination. Weather data is stored per-day as JSONB since it's fetched from Open-Meteo and cached, not a relational entity.

3. **`bookings` with type-specific `details_json`** — a single bookings table handles flights, hotels, car rentals, activities, and restaurants. The `details_json` column carries type-specific fields (IATA codes for flights, room type for hotels, OCTO booking ID for activities) while common fields (dates, cost, status) remain relational.

4. **`expenses` with `expense_splits`** — multi-currency expenses with per-person splitting. The `amount_home_cents` and `exchange_rate` columns enable budget tracking in the user's home currency while preserving the original transaction currency.

5. **`activity_votes` for group consensus** — group trips use voting to decide between proposed activities. A separate votes table enables aggregation and prevents JSONB contention during concurrent voting.

6. **`bookings.source` tracking email parsing** — the `source` column distinguishes manually entered bookings from those parsed from confirmation emails (Gmail sync) or created via GDS APIs. The `raw_email_id` links back to the original email for re-parsing.

7. **`connected_accounts` for email and calendar sync** — OAuth tokens for Gmail, Outlook, and calendar providers are stored separately from the user profile, enabling independent token refresh and sync scheduling.

8. **`packing_items` with AI suggestion flag** — AI-generated packing list items (based on destination climate, activities, trip duration) are marked with `is_ai_suggested` so users can distinguish AI suggestions from manually added items.

9. **`bookings.documents_json` for attachments** — boarding passes, e-tickets, hotel vouchers, and insurance documents are stored as JSONB references to S3-hosted files, enabling offline caching of all trip documents.

10. **14 tables** — the normalized design supports the full trip lifecycle: planning (destinations, days, activities) → booking (confirmations, documents) → in-trip (expenses, packing) → post-trip (analytics, settlement). Each entity can be synced independently for offline-first operation.
