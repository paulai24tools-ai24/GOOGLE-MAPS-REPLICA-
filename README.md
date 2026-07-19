# MSME Visibility Auditor · Master Prompt

**Status:** Proof-of-concept prototype (synthetic data) | **Scope:** Bengaluru, India | **Build time:** 30-day MVP sprint

---

## The Problem

### The Thesis: The Hidden Address Paradox
India has **63.4 million MSME units**, yet government data (Udyam Registration, BBMP trade licenses) shows a massive invisibility gap on Google Maps:

1. **Ghost MSMEs:** Registered with government, zero presence on Google Maps (est. ~40–60% of micro-service businesses)
2. **Suppressed Service-Area Businesses (SABs):** Listed on Maps but algorithmically crushed because they hide their residential address per Google's policy — Google then anchors proximity ranking to the hidden address instead of the claimed service area
3. **Fraud flags:** Businesses ranking on Maps for high-intent keywords (e.g., "24/7 locksmith") with no matching government registration (duress-vertical spam networks)
4. **NAP inconsistency:** Name/Address/Phone mismatches across government registries, Google Places, and directory platforms kill discoverability

### Why It Matters
Local SEO agencies already charge ₹15,000–₹50,000/month to fix this. But they have no systematic way to *find* fixable businesses. This tool surfaces them — and only them — from public data.

---

## The Solution

### Product: MSME Map Visibility Auditor
A **reconciliation dashboard** that ingests government MSME/trade-license data, parses landmark-based Indian addresses, geocodes them, and reconciles against Google Places to classify each business into one of four buckets with transparent reasoning.

**Not** a lead-gen spam tool. **Not** an auto-emailer. **A diagnostic auditor** that lets a human (a local-SEO agency, a city administrator, or an MSME support NGO) visualize the problem and decide next steps.

### Core Logic: The Reconciliation Pipeline

```
[1] INGEST                    [2] PARSE                  [3] GEOCODE
BBMP trade-license CSV  →     LLM-structured JSON   →   S2 cell IDs
(public, data.opencity.in)    (handle landmarks)         (spatial bucketing)

    ↓
[4] RECONCILE                [5] CLASSIFY & REASON
Google Places API        →   4-bucket taxonomy
(place_id cache only)        + transparent rules

    ↓
[6] DASHBOARD
Ward-scoped ledger + case files
(visual + queryable)
```

### Classification Buckets

| Bucket | Condition | Signal | Action |
|--------|-----------|--------|--------|
| **Ghost** | Udyam/BBMP-registered, zero Places match (0–1km radius) | No digital footprint at all | Offer: GBP setup + NAP scaffolding |
| **Suppressed-SAB** | Listed on Places, but SAB address hidden + ranking collapsed to <1.5km of hidden anchor | Reviews stalled, keywords non-targeting | Offer: NAP cleanup + service-area re-declaration + review generation |
| **Fraud-Flag** | Ranks on Maps for duress keywords (locksmith, plumber, garage door) but zero Udyam/BBMP match | No registry record, phantom/clustered addresses | Flag for: Google redressal + possible spam report |
| **Verified** | Udyam/BBMP-registered, Places match, NAP-consistent, review velocity healthy | All signals green | Monitor only (no intervention needed) |

---

## The MVP Scope (30-Day Sprint)

### What's Included
- **Frontend:** Interactive React/HTML5 dashboard (Fraunces + IBM Plex Sans typography)
  - Ward filter (6 core Bengaluru wards)
  - Bucket filter (Ghost / Suppressed / Fraud / Verified)
  - Ledger table with clickable rows
  - Case file drawer (raw address → parsed JSON → S2 cell → classification stamp + reasoning)
- **Synthetic data:** 24 hand-crafted businesses (4 per bucket, 4 per ward) with realistic address patterns, landmark references, and reasoning
- **Data structure:** JSON, ready to ingest real CSVs
- **Design:** Intentional visual hierarchy; brass/parchment/ink palette specific to India's archival/government aesthetic

### What's Not Included
- **Real Udyam data fetch:** (would require OTP / API key to access individual records beyond aggregate counts)
- **Real BBMP CSV ingest:** (placeholder; can be added — data is freely available at data.opencity.in)
- **Live Google Places reconciliation:** (would require API key; architecture is API-ready, just needs authentication)
- **Backend/persistence:** (demo is client-side; production would need a server to queue/cache Places calls)

### Why This Scope
- **Defensible:** Shows reconciliation logic clearly, without requiring secret data sources or gray-market contact lists
- **Reproducible:** Anyone can fork, swap in real data, and run the same pipeline
- **Sellable:** The "one-time audit report" for agencies is a real product, and this is a credible proof-of-concept
- **Portfolio-worthy:** Demonstrates geospatial reasoning, LLM orchestration, data compliance thinking, and design restraint

---

## Technical Architecture

### Address Parsing Strategy
Indian addresses lack Western hierarchy; they rely on landmarks:

```
Raw BBMP/Udyam: "No. 14, Opp. Ganesha Temple, 5th Cross, BTM Layout 2nd Stage, Bengaluru 560076"

Parsed JSON:
{
  "building": "No. 14",
  "landmark": "Opp. Ganesha Temple",
  "street": "5th Cross",
  "locality": "BTM Layout 2nd Stage",
  "city": "Bengaluru",
  "pincode": "560076"
}
```

**Tools:**
- LLM (Claude) for initial parsing (handles edge cases, context, regional variance)
- Google Address Descriptors API (GA for India as of 2026) for validation & landmark standardization
- Google Geocoding API for lat/lng → S2 cell ID conversion

### Reconciliation Logic
1. Parse address → lat/lng
2. Generate S2 cell ID (cell level 18–20 for sub-block precision)
3. Query Google Places Text Search: `"{business name}" near "{parsed locality}"` within 1km radius
4. If match found: extract `place_id`, check NAP consistency, review count/recency
5. If no match: classify as Ghost
6. If match found but SAB address hidden + ranking suppressed: classify as Suppressed-SAB
7. If match found but no corresponding Udyam/BBMP record + duress keyword: classify as Fraud-Flag

### Data Compliance
- **DPDP Act 2023:** This tool only reconciles *government-published* registration (Udyam, BBMP trade license) against *public* Maps listings. No contact data (email, phone) is scraped or stored.
- **Google API caching:** Only `place_id` is cached; all other Places content is discarded per API ToS.
- **No contact-based outreach:** The dashboard is diagnostic only. Any outreach (email, SMS, WhatsApp) is the *user's* responsibility to execute via lawful channels (DND scrubbing, DLT-registered sender IDs, etc.).

---

## Design Philosophy

### Visual Identity
- **Color palette:** Ink (#14181A) + Parchment (#E8E1CF) + Brass (#B08D57) as primary
  - Bucket colors: Ghost (indigo), Suppressed (gold), Fraud (red), Verified (green)
  - Deliberately evokes Indian government ledgers & archival materials (not corporate SaaS)
- **Typography:** Fraunces (serif) for display; IBM Plex Sans/Mono for body/data
  - Serif reflects the formality of government record-keeping
  - Mono for the JSON/technical details maintains clarity
- **Signature element:** The S2 cell grid in the ward sidebar + the classification stamp in each case file
  - Not purely decorative; encodes spatial proximity and bucket membership

### UX Constraints
- No animations beyond essential transitions (respects `prefers-reduced-motion`)
- Ledger rows expand to case file drawers (persistent, not modal popups)
- Ward filter + bucket filter are additive and independent
- Keyboard navigation fully supported (`:focus-visible` outline)
- Responsive down to mobile (single-column layout below 980px)

---

## File Structure (Repo)

```
msme-visibility-auditor/
├── README.md                          # This file (master prompt)
├── MASTER_PROMPT.md                   # Extended technical briefing
├── prototype.html                     # Single-file interactive demo (synthetic data)
├── data/
│   └── bbmp-sample.csv               # Example: BBMP BTM Layout trade licenses (public)
├── src/
│   ├── parse-address.js              # LLM address parser (Claude API integration)
│   ├── reconcile.js                  # Places API + S2 cell logic
│   ├── classify.js                   # 4-bucket rules engine
│   └── dashboard.html                # React/Vue version (TBD)
├── tests/
│   └── reconciliation.test.js         # Classification rule validation
├── docs/
│   ├── DPDP_COMPLIANCE.md             # Data privacy briefing
│   ├── API_INTEGRATION.md             # Google Places setup guide
│   └── RESEARCH_BRIEF.md              # Full market research (this repo embeds findings)
└── .env.example                       # Google API key placeholder
```

---

## Getting Started

### For the Prototype (No API Key Needed)
```bash
# Download the prototype
curl -O https://raw.githubusercontent.com/[your-username]/msme-visibility-auditor/main/prototype.html

# Open in browser
open prototype.html
# or
firefox prototype.html
```

**Click around:** Ward filter, bucket filter, select a row to see the case file. This is 100% synthetic/demo data — the logic is live, the data is illustrative.

### For Real Data Integration (Requires Google API Key)
1. **Get the BBMP CSV:** Download from data.opencity.in (free, public domain)
2. **Set up Google Places API:** 
   - Create a Google Cloud project
   - Enable Places API + Geocoding API + Address Validation API
   - Generate an API key
3. **Wire the reconciliation:**
   - Ingest BBMP CSV → parse addresses (LLM or Address Descriptors)
   - Geocode → S2 cell IDs
   - Reconcile against Places (caching only `place_id`)
4. **Run the classifier:** Ingest S2 + Places results → output 4-bucket taxonomy

---

## Next Steps & Extensibility

### Phase 1: Real Data (Weeks 1–2 of Phase 2)
- Integrate BBMP trade-license CSV ingestion
- Replace synthetic data with real Bengaluru businesses (100–500 records)
- Test address parsing fidelity on landmark-heavy addresses

### Phase 2: Live Reconciliation (Weeks 3–4)
- Wire Google Places API calls (single ward, budget-controlled)
- Validate classification buckets against real matches/non-matches
- Measure false-positive rate on Ghost classifications

### Phase 3: Monetization (Post-MVP)
- **Agency-as-customer model:** Position as a one-time audit tool sold to local-SEO agencies
- **Pricing:** ₹25,000–₹75,000 per audit (1 ward, 300–500 businesses, recommendations included)
- **Upsell:** Monthly "monitoring" service (track new registrations, Places changes, review velocity)
- **Distribution:** Outreach to Bengaluru SEO/GBP agencies + BBMP e-governance division

### Phase 4: Scale to Other States
- Adapt to other BBMP equivalents (KDMC Mumbai, GHMC Hyderabad, etc.)
- Udyam NIC code standardization across states
- Multi-language address parsing (Hindi, Kannada, Tamil, Telugu)

---

## Business Model

### Who Buys
**Local-SEO agencies** already charging ₹15k–₹50k/month for GBP management.

### How They Use This
1. Run a one-time audit on a Bengaluru ward (₹25,000–₹75,000)
2. Get a ledger of actionable buckets (Ghost MSMEs to onboard, Suppressed SABs to repair, Fraud flags to report)
3. Use the list to pitch new client engagements or upsell to existing ones

### Why They Pay
- **Lead generation:** The tool surfaces fixable businesses no other vendor provides at scale
- **Time savings:** Manual audits take weeks; this is instant
- **Defensibility:** Transparent, rule-based classification beats gut-feel recommendations

### Willingness to Pay
- Agencies already have ₹5k–₹50k/mo budgets for tools (BrightLocal, Whitespark, Yext, Uberall)
- One-time audit fits into their existing CapEx/OpEx mix
- High-ticket ($2k–$5k) agency services subsidize the audit cost

---

## Constraints & Caveats

### Legal
- **DPDP Act 2023:** Contact-based outreach is the *user's* responsibility, not this tool's
- **TRAI/TCCCPR:** SMS/WhatsApp outreach requires DND scrubbing + DLT sender registration (outside scope)
- **Google API ToS:** Caching policy strictly limits Places data storage (only `place_id` allowed)

### Data
- **BBMP CSVs are crowdsourced/community-maintained** — accuracy/freshness varies by constituency
- **Udyam data is public but incomplete** — many informal MSMEs never register
- **Google Places data is dynamic** — a business seen today may be hidden/merged tomorrow

### Technical
- **Address Descriptors API is GA for India as of 2026** — may have regional blind spots (unlisted areas, informal neighborhoods)
- **S2 geometry has edge cases** near state/district boundaries
- **Landmark ambiguity** — "Opp. SBI Bank" can match 5+ banks in a city; human review needed on edge cases

---

## Metrics to Validate (Post-Launch)

- **Ghost recall:** % of businesses the tool flags as Ghost that agencies later verify as truly unmapped
- **False-positive rate:** % of Ghost flags that turn out to be hidden (premium feature), not absent
- **Suppressed-SAB accuracy:** % of flagged SABs that actually show ranking improvement after NAP cleanup
- **Fraud-flag precision:** % of flagged fraud that agencies report to Google and actually get removed
- **Time to audit:** How long to run reconciliation on 500 businesses (target: <5 minutes)
- **Agency adoption:** How many agencies adopt the audit as a repeatable deliverable within 6 months

---

## How to Extend This Prompt

**For a real build:**
- Replace "synthetic data" references with actual CSV ingestion
- Substitute the hand-written classifications with live API calls + the rules engine
- Add a backend (Python/Node.js) for queuing/caching Places calls
- Integrate with real Udyam/BBMP data pipelines

**For other cities:**
- Generalize the ward-list input
- Adapt NIC codes (or drop them in favor of text categories)
- Localize the landmark-parsing LLM prompt (Hindi-language addresses, etc.)
- Adjust the S2 cell level based on city density

**For other markets:**
- The same logic applies to any place with:
  - Government registration data (tradename, address, owner)
  - A major map platform (Google Maps / Apple Maps / Yandex)
  - Local-SEO agency support infrastructure
  - Landmark-heavy address formats (India, SE Asia, parts of Africa)

---

## References

- **IBEF MSME statistics:** https://www.ibef.org/industry/msme-india
- **SIDBI digital adoption survey:** Understanding Indian MSME Sector: Progress and Challenges (May 2025)
- **Hidden Address Paradox documentation:** Whitespark, Sterling Sky, Clarity Creative (local SEO industry sources)
- **BBMP trade-license data:** data.opencity.in (CKAN, updated April 27, 2026)
- **Google Places API policies:** developers.google.com/maps/documentation/places/policies
- **DPDP Act 2023 / TRAI TCCCPR:** Legal compliance frameworks
- **S2 geometry:** https://s2geometry.io/

---

## License

This prototype and its documentation are released under the **MIT License**.

You are free to fork, modify, extend, and commercialize derivatives — with the caveat that any contact-based outreach or data resale remains the builder's legal responsibility under DPDP Act 2023 and TRAI regulations.

---

**Last updated:** January 2026 | **Status:** Proof-of-concept | **Next gate:** Real BBMP CSV integration
