# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Travel Planning & Itinerary · Created: 2026-05-26

## Philosophy

Every travel planning action — adding a destination, scheduling an activity, parsing a booking confirmation, logging an expense, casting a vote on an activity, marking a packing item as packed — is captured as an immutable event in a single append-only event store. The current state of a trip's itinerary, booking timeline, budget, and packing checklist is derived by replaying or projecting events into purpose-built read models (CQRS pattern). The event store is the source of truth; read models are disposable and rebuildable.

Travel planning platforms benefit from event sourcing because collaboration and temporal reconstruction are central to the user experience: "who changed the itinerary and when?" drives collaborative editing, "what was the budget at the time we confirmed bookings?" drives spending analysis, and "what did the original AI-generated plan look like before modifications?" drives plan comparison. An event-sourced architecture makes these temporal queries natural — every state transition is preserved with its timestamp, actor, and context.

The trade-off is query complexity: the current trip dashboard can't be answered by a direct SELECT — it requires a materialised read model. But for a travel platform where collaborative editing with full change history, booking confirmation parsing from multiple sources, multi-currency expense reconciliation, AI-powered weather replanning with before/after comparison, and offline-first sync with conflict resolution are core requirements, event sourcing provides capabilities that relational snapshots cannot replicate.

**Best for:** Teams building a travel platform where collaborative editing history, booking lifecycle tracking, multi-currency expense reconciliation, AI replan comparison, and the ability to reconstruct any trip state at any point in time are priorities.

**Trade-offs:**
- Pro: Complete trip editing history — every change by every collaborator preserved
- Pro: Booking lifecycle fully auditable (parsed → confirmed → changed → cancelled)
- Pro: AI replan comparison: "what did the original plan look like vs. the weather-adapted version?"
- Pro: Offline conflict resolution via event merging rather than last-write-wins
- Pro: Expense reconciliation can replay the full spending timeline
- Con: Current trip state requires materialised read model
- Con: Event replay for complex multi-week trips can be slow without snapshots
- Con: Higher storage costs — events are never deleted
- Con: More complex application code

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Event envelope format (ce_source, ce_type, ce_specversion, ce_time) |
| ISO 3166 | Country codes in destination events |
| ISO 4217 | Currency codes in expense and booking events |
| ISO 8601 | All timestamps and durations |
| IATA NDC | Airline booking events carry NDC-compatible references |
| OCTO | Activity booking events follow OCTO schema |
| GeoJSON (RFC 7946) | Coordinates in activity events for map rendering |
| iCalendar (RFC 5545) | Calendar export from itinerary read model |
| OpenAPI 3.1 | REST API for commands and read model queries |
| JSON Schema 2020-12 | Event data validation |
| OAuth 2.0 / OIDC | User auth; Gmail sync; GDS API authorisation |
| WebSocket (RFC 6455) | Real-time collaborative editing broadcasts |
| GDPR | Crypto-shredding for user data erasure |
| OWASP Top 10 | Web application security baseline |
| MCP | AI assistant integration via event-derived read models |

---

## Event Store (Infrastructure)

```sql
CREATE TABLE event_store (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type         TEXT NOT NULL CHECK (stream_type IN (
                            'user','trip','itinerary','booking',
                            'expense','packing','collaboration',
                            'ai','config'
                        )),
    stream_id           UUID NOT NULL,
    sequence_num        BIGINT NOT NULL,
    event_type          TEXT NOT NULL,
    event_data          JSONB NOT NULL,
    metadata            JSONB NOT NULL DEFAULT '{}',
    ce_source           TEXT NOT NULL DEFAULT '/travel-planning-itinerary',
    ce_specversion      TEXT NOT NULL DEFAULT '1.0',
    ce_type             TEXT NOT NULL,
    ce_time             TIMESTAMPTZ NOT NULL DEFAULT now(),
    actor_id            UUID,
    actor_type          TEXT NOT NULL CHECK (actor_type IN (
                            'user','system','ai','email_parser',
                            'booking_api'
                        )),
    encryption_key_ref  TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, sequence_num)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store (stream_id, sequence_num);
CREATE INDEX idx_events_type ON event_store (event_type, created_at);
CREATE INDEX idx_events_actor ON event_store (actor_id, created_at);
CREATE INDEX idx_events_ce_type ON event_store (ce_type, ce_time);
```

---

## Stream Snapshots (Infrastructure)

```sql
CREATE TABLE stream_snapshots (
    stream_id           UUID NOT NULL,
    sequence_num        BIGINT NOT NULL,
    snapshot_data       JSONB NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, sequence_num)
);
```

---

## Projection Checkpoints (Infrastructure)

```sql
CREATE TABLE projection_checkpoints (
    projection_name     TEXT PRIMARY KEY,
    last_event_id       UUID NOT NULL,
    last_sequence_num   BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Types by Stream

### User Stream
- `user_registered` — profile, auth method, timezone, locale, home currency
- `user_profile_updated` — display name, avatar, preferences
- `travel_preferences_updated` — home airport, dietary, accessibility, interests
- `account_connected` — provider, tokens (Gmail, calendar, GDS)
- `account_disconnected` — provider
- `user_gdpr_erasure_requested`
- `user_deactivated`

### Trip Stream
- `trip_created` — title, type, dates, budget, visibility
- `trip_updated` — changed fields
- `trip_status_changed` — new status, reason
- `destination_added` — name, country_code, coordinates, dates
- `destination_reordered` — new sort order
- `destination_removed` — reason
- `trip_ai_generated` — prompt, generated itinerary, model, tokens
- `trip_archived`
- `trip_deleted`

### Itinerary Stream
- `day_created` — date, day_number, destination_id, title
- `activity_added` — name, category, time, coordinates, cost estimate
- `activity_updated` — changed fields
- `activity_reordered` — new sort order
- `activity_removed` — reason
- `activity_ai_suggested` — name, reasoning, alternatives
- `weather_updated` — date, forecast data from Open-Meteo
- `weather_replan_triggered` — rainy day detected, indoor alternatives suggested
- `weather_replan_accepted` — original activities replaced with alternatives
- `day_notes_updated` — notes text

### Booking Stream
- `booking_created` — type, provider, confirmation, dates, cost, details
- `booking_parsed_from_email` — raw_email_id, parsed fields, confidence
- `booking_confirmed` — confirmation code, updated details
- `booking_updated` — changed fields (time change, seat change, upgrade)
- `booking_cancelled` — reason, refund amount
- `booking_document_attached` — type (e_ticket, voucher, insurance), URL
- `flight_alert_received` — delay, gate change, cancellation
- `booking_completed` — check-out, return

### Expense Stream
- `expense_logged` — category, amount, currency, paid_by, paid_at
- `expense_receipt_uploaded` — receipt_url, parsed amount
- `expense_split_configured` — split_type, per-person shares
- `expense_settled` — from_user, to_user, amount
- `exchange_rate_applied` — currency pair, rate, home amount
- `budget_alert_triggered` — category over budget, total over budget

### Packing Stream
- `packing_list_generated` — AI-generated items from trip context
- `packing_item_added` — name, category, quantity, is_ai_suggested
- `packing_item_packed` — item_id
- `packing_item_unpacked` — item_id
- `packing_item_removed` — item_id

### Collaboration Stream
- `collaborator_invited` — email, role, invited_by
- `collaborator_joined` — user_id, role
- `collaborator_role_changed` — new role
- `collaborator_left` — reason
- `activity_vote_cast` — activity_id, user_id, vote (+1/-1)
- `activity_vote_changed` — activity_id, user_id, old_vote, new_vote

### AI Stream
- `itinerary_generation_requested` — prompt, constraints, preferences
- `itinerary_generation_completed` — generated plan, model, tokens
- `replan_requested` — reason (weather, cancellation, preference change)
- `replan_completed` — original vs. new plan diff
- `budget_optimization_suggested` — current spend, suggested swaps, savings
- `packing_list_suggested` — climate data, activity types, generated items
- `local_briefing_generated` — destination, cultural tips, etiquette, hours
- `query_response_generated` — question, answer, context

---

## Read Model: Trip Dashboard

```sql
CREATE TABLE rm_trip_dashboard (
    trip_id             UUID NOT NULL PRIMARY KEY,
    created_by          UUID NOT NULL,
    title               TEXT NOT NULL,
    trip_type           TEXT,
    status              TEXT NOT NULL,
    start_date          DATE NOT NULL,
    end_date            DATE NOT NULL,
    cover_photo_url     TEXT,
    budget_cents        BIGINT,
    budget_currency     TEXT NOT NULL DEFAULT 'USD',
    spent_cents         BIGINT NOT NULL DEFAULT 0,
    traveller_count     INTEGER NOT NULL DEFAULT 1,
    collaborators_json  JSONB NOT NULL DEFAULT '[]',
    destinations_json   JSONB NOT NULL DEFAULT '[]',
    itinerary_json      JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "date": "2026-07-01", "day_number": 1,
    --   "destination": "Paris", "title": "Arrival Day",
    --   "weather": {"high_c": 28, "condition": "sunny", "precip_pct": 5},
    --   "activities": [{
    --     "id": "uuid", "name": "Eiffel Tower", "category": "sightseeing",
    --     "start_time": "10:00", "end_time": "12:00",
    --     "latitude": 48.8584, "longitude": 2.2945,
    --     "is_booked": true, "vote_score": 3
    --   }]
    -- }]
    bookings_json       JSONB NOT NULL DEFAULT '[]',
    alerts_json         JSONB NOT NULL DEFAULT '[]',
    -- [{"type": "flight_delay", "booking_id": "uuid", "message": "AF83 delayed 45 min"}]
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_trip_creator ON rm_trip_dashboard (created_by);
CREATE INDEX idx_rm_trip_status ON rm_trip_dashboard (status)
    WHERE status IN ('planning','confirmed','in_progress');
```

---

## Read Model: Booking Timeline

```sql
CREATE TABLE rm_booking_timeline (
    trip_id             UUID NOT NULL,
    booking_id          UUID NOT NULL,
    booking_type        TEXT NOT NULL,
    status              TEXT NOT NULL,
    title               TEXT NOT NULL,
    provider            TEXT,
    confirmation_code   TEXT,
    start_datetime      TIMESTAMPTZ NOT NULL,
    end_datetime        TIMESTAMPTZ,
    cost_cents          BIGINT,
    cost_currency       TEXT,
    details_json        JSONB NOT NULL DEFAULT '{}',
    documents_json      JSONB NOT NULL DEFAULT '[]',
    alerts_json         JSONB NOT NULL DEFAULT '[]',
    source              TEXT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (trip_id, booking_id)
);
CREATE INDEX idx_rm_bookings_trip ON rm_booking_timeline (trip_id, start_datetime);
CREATE INDEX idx_rm_bookings_confirmation ON rm_booking_timeline (confirmation_code)
    WHERE confirmation_code IS NOT NULL;
```

---

## Read Model: Budget Tracker

```sql
CREATE TABLE rm_budget_tracker (
    trip_id             UUID NOT NULL PRIMARY KEY,
    budget_cents        BIGINT,
    budget_currency     TEXT NOT NULL DEFAULT 'USD',
    total_spent_cents   BIGINT NOT NULL DEFAULT 0,
    by_category_json    JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "accommodation": 45000, "transportation": 85000,
    --   "food": 12500, "activities": 8900, "shopping": 3200
    -- }
    by_person_json      JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "uuid-alice": {"paid": 82000, "owes": 71000, "balance": 11000},
    --   "uuid-bob": {"paid": 60000, "owes": 71000, "balance": -11000}
    -- }
    settlements_json    JSONB NOT NULL DEFAULT '[]',
    -- [{"from": "uuid-bob", "to": "uuid-alice", "amount_cents": 11000, "is_settled": false}]
    daily_spending_json JSONB NOT NULL DEFAULT '[]',
    -- [{"date": "2026-07-01", "amount_cents": 15200, "running_total_cents": 15200}]
    budget_alerts_json  JSONB NOT NULL DEFAULT '[]',
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Read Model: Travel Stats

```sql
CREATE TABLE rm_travel_stats (
    user_id             UUID NOT NULL PRIMARY KEY,
    trips_completed     INTEGER NOT NULL DEFAULT 0,
    countries_visited   TEXT[] NOT NULL DEFAULT '{}',
    cities_visited      TEXT[] NOT NULL DEFAULT '{}',
    total_trip_days     INTEGER NOT NULL DEFAULT 0,
    total_spent_cents   BIGINT NOT NULL DEFAULT 0,
    spending_by_year_json JSONB NOT NULL DEFAULT '{}',
    -- {"2025": 250000, "2026": 180000}
    favorite_destinations_json JSONB NOT NULL DEFAULT '[]',
    -- [{"city": "Paris", "country_code": "FR", "visits": 3}]
    trip_type_counts_json JSONB NOT NULL DEFAULT '{}',
    -- {"leisure": 5, "business": 2, "road_trip": 1}
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Read Model: Packing Status

```sql
CREATE TABLE rm_packing_status (
    trip_id             UUID NOT NULL,
    user_id             UUID NOT NULL,
    items_json          JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "category": "clothing", "name": "Rain jacket",
    --   "quantity": 1, "is_packed": true, "is_ai_suggested": true
    -- }]
    total_items         INTEGER NOT NULL DEFAULT 0,
    packed_items        INTEGER NOT NULL DEFAULT 0,
    packing_pct         NUMERIC(5,1) NOT NULL DEFAULT 0,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (trip_id, user_id)
);
```

---

## Example Event Sequences

### AI generates a trip and user modifies it

```
1. itinerary_generation_requested {stream: ai, actor: user}
   → "7 days in Paris and Barcelona, cultural focus, $3000 budget"

2. trip_ai_generated {stream: trip, actor: ai}
   → full itinerary with 2 destinations, 7 days, activities
   → rm_trip_dashboard created

3. activity_removed {stream: itinerary, actor: user}
   → "Skip Sagrada Familia on day 5, too crowded"
   → rm_trip_dashboard.itinerary_json updated

4. activity_ai_suggested {stream: itinerary, actor: ai}
   → alternative: "Palau de la Música Catalana — less crowded, UNESCO site"
   → user can compare original vs. suggestion
```

### Booking confirmation parsed from email

```
1. booking_parsed_from_email {stream: booking, actor: email_parser}
   → raw_email_id: "gmail-abc123"
   → parsed: {type: "flight", airline: "AF", flight: "AF83",
   →          departure: "SFO", arrival: "CDG", date: "2026-07-01"}
   → confidence: 0.95
   → rm_booking_timeline row created

2. booking_confirmed {stream: booking, actor: user}
   → user verifies parsed data
   → rm_trip_dashboard.bookings_json updated

3. booking_document_attached {stream: booking, actor: user}
   → e_ticket PDF uploaded
   → rm_booking_timeline.documents_json updated
```

### Weather-adaptive replanning

```
1. weather_updated {stream: itinerary, actor: system}
   → day 3 (2026-07-03): precip_pct: 85, condition: heavy_rain
   → rm_trip_dashboard weather updated

2. weather_replan_triggered {stream: ai, actor: system}
   → "Day 3 has 85% rain. Suggesting indoor alternatives."

3. replan_completed {stream: ai, actor: ai}
   → original: [Montmartre walk, Luxembourg Gardens, Seine cruise]
   → suggested: [Louvre Museum, Musée d'Orsay, covered passage walking tour]
   → user can compare side-by-side

4. weather_replan_accepted {stream: itinerary, actor: user}
   → activities swapped
   → rm_trip_dashboard.itinerary_json updated
```

### Group expense splitting

```
1. expense_logged {stream: expense, actor: user}
   → "Dinner at Le Comptoir", €85, paid_by: Alice

2. expense_split_configured {stream: expense, actor: user}
   → equal split: Alice €42.50, Bob €42.50

3. exchange_rate_applied {stream: expense, actor: system}
   → EUR/USD 1.0824 → home amount: $92.00
   → rm_budget_tracker updated

4. budget_alert_triggered {stream: expense, actor: system}
   → "Food category is at 80% of budget"
```

### GDPR erasure via crypto-shredding

```
1. user_gdpr_erasure_requested {stream: user, user: U1}
   → encryption_key_ref destroyed
   → all U1's events undecryptable
   → read models for U1 deleted
   → collaborative trip events preserved anonymously
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_trip_dashboard, rm_booking_timeline, rm_budget_tracker, rm_travel_stats, rm_packing_status |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Itinerary stream as a separate aggregate from trip** — itinerary edits (add/remove/reorder activities, weather updates, replanning) are high-frequency events that benefit from their own stream. The trip stream handles metadata (title, dates, status, destinations), while the itinerary stream handles the day-by-day plan content.

2. **`booking_parsed_from_email` as a distinct event** — email-parsed bookings carry a confidence score and raw email reference, enabling users to verify parsed data before confirmation. The full parsing-to-confirmation lifecycle is preserved in the event stream.

3. **`weather_replan_triggered` / `weather_replan_accepted` events** — weather-adaptive replanning preserves the original plan alongside the AI-suggested alternative. Users can compare before and after, and the event stream records whether the replan was accepted, rejected, or partially applied.

4. **`rm_booking_timeline` as a separate read model** — bookings are the most frequently accessed trip data during travel (confirmation codes, check-in times, gate changes). A dedicated read model per booking enables efficient lookup by confirmation code and chronological display without processing the full trip event stream.

5. **`rm_budget_tracker` with per-person balances** — expense tracking with multi-currency conversion and per-person settlement calculations is pre-computed from expense events. The `daily_spending_json` enables budget burn-down charts.

6. **`rm_travel_stats` as a lifetime aggregate** — countries visited, total trip days, spending by year, and favourite destinations are computed from completed trip events, enabling the Atlas-style world map and travel statistics dashboard.

7. **Collaboration stream for voting and access control** — activity votes, collaborator invites, and role changes are events on a dedicated collaboration stream. This enables per-activity vote tallying and fine-grained access audit trails for shared trips.

8. **`flight_alert_received` events** — flight delays, gate changes, and cancellations from airline status APIs are captured as events, enabling real-time notification and historical analysis of disruption patterns.

9. **CloudEvents envelope** — every event carries standard CloudEvents fields, enabling integration with external event processing systems and real-time collaborative editing via WebSocket broadcasts.

10. **8 tables (3 infrastructure + 5 read models)** — the event-sourced architecture separates the write path (event store) from the read path (materialised views), with read models tailored to each view: trip dashboard, booking timeline, budget tracker, travel stats, and packing status.
