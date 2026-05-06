# Travel Planning & Itinerary — Feature & Functionality Survey

> Candidate #364 · Researched: 2026-05-04

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Layla.ai | Commercial SaaS | Freemium; $49/year premium | https://layla.ai |
| Mindtrip | Commercial SaaS | Free (agentic booking tier pending) | https://mindtrip.ai |
| Wanderlog | Commercial SaaS | Freemium; Premium subscription | https://wanderlog.com |
| TripIt | Commercial SaaS | Free + Pro at $49/year | https://www.tripit.com |
| iplan.ai | Commercial SaaS | Freemium; $3.99–$9.99/month or one-time $3.99 | https://iplan.ai |
| Wonderplan | Commercial SaaS | Free | https://wonderplan.ai |
| MonkeyTravel | Commercial SaaS | Free | https://monkeytravel.app |
| TripStone | Commercial SaaS | Free | https://tripstone.app |
| Roadtrippers | Commercial SaaS | $35.99–$59.99/year tiered | https://roadtrippers.com |
| Google Travel (Canvas) | Commercial | Free (Google account) | https://travel.google.com |
| TREK | Open Source | AGPL-3.0 (self-hosted) | https://github.com/mauriceboe/TREK |

---

## Feature Analysis by Solution

### Layla.ai

**Core features**
- AI-generated day-by-day personalised itineraries from a single natural-language prompt
- Live flight, hotel, car rental, and activity search via Booking.com, Skyscanner, and GetYourGuide partnerships
- Multi-destination route planner for rail trips, road trips, and island hopping
- Interactive video map overlaying creators' travel videos onto destinations
- Currency conversion, visa requirements, and public holiday alerts embedded in itinerary
- Downloadable PDF itineraries for offline sharing
- Real-time price comparison across providers

**Differentiating features**
- Video-map layer sourced from travel content creators
- AI-native from inception; not a retrofit of a legacy booking engine
- Over 1.1 million trips planned with a 4.9-star average rating

**UX patterns**
- Chat-first: users describe preferences conversationally; itinerary renders incrementally
- One-click booking redirection to partner OTAs without leaving the app
- Itinerary customisable in real time (swap hotels, adjust dates inline)

**Integration points**
- Booking.com, Skyscanner, GetYourGuide partnership APIs for live pricing
- PDF export (no calendar or email sync documented publicly)

**Known gaps**
- PDF-only offline access; no native cached offline app experience
- Premium features gated behind $49/year subscription
- No collaborative multi-user itinerary editing

**Licence / IP notes**
- Proprietary SaaS; no open-source components disclosed

---

### Mindtrip

**Core features**
- Conversational AI itinerary building with photos, maps, and reviews rendered alongside each stop
- "Start Anywhere" feature: converts social media posts, links, or inspiration images into trip plans
- Magic Camera: real-time AR to identify landmarks and translate signs
- Events discovery for concerts and local happenings
- Booking integration with Priceline and Viator; agentic booking via Sabre and PayPal partnership (Q2 2026)
- Receipt and confirmation upload for consolidated travel wallet
- Group collaboration: invite friends into shared trip with group chat

**Differentiating features**
- Deepest booking integration among AI planners as of 2026
- Agentic booking platform (Sabre + PayPal) enabling end-to-end autonomous trip purchasing
- Magic Camera AR feature unique in category
- Destinations product line for DMO (destination marketing organisations) B2B

**UX patterns**
- Visual-first: every itinerary stop shown on a live interactive map
- AI assistant dialogue alongside map (split-pane UX)
- Mobile-first; iOS and Android native apps

**Integration points**
- Priceline (hotels/flights), Viator (activities), Sabre GDS, PayPal payments
- MCP-ready architecture implied by agentic platform direction

**Known gaps**
- Offline capability not highlighted; no offline mode documentation found
- Agentic booking platform not yet live at time of research (expected Q2 2026)
- Trip duration constraints not documented

**Licence / IP notes**
- Proprietary SaaS; Sabre and PayPal partnership agreements govern booking flows

---

### Wanderlog

**Core features**
- Real-time collaborative itinerary editing (Google Docs-style multi-user)
- Route optimisation algorithm to reorder stops by walking/driving distance
- Travel time and distance calculations between stops
- Forward booking confirmation emails or connect Gmail for auto-import
- Offline access to full plans (Premium subscription required for full offline)
- Flight delay and gate change alerts (experimental feature in 2026)
- Interactive map with all stops and notes

**Differentiating features**
- Best-in-class real-time collaboration (closest to Google Docs UX in the category)
- Route optimisation built into the core planner
- Gmail integration for auto-populating bookings

**UX patterns**
- Split-view: list of stops alongside interactive map
- Drag-and-drop day organisation
- Inline time estimates between stops

**Integration points**
- Gmail OAuth for confirmation email parsing
- Booking confirmation email forwarding
- Experimental flight status API

**Known gaps**
- Offline access paywalled (free users cannot rely on it while travelling)
- No AI itinerary generation (user builds itinerary manually; AI planning not a core feature)
- No budget tracking or expense management

**Licence / IP notes**
- Proprietary SaaS; no open-source components disclosed

---

### TripIt

**Core features**
- Automatic itinerary creation by forwarding confirmation emails to plans@tripit.com
- Inbox Sync: scans Gmail/Outlook multiple times daily for travel confirmations
- Linear day-by-day chronological itinerary view
- Document storage: passport copies, e-tickets, rental agreements accessible offline
- Flight status alerts, fare drop notifications, reward point tracking (Pro)
- Check-in reminders and eligible refund alerts (Pro)
- Optional trip sharing with configurable access control

**Differentiating features**
- 20 years of product iteration; 22 million users; 214 million itineraries
- Most reliable confirmation email parser in category
- Reward programme tracker for frequent flyers

**UX patterns**
- Passive aggregation: user books anywhere and forwards emails; zero planning UX
- Chronological timeline as primary view
- No map or visual itinerary layer

**Integration points**
- Email parsing (Gmail, Outlook inbox sync)
- Flight status data feeds (airline APIs)
- TripIt for Teams API for corporate travel management

**Known gaps**
- No AI itinerary planning; purely passive aggregator
- No expense tracking or budget management
- No activity or restaurant recommendations
- UX dated; product feels like 2010s design

**Licence / IP notes**
- Proprietary SaaS (owned by Concur/SAP); no open-source components

---

### iplan.ai

**Core features**
- Minute-by-minute personalised day planning (granular time-slot scheduling)
- Real-time itinerary modification based on traffic, weather, and live events
- Budget planning with cost estimates per accommodation, transport, and activity
- Offline access to generated itineraries (no live data offline)
- Collaborative multi-user itinerary editing
- Dietary restriction and special interest profiling (pace, cultural, outdoor)
- Mobile-optimised native apps for iOS and Android

**Differentiating features**
- Minute-by-minute granularity (unique among planners)
- Real-time adaptive re-routing based on live conditions
- Detailed user preference profiling at onboarding

**UX patterns**
- Preference questionnaire at start; AI generates full plan from profile
- Mobile-first; UI optimised for on-trip use
- Cost estimate overlaid on each segment

**Integration points**
- Live traffic and weather APIs for real-time adaptation
- No documented GDS or OTA booking integration (links to third-party sites)

**Known gaps**
- Maximum trip duration approximately 10 days (hard limit)
- No live pricing from booking partners
- No confirmation email import

**Licence / IP notes**
- Proprietary SaaS; freemium with one-time purchase option (unusual model)

---

### Wonderplan

**Core features**
- AI itinerary generation from destination, travel dates, interests, and budget inputs
- Itinerary editing: reorder, add, or remove destinations and activities
- Accommodation recommendations aligned to travel style
- PDF download for offline access
- Interactive map with all activities pinned
- Real-time collaboration among travel partners

**Differentiating features**
- Entirely free at launch with no paywall
- Simple, accessible UX optimised for first-time AI planner users

**UX patterns**
- Short input form (destination, dates, budget, interests) → single-page itinerary
- Map and list side-by-side
- One-click PDF export

**Integration points**
- No documented live booking API integration
- PDF export only; no calendar or email sync

**Known gaps**
- No live flight or hotel pricing
- No offline native app; PDF is the only offline mechanism
- Limited booking integration

**Licence / IP notes**
- Proprietary SaaS; free product with no disclosed monetisation model as of 2026

---

### MonkeyTravel

**Core features**
- Day-by-day AI itinerary generation in under 30 seconds
- Group trip planning with invite links and voting on activities
- Solo travel specialisation: safety tips, solo-friendly spots, social venues
- Weather-smart routing (routes trips to dry regions based on seasonal patterns)
- Multilingual support (Spanish, Italian, and others)

**Differentiating features**
- Group voting feature: collaborators vote on proposed activities before finalising
- Weather-intelligent itinerary building
- Strong solo-travel feature set with safety-focused recommendations

**UX patterns**
- Fast generation as a core UX promise (30-second itinerary)
- Group invite flow with voting interface
- Multilingual interface

**Integration points**
- Weather data APIs for climate-aware routing
- No documented live booking integration

**Known gaps**
- No booking integration; users must book separately
- No offline access
- No budget tracker or expense management

**Licence / IP notes**
- Proprietary SaaS; free product

---

### TripStone

**Core features**
- AI-generated full itinerary with actual prices for restaurants, museums, and activities
- Walking routes and time-slot planning baked into generated plan
- Budget tracking with real cost data
- Weather forecast integration
- Offline PDF export
- No account or payment required

**Differentiating features**
- Real pricing data for activities and dining included in itinerary (not estimates)
- Fully free with no Pro paywall

**UX patterns**
- Zero-friction: no signup required; answer a few questions and receive itinerary
- Single-city focus; not a multi-destination tool

**Integration points**
- Activity and restaurant pricing APIs (source not disclosed)
- PDF export

**Known gaps**
- Single-city trips only; no multi-city or road trip support
- No collaborative features
- No booking integration

**Licence / IP notes**
- Proprietary SaaS; free product

---

### Roadtrippers

**Core features**
- Road trip planner with up to 150 stops (Premium tier)
- Patent-pending AI Autopilot™ trained on 38 million trips for route suggestions
- Fuel cost, mileage, and drive time estimation
- 150,000+ campground and RV park reviews (via Campendium integration)
- Offline maps (Premium)
- Dining and hotel discounts
- Traffic conditions and safety alerts
- Collaborative trip sharing and editing

**Differentiating features**
- Dominant road trip and RV/camping niche positioning
- AI trained on historical trip data for route optimisation
- Campendium integration for the camping/RV audience

**UX patterns**
- Route map as primary UX; stops added along a linear route
- Tiered plan limits: 3/5/unlimited trips by subscription tier

**Integration points**
- Campendium campground database
- Gas price and fuel efficiency APIs
- Traffic data feeds

**Known gaps**
- Day 1 changes reportedly require web login (not accessible in app)
- App stability complaints: crashes and image loading failures
- No AI itinerary generation beyond route optimisation
- No activity booking integration

**Licence / IP notes**
- Proprietary SaaS; tiered subscription

---

### Google Travel (Canvas / AI Mode)

**Core features**
- Canvas: builds complete itinerary from single prompt using real-time flights, lodging, reviews, photos, and activities
- Interactive, editable plan with inline AI re-prompting (e.g. swap venue, adjust dates)
- Flight Deals: AI-powered flexible-date bargain-finder across 200+ countries and 60+ languages
- Individual hotel price tracking with email alerts on rate changes
- Booking integration with Booking.com, Expedia, Marriott, IHG, Wyndham, Choice Hotels
- Payment handled entirely by partner OTAs; Google does not process payments

**Differentiating features**
- Largest travel dataset and search intent signals on the web
- Global reach (200+ countries, 60+ languages for Flight Deals)
- No-payment-processing model: Google acts as discovery layer, OTAs close the sale
- Hotel price tracking alert system unique in scale

**UX patterns**
- AI Mode Canvas: visual, editable trip board alongside conversational AI
- Embedded in Google Search (zero-install friction for users)
- Familiarity advantage: users already in Google ecosystem

**Integration points**
- Direct partnerships with major hotel chains and OTAs
- Google Maps, Google Flights, Google Hotels data layers
- Gmail deep-link for confirmation imports (Google ecosystem)

**Known gaps**
- No offline access
- No collaborative editing
- No budget tracker or expense management
- Generic recommendations without deep local curation
- Privacy concerns for users wary of Google data collection

**Licence / IP notes**
- Proprietary; free to use; Google ecosystem lock-in

---

### TREK (Open Source)

**Core features**
- Self-hosted collaborative trip planner with real-time multi-user editing
- Interactive Leaflet map with photo markers, route visualisation, and place search (Google Places or OpenStreetMap)
- Drag-and-drop day organisation with timestamped notes
- Route optimisation for stops
- 16-day weather forecast via Open-Meteo API
- Budget tracking with category breakdown, multi-currency, and per-person/per-day expense splitting
- Packing list builder
- Travel journal (magazine-style)
- Reservations and booking tracking (manual entry)
- Docker deployable with SSO (OIDC), 2FA (TOTP), offline PWA mode
- MCP server with 150+ tools and OAuth 2.1 for AI assistant integration
- Atlas module: interactive world map with personal travel statistics
- Vacay module: vacation day planner with calendar view
- Collab module: group chat and shared notes

**Differentiating features**
- Only fully open-source, self-hostable option with feature parity to commercial tools
- MCP integration for AI assistant control (150+ tools, 27 OAuth scopes)
- Per-person expense splitting built in
- Travel statistics and world map (Atlas module)
- Privacy-first: user controls their own data

**UX patterns**
- Modular add-ons (Vacay, Atlas, Collab, Journey) extend the core
- PWA for offline mobile use without native app stores
- Docker deployment with environment configuration

**Integration points**
- Google Places or OpenStreetMap for place search
- Open-Meteo for weather data (free, no API key required)
- MCP protocol for AI assistant integration
- OAuth 2.1 / OIDC / TOTP for authentication

**Known gaps**
- No native GDS or OTA booking integration (manual booking entry only)
- Requires self-hosting; no managed cloud offering
- Community-maintained; smaller support surface than commercial tools
- 3,300 GitHub stars at time of research; growing but not yet mainstream

**Licence / IP notes**
- AGPL-3.0; any derivative SaaS must open-source its changes
- OpenStreetMap data under ODbL licence; attribution required
- Open-Meteo data under CC BY 4.0

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- AI-generated day-by-day itinerary from natural-language input
- Interactive map with all planned stops visualised
- Itinerary editing (add, remove, reorder stops and activities)
- Mobile access (iOS and Android)
- PDF or shareable link export

### Differentiating Features
- End-to-end booking integration with live pricing from GDS or OTA partners
- Real-time collaborative editing for group trips
- Group voting / consensus tools for multi-party planning
- Offline-first itinerary and map access without internet
- AI adaptive replanning based on live weather, traffic, or delays
- Agentic booking (autonomous purchase completion without user re-entry)
- Expense tracking with per-person splitting and multi-currency support
- Content-creator video overlay on maps
- MCP integration for AI assistant control

### Underserved Areas / Opportunities
- True offline-first experience: most apps offer PDF fallback, not a live cached offline app
- Full trip lifecycle coverage: no single tool handles research, booking, budget, packing, and emergency info in one place
- Contextual in-destination guidance: AR, landmark identification, and real-time local context while travelling
- Authentic local recommendations: beyond the "top 10" tourist spots everyone already knows
- Post-trip tools: journal, expense reconciliation, and trip statistics rarely integrated with planning
- Agentic end-to-end booking: planning → booking → confirmation → in-trip alerts as a seamless automated flow
- Privacy-respecting cloud: gap between self-hosted TREK and commercial surveillance-model tools

### AI-Augmentation Candidates
- Natural-language re-routing: "it's raining, suggest indoor alternatives today" replanning in real time
- Adaptive budget optimisation: AI suggests trade-offs when over-budget (cheaper hotels, free attractions)
- Automated confirmation parsing: extract and structure bookings from any email format with LLM accuracy
- Packing list generation from itinerary context (destination climate, activity types, trip duration)
- Real-time local briefings: LLM-generated contextual information about the next stop (history, etiquette, hours)
- Group preference reconciliation: AI mediates differing preferences and proposes balanced consensus itinerary

---

## Legal & IP Summary

All major commercial solutions (Layla.ai, Mindtrip, Wanderlog, TripIt, iplan.ai, Wonderplan, MonkeyTravel, TripStone, Roadtrippers, Google Travel) are proprietary SaaS products with no disclosed open-source components. Their feature sets may not be replicated by copying code, but all underlying planning and booking functionality is derived from well-understood patterns (itinerary CRUD, map rendering, email parsing, API aggregation) that are not patent-encumbered for independent implementation.

The only open-source option, TREK, is licensed under AGPL-3.0. Any derivative that is deployed as a network service must publish its source code under the same licence. OpenStreetMap data (ODbL) requires attribution and share-alike for derived databases. Open-Meteo weather data is CC BY 4.0 (attribution required).

Roadtrippers holds a patent-pending on its "Autopilot™" AI routing feature; the claims are not yet public and implementation details should be treated with caution in any competing product.

No copyright or patent concerns were identified for the core feature categories (itinerary generation, booking aggregation, offline access, collaborative editing) as implemented using independent codebases and standard APIs.

---

## Recommended Feature Scope

**Must-have (MVP)**
- AI itinerary generation from destination, dates, interests, and budget (natural-language input)
- Day-by-day editable itinerary with interactive map
- Offline-first architecture: itinerary, maps, and booking confirmations cached on device
- Real-time collaborative editing for group trips
- Booking confirmation email parser (forward or Gmail sync)
- PDF/shareable link export

**Should-have (v1.1)**
- Live hotel and flight price search via aggregator API (Amadeus self-service or Skyscanner partner API)
- Activity booking integration via Viator or GetYourGuide OCTO-compliant API
- Budget tracker with per-person expense splitting and multi-currency support
- AI packing list generator from itinerary context
- Flight delay and gate change alerts
- Group voting / consensus feature

**Nice-to-have (backlog)**
- AR / Magic Camera for landmark identification and sign translation
- Weather-adaptive replanning ("it's raining — show indoor alternatives")
- Post-trip journal and travel statistics (Atlas-style world map)
- MCP server for AI assistant integration
- Agentic end-to-end booking (autonomous purchase via GDS/payment partnership)
- Reward programme and frequent-flyer points tracker
