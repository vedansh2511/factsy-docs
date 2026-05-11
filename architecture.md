# Architecture

## System diagram

```
┌──────────────────────┐        ┌──────────────────────────────────────────────┐
│    iOS / Android     │        │               factsy-backend-service          │
│    Mobile Client     │        │               (Spring Boot 4, Java 17)        │
│                      │        │                                               │
│  ┌────────────────┐  │        │  ┌──────────────────────────────────────────┐ │
│  │ Camera / scan  │  │        │  │  CaptureController                       │ │
│  │ Barcode reader │  │        │  │  POST /capture/analysis (multipart)      │ │
│  │ OFF SDK        │  │        │  └──────────────┬───────────────────────────┘ │
│  └───────┬────────┘  │        │                 │                             │
│          │           │  HTTPS │                 ▼                             │
│          └───────────┼────────►  ┌──────────────────────────────────────────┐ │
│                      │        │  │  AnalysisService  (orchestrator)         │ │
│  ┌────────────────┐  │        │  │                                          │ │
│  │ JWT token      │  │        │  │  1. Resolve product data                 │ │
│  │ (Bearer)       │  │        │  │  2. Check analysis cache                 │ │
│  └────────────────┘  │        │  │  3. Run AI analysis (if miss)            │ │
└──────────────────────┘        │  │  4. Run personalization (always)         │ │
                                │  │  5. Persist + async side-effects         │ │
                                │  └────┬─────────┬────────────┬──────────────┘ │
                                │       │         │            │                │
                                │       ▼         ▼            ▼                │
                                │  ┌─────────┐ ┌──────────┐ ┌──────────────┐   │
                                │  │MongoDB  │ │AI Layer  │ │OpenFoodFacts │   │
                                │  │Atlas    │ │          │ │API           │   │
                                │  │         │ │text/image│ │(WebClient,   │   │
                                │  │users    │ │providers │ │1.5s timeout) │   │
                                │  │analysis │ │(pluggable│ └──────────────┘   │
                                │  │history  │ │via       │                    │
                                │  │product_ │ │factory)  │                    │
                                │  │data     │ └──────────┘                    │
                                │  │product_ │                                 │
                                │  │analysis │                                 │
                                │  └─────────┘                                 │
                                └──────────────────────────────────────────────┘
```

---

## Request flow — 5 paragraphs

**Step 1 — Authentication.** Every request carries a JWT issued by `/auth/anonymous` (guest) or `/auth/login` (registered). Spring Security validates the token before the request reaches any controller. Anonymous sessions expire after 7 days; registered sessions after 30. The two user types share the same flow — guests get full analysis, just without persistent preferences.

**Step 2 — Input routing.** `CaptureController` accepts a multipart request with three optional parts: a barcode string, an `offData` payload (pre-fetched by the client from the OpenFoodFacts SDK), and a product image. At least one must be present. If `offData` is present and its barcode matches, it takes priority — zero AI calls needed for product extraction. If not, the backend falls back to its own OFF lookup (1.5 s timeout), then to vision-model image extraction. This ordering is a deliberate cost ladder: the cheapest path runs first.

**Step 3 — Two-stage AI pipeline.** `AnalysisService` is the orchestrator. Stage 1 produces a `ProductData` entity: a normalized, user-agnostic representation of the product. Stage 2 takes that entity, checks a barcode-keyed MongoDB cache, and either returns cached analysis JSON or runs a text LLM call to generate it. Both stages are isolated from user identity — the same cached `analysisJson` is valid input for any user's personalization. Separation of concerns here is the architectural decision that enables caching.

**Step 4 — Personalization.** A second text LLM call scores the product against the authenticated user's `PersonalizationData` (diet preferences, allergies, health conditions, fitness goals). This call is always fresh. Caching it would require invalidating on every profile update, which is complex and not worth it at current scale.

**Step 5 — Persistence and async side-effects.** The merged response is written to `analysis_history` synchronously (the client needs the `historyId`). Hit-count increments on cached documents and personalized-insights regeneration happen via `@Async` — fire-and-forget. They do not block the response. The total path from cache hit to response is 1.5–2 s. A full image-extraction path takes 5–7 s.

---

## Separation of concerns: LLM vs deterministic code

The core architectural discipline is that **LLMs do only what deterministic code cannot**: extracting unstructured product data from an image, and generating a natural-language health score. Everything else is deterministic:

- Routing logic (which path to take) — deterministic
- OpenFoodFacts field mapping — deterministic
- Cache key derivation (barcode) — deterministic
- Report threshold (≥ 3 → purge) — deterministic
- Quality gate (`confidenceScore < 0.6` → don't cache) — deterministic
- Daily scan limit enforcement — deterministic

This boundary is what makes the system testable, auditable, and cost-predictable. When an LLM returns malformed output, the blast radius is contained to that one stage — not to the entire response.
