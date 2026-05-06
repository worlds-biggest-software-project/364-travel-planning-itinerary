# Standards & API Reference

> Project: Travel Planning & Itinerary · Generated: 2026-05-04

---

## Industry Standards & Specifications

### ISO Standards

**ISO 3166 — Country Codes**
- URL: https://www.iso.org/iso-3166-country-codes.html
- Two-letter (alpha-2), three-letter (alpha-3), and numeric codes for all countries and territories. Essential for destination lookup, routing logic, and visa requirement lookups. Free to use for software implementations.

**ISO 4217 — Currency Codes**
- URL: https://www.iso.org/iso-4217-currency-codes.html
- Three-letter currency codes (e.g. USD, EUR, GBP) used for budget tracking, multi-currency expense splitting, and price display. Free to use; ISO explicitly permits software use.

**ISO 639 — Language Codes**
- URL: https://www.iso.org/iso-639-language-codes.html
- Two-letter language identifiers used for multilingual content delivery, localisation, and API request parameters (e.g. `lang=es`). Free to use.

**ISO 8601 — Date and Time Format**
- URL: https://www.iso.org/iso-8601-date-and-time-format.html
- Universal date and time representation (YYYY-MM-DD, ISO 8601 duration strings). Critical for itinerary scheduling, timezone-aware trip segments, and API interoperability.

**ISO 31030:2021 — Travel Risk Management**
- URL: https://www.iso.org/standard/54604.html
- Framework for organisational travel risk management, covering data security, traveller safety, and duty-of-care obligations. Relevant for enterprise and corporate travel features and compliance claims.

**ISO 21902:2021 — Accessible Tourism for All**
- URL: https://www.iso.org/standard/72126.html
- Requirements and recommendations for accessible tourism services. Relevant to accessibility filtering in activity and accommodation recommendations (e.g. wheelchair access, dietary needs).

---

### W3C & IETF Standards

**WCAG 2.2 — Web Content Accessibility Guidelines**
- URL: https://www.w3.org/WAI/standards-guidelines/wcag/
- International standard for web accessibility. Travel apps used by broad consumer audiences must meet at minimum WCAG 2.1 AA. Required for compliance with the EU European Accessibility Act (EAA, effective June 2025) and US ADA guidelines.

**RFC 7231 — HTTP/1.1 Semantics**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Defines HTTP request methods, status codes, and header semantics. Baseline for all REST API integrations (booking APIs, weather, maps, GDS).

**RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines `Link` header and link relations for hypermedia APIs. Relevant for navigating paginated search results from booking APIs.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- Standard for delegated authorisation. Required for Gmail inbox sync, calendar integration, and any third-party service accessing user accounts on their behalf.

**RFC 8414 — OAuth 2.0 Authorization Server Metadata**
- URL: https://datatracker.ietf.org/doc/html/rfc8414
- Discovery mechanism for OAuth 2.0 authorisation servers. Used by TREK's MCP integration with OAuth 2.1.

**OpenID Connect Core 1.0**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer on top of OAuth 2.0. Required for SSO integration (Google, Apple, enterprise IdPs) and for compliance with OIDC-based authentication in self-hosted deployments.

---

### Data Model & API Specifications

**OpenTravel Alliance (OTA) XML Schema Suite**
- URL: https://opentravel.org/download-the-opentravel-specification/
- Industry-standard XML message formats for airline, hotel, car rental, and activity data interchange. Adopted by GDS providers and major OTAs. OTA 2.0 introduces model-driven OpenAPI generation from shared libraries. Relevant for any direct GDS or supplier integration using OTA-compliant feeds.

**IATA NDC (New Distribution Capability)**
- URL: https://www.iata.org/en/programs/airline-distribution/retailing/ndc/
- Developer portal: https://developer.iata.org/en/ndc/
- XML-based airline distribution standard replacing legacy EDIFACT. Over 70 airlines support NDC, including American Airlines, Lufthansa Group, United, Qantas, Emirates, and Qatar Airways. Required for direct airline content access with rich fare attributes (seat maps, bundles, ancillaries). Open to non-IATA members.

**OCTO (Open Connectivity for Tours, Activities, and Attractions)**
- URL: https://octo.travel/
- Developer docs: https://docs.octo.travel/
- GitHub: https://github.com/octotravel
- Open-source API specification for the in-destination experiences sector. Defines shared schemas, endpoints, and capabilities for connecting booking platforms, OTAs, and resellers. Adopted by Viator, GetYourGuide, Expedia, Groupon, Klook, and 130+ members. Core handles bookings; optional capabilities cover content distribution, pricing, and pickup logistics.

**OpenAPI 3.x**
- URL: https://spec.openapis.org/oas/v3.1.0
- Machine-readable REST API description format. All major booking APIs (Amadeus, Skyscanner, Booking.com Demand API) publish or support OpenAPI specs. Use for client SDK generation, documentation, and contract testing.

**GeoJSON (RFC 7946)**
- URL: https://datatracker.ietf.org/doc/html/rfc7946
- Standard JSON format for geographic data structures (points, lines, polygons). Used for representing itinerary stops, route polylines, and map overlay data in Leaflet/Mapbox integrations.

**iCalendar (RFC 5545)**
- URL: https://datatracker.ietf.org/doc/html/rfc5545
- Standard format for calendar events (.ics files). Required for "Add to Calendar" features for flights, hotel check-ins, and activity bookings.

---

### Security & Authentication Standards

**OAuth 2.1 (Draft)**
- URL: https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
- Consolidation of OAuth 2.0 with security best practices (PKCE mandatory, implicit flow removed). Adopted by TREK's MCP server. Recommended baseline for all new OAuth implementations.

**OWASP Top 10**
- URL: https://owasp.org/www-project-top-ten/
- Industry-standard web application security risk framework. Travel apps handle PII (passport numbers, payment routing, location data) making injection, broken access control, and data exposure particularly critical to address.

**GDPR (EU General Data Protection Regulation)**
- URL: https://gdpr.eu/
- Applicable to any travel app collecting data from EU residents. Travel itinerary data (location history, travel dates, companion details) is sensitive PII. Consent management, right to erasure, and data minimisation are directly relevant.

**PCI DSS (Payment Card Industry Data Security Standard)**
- URL: https://www.pcisecuritystandards.org/
- Required if the application processes card payments directly. Most travel apps avoid PCI scope by redirecting to OTA partner checkout; however, payment tokenisation or stored payment methods require PCI compliance review.

**TOTP (RFC 6238) — Time-Based One-Time Passwords**
- URL: https://datatracker.ietf.org/doc/html/rfc6238
- Standard for 2FA authenticator app codes (Google Authenticator, Authy). Implemented by TREK for self-hosted user account security.

---

### MCP Server Specifications

**Model Context Protocol (MCP)**
- URL: https://modelcontextprotocol.io/
- Anthropic-developed open protocol enabling AI assistants to interact with external tools and data sources via standardised JSON-RPC calls. TREK implements an MCP server with 150+ tools and 27 OAuth 2.1-protected scopes covering trip creation, day planning, and packing list management. An AI-native travel planner should consider exposing an MCP server to allow Claude, GPT, and other assistants to read and write itineraries programmatically.

---

## Similar Products — Developer Documentation & APIs

### Amadeus for Developers

- **Description:** Amadeus provides self-service and enterprise travel APIs for flight search, booking, hotel content, destination data, and trip analytics. One of the two dominant GDSs alongside Sabre.
- **API Documentation:** https://developers.amadeus.com/
- **SDKs/Libraries:** Python, Java, Node.js, Ruby, PHP, Swift, Kotlin — https://developers.amadeus.com/self-service
- **Developer Guide:** https://developers.amadeus.com/get-started
- **Standards:** REST/JSON; OpenAPI 3.0 specs published; IATA NDC compliant
- **Authentication:** OAuth 2.0 (client credentials flow); API key + secret via developer portal

---

### Sabre Developer Hub

- **Description:** Sabre is a major GDS offering REST and SOAP APIs for airline booking, hotel availability, car rental, and agency solutions. Powers thousands of OTAs and corporate travel management systems.
- **API Documentation:** https://developer.sabre.com/
- **SDKs/Libraries:** REST SDKs for Java and JavaScript; SOAP libraries available
- **Developer Guide:** https://developer.sabre.com/docs/read/Home — sandbox access after registration
- **Standards:** REST/JSON and SOAP/XML; supports IATA NDC; OTA XML schemas
- **Authentication:** OAuth 2.0; sandbox credentials provided on registration

---

### Skyscanner Travel API

- **Description:** Skyscanner provides partner APIs for live flight pricing, hotel availability, and car hire. Data feeds power comparison results for hundreds of travel publishers.
- **API Documentation:** https://developers.skyscanner.net/
- **SDKs/Libraries:** No official SDKs; REST/JSON with API key in request header
- **Developer Guide:** https://developers.skyscanner.net/docs/category/getting-started
- **Standards:** REST/JSON; responses are JSON; OpenAPI spec not publicly published
- **Authentication:** API key (header parameter); partner approval required

---

### Booking.com Demand API

- **Description:** Booking.com's affiliate API provides access to accommodation inventory, car rentals, and flights. Enables search, availability checking, booking management, and reporting.
- **API Documentation:** https://developers.booking.com/demand/docs/open-api/demand-api
- **SDKs/Libraries:** No official SDKs; REST with HTTPS POST; JSON responses
- **Developer Guide:** https://developers.booking.com/demand/docs/getting-started/try-out-the-api
- **Standards:** REST/JSON; API v3 rebuilt from ground up; Affiliate ID + token authentication
- **Authentication:** Affiliate ID + API token (managed partner account required)

---

### Viator Partner API

- **Description:** Viator's Partner API provides access to 300,000+ tours, activities, and experiences for search, detail retrieval, and booking. Powers third-party travel apps and OTAs.
- **API Documentation:** https://docs.viator.com/partner-api/
- **SDKs/Libraries:** No official SDKs; REST/JSON
- **Developer Guide:** https://partnerresources.viator.com/travel-commerce/technical-guide/
- **Standards:** REST/JSON; OCTO-compatible for bookings; API key in header
- **Authentication:** API key (partner account required via Viator partner programme)

---

### GetYourGuide API

- **Description:** GetYourGuide's partner API provides access to their marketplace of activities, tours, and attraction tickets for search and booking integration.
- **API Documentation:** https://api.getyourguide.com/
- **SDKs/Libraries:** No official SDKs; REST/JSON
- **Developer Guide / Reference:** https://code.getyourguide.com/partner-api-spec/
- **Standards:** REST/JSON; OCTO-compatible for core booking flows
- **Authentication:** Partner account required; API key-based access

---

### Google Maps Platform

- **Description:** Google Maps APIs provide mapping, geocoding, place search, directions, and distance matrix services. Underpins map rendering and route optimisation in most commercial travel apps.
- **API Documentation:** https://developers.google.com/maps/documentation
- **SDKs/Libraries:** JavaScript Maps SDK, Android SDK, iOS SDK, Python, Java, Node.js, Go client libraries
- **Developer Guide:** https://developers.google.com/maps/get-started
- **Standards:** REST/JSON; Places API, Directions API, Geocoding API, Maps Embed API
- **Authentication:** API key; project-based billing via Google Cloud Console

---

### Open-Meteo Weather API

- **Description:** Free, open-source weather forecast API providing 16-day forecasts, historical data, and climate projections. No API key required for non-commercial use. Used by TREK.
- **API Documentation:** https://open-meteo.com/en/docs
- **SDKs/Libraries:** Community libraries for Python, JavaScript, Go, R
- **Developer Guide:** https://open-meteo.com/en/docs#getting-started
- **Standards:** REST/JSON; WMO weather code conventions; CC BY 4.0 data licence
- **Authentication:** None for non-commercial use; API key for commercial plans

---

### OpenStreetMap / Overpass API

- **Description:** Open geographic database with global coverage. Used for map rendering (via Leaflet with OSM tiles), place search, and point-of-interest data as a free alternative to Google Maps.
- **API Documentation:** https://wiki.openstreetmap.org/wiki/API
- **Overpass API:** https://overpass-api.de/
- **SDKs/Libraries:** Leaflet.js (mapping), Nominatim (geocoding), OSM tags for POI queries
- **Developer Guide:** https://wiki.openstreetmap.org/wiki/Develop
- **Standards:** XML and JSON outputs; ODbL licence for data; attribution required
- **Authentication:** None for read access; OAuth 2.0 for write/editing

---

## Notes

**Emerging: Agentic Travel Booking**
The Mindtrip/Sabre/PayPal partnership signals a shift toward fully agentic travel booking where an AI assistant completes multi-step purchases autonomously. There is no formalised standard for agentic travel transactions yet; MCP is the most promising protocol for AI-controlled booking flows. Monitoring IATA's NDC roadmap and the W3C Web Payments Working Group for relevant emerging standards is recommended.

**EDIFACT Legacy**
Many established GDS integrations still rely on UN/EDIFACT message formats (BSP Link, UFTAA standards). New implementations should target NDC and REST-based APIs rather than EDIFACT; however, awareness of EDIFACT may be needed for legacy partner integrations.

**GDPR and Travel PII**
Passport numbers, travel history, location data, and companion details collected during itinerary planning constitute sensitive PII under GDPR. Any cloud deployment targeting EU users must implement consent management, data residency controls, and right-to-erasure workflows from the outset.

**OCTO Adoption**
The OCTO standard is growing rapidly (130+ members as of 2025). Implementing OCTO as the primary interface for tours and activities consolidates integrations with Viator, GetYourGuide, Expedia, Klook, and Groupon through a single spec, significantly reducing integration maintenance burden.
