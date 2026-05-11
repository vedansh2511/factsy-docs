# Factsy — Backend Architecture & Design Docs

> **Factsy** is a consumer product-scanning app that lets users photograph or scan a product barcode and instantly receive a personalized health, ingredient, and sustainability analysis. This repository documents the backend system design — no source code is included.

![License](https://img.shields.io/badge/license-proprietary-red)
![Stack](https://img.shields.io/badge/stack-Spring%20Boot%204%20%2B%20MongoDB-green)
![AI](https://img.shields.io/badge/AI-OpenAI%20%7C%20Claude%20%7C%20Gemini-blueviolet)
![Status](https://img.shields.io/badge/status-production-brightgreen)

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Two-Stage Analysis Architecture](#2-two-stage-analysis-architecture)
3. [Barcode-Keyed Caching Design](#3-barcode-keyed-caching-design)
4. [Cost vs Latency Tradeoffs](#4-cost-vs-latency-tradeoffs)
5. [API Contract](#5-api-contract)
6. [Technology Stack](#6-technology-stack)
7. [Data Model](#7-data-model)
8. [Resilience & Observability](#8-resilience--observability)

---

## 1. System Overview

Factsy's backend handles three responsibilities in every product scan:

| Responsibility | Mechanism |
|---|---|
| **Product data resolution** | Barcode → OpenFoodFacts (client-side or server-side) → AI image extraction (fallback) |
| **User-agnostic analysis** | AI text call — cached per barcode after first scan |
| **Personalized response** | AI text call — always fresh, uses user's diet/allergy/condition profile |

The split between (2) and (3) is the central cost-saving insight: the same product analysed for 1,000 users triggers only **one** user-agnostic AI call; the other 999 pay only for the cheap personalization call.

---

## 2. Two-Stage Analysis Architecture

```
Mobile client
     │
     │  POST /capture/analysis
     │  ├─ barcode       (optional)
     │  ├─ offData       (optional – client-side OpenFoodFacts payload)
     │  └─ image         (optional – JPEG/PNG ≤ 10 MB)
     ▼
┌────────────────────────────────────────────────────────────────────────┐
│                       STAGE 1 — PRODUCT DATA RESOLUTION                │
│                                                                        │
│   ┌──────────────────┐                                                 │
│   │  barcode present? │                                                 │
│   └────────┬─────────┘                                                 │
│            │ YES                            NO (image-only path)       │
│            ▼                                        │                  │
│   ┌──────────────────────┐                          │                  │
│   │ product_data cache   │◄─ MongoDB lookup         │                  │
│   │  (keyed by barcode)  │                          │                  │
│   └──────┬───────────────┘                          │                  │
│      HIT │        │ MISS                            │                  │
│          │        ▼                                 ▼                  │
│          │  ┌─────────────────┐       ┌─────────────────────────┐     │
│          │  │ offData present?│       │  AI IMAGE EXTRACTION    │     │
│          │  └──────┬──────────┘       │  (AiImageProvider)      │     │
│          │     YES │      │ NO        │  barcode + product fields│     │
│          │         ▼      ▼           └────────────┬────────────┘     │
│          │  ┌────────┐ ┌──────────┐               │                  │
│          │  │ Map    │ │ Backend  │               │                  │
│          │  │ offData│ │ OFF API  │               │                  │
│          │  │(no AI) │ │ fallback │               │                  │
│          │  └───┬────┘ └────┬─────┘               │                  │
│          │      └─────┬─────┘                      │                  │
│          │            ▼                            │                  │
│          │     ProductData entity                  │                  │
│          │     persisted to cache ◄────────────────┘                  │
│          │            │                                                │
│          └────────────┘                                                │
│                        ProductData  (resolved from any path)          │
└────────────────────────────────────────────┬───────────────────────────┘
                                             │
                                             ▼
┌────────────────────────────────────────────────────────────────────────┐
│                    STAGE 2 — USER-AGNOSTIC ANALYSIS                    │
│                                                                        │
│   ┌────────────────────────────────┐                                   │
│   │   product_analysis cache       │◄─ MongoDB lookup by barcode       │
│   │   (keyed by barcode)           │                                   │
│   └──────────┬─────────────────────┘                                  │
│          HIT │           │ MISS                                        │
│              │           ▼                                             │
│              │   ┌─────────────────────────────────────┐              │
│              │   │  AI TEXT ANALYSIS                   │              │
│              │   │  AnalysisPromptBuilder               │              │
│              │   │  → AiTextProvider.generateText()     │              │
│              │   │  → scores, ingredients, regulatory, │              │
│              │   │    env impact (NO user profile)      │              │
│              │   └──────────────────┬──────────────────┘              │
│              │                      │ if barcode + quality ≥ PARTIAL  │
│              │                      ▼                                  │
│              │             persist analysisJson                        │
│              │             to product_analysis cache                   │
│              │                      │                                  │
│              └──────────────────────┘                                  │
│                       analysisJson (merged either way)                 │
└────────────────────────────────────────────┬───────────────────────────┘
                                             │
                                             ▼
┌────────────────────────────────────────────────────────────────────────┐
│                    STAGE 3 — PERSONALIZATION (always fresh)            │
│                                                                        │
│   user.personalizationData                                             │
│   (diet, allergies, health conditions, goals)                          │
│            │                                                           │
│            ▼                                                           │
│   PersonalizationPromptBuilder                                         │
│   → AiTextProvider.generateText()                                      │
│   → { score, category, suitability, concerns, tip }                   │
│                                                                        │
└────────────────────────────────────────────┬───────────────────────────┘
                                             │
                                             ▼
┌────────────────────────────────────────────────────────────────────────┐
│                    STAGE 4 — PERSISTENCE (async, fire-and-forget)      │
│                                                                        │
│   analysis_history.save(merged response)                               │
│   InsightsService.regenerateInsightsAsync(userId)                      │
│   ProductAnalysisService.incrementHitCountAsync(barcode)  ← if cache  │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
                                             │
                                             ▼
                              ApiResponse<AnalysisHistory>
                              returned to mobile client
```

### Data Sources by Path

| Input | Stage 1 Resolution | AI Calls |
|---|---|---|
| `barcode` + client `offData` | Deterministic field mapping (no AI) | 1 — personalization only (if analysis cached) |
| `barcode` only (cache miss) | Server-side OpenFoodFacts API | 1–2 depending on cache state |
| `image` only | AI image extraction | 2 — extraction + personalization |

---

## 3. Barcode-Keyed Caching Design

### Design Decision: Use the Barcode as a Stable Cache Key

Rather than hashing product image bytes (which vary per photo) or relying on user-submitted strings (which vary in casing/whitespace), Factsy uses the **barcode** (EAN-13 / UPC-A) as the sole deterministic cache key. Barcodes are assigned by GS1 and are globally unique per product variant — making them ideal natural keys with zero collision risk.

When a barcode is unavailable (image-only scan), the analysis is **never cached** — this was an explicit design choice to avoid poisoning the cache with low-confidence, potentially wrong product matches.

### Two Independent Cache Layers

```
┌──────────────────────────────────────────────────────────┐
│  Layer 1: product_data  (MongoDB collection)             │
│                                                          │
│  barcode (unique index) → ProductData document           │
│  ├─ productName, brand, category, size                   │
│  ├─ rawIngredientsText, ingredientsList[]                │
│  ├─ nutritionalInfo {}                                   │
│  ├─ certifications[], claimedBenefits[]                  │
│  ├─ dataQuality: COMPLETE | PARTIAL | INSUFFICIENT       │
│  ├─ dataSource: OPEN_FOOD_FACTS | AI_EXTRACTED           │
│  └─ extractionCount (incremented async on cache hits)    │
│                                                          │
│  Purpose: avoid redundant OFF API calls + AI extraction  │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  Layer 2: product_analysis  (MongoDB collection)         │
│                                                          │
│  barcode (unique index) → ProductAnalysis document       │
│  ├─ analysisJson: serialized AnalysisResponse            │
│  │   (scores, ingredient breakdown, regulatory, env)     │
│  ├─ createdAt                                            │
│  └─ hitCount (incremented async on every cache hit)      │
│                                                          │
│  Purpose: avoid re-running user-agnostic AI analysis     │
└──────────────────────────────────────────────────────────┘
```

### Cache Invalidation via User Reports

A democratic invalidation mechanism replaces manual moderation:

```
User reports inaccurate product  →  product_reports collection
                                     unique index: (userId, barcode)
                                     prevents duplicate reports

reportCount per barcode ≥ 3      →  DELETE product_data entry
                                    DELETE product_analysis entry
                                    Next scan re-runs full extraction
```

**Why 3?** Trades false-positive risk (one malicious user can't single-handedly bust a good cache entry) against time-to-fix (a bad entry is corrected after ≥ 3 distinct users flag it). Configurable via `factsy.barcode.report.threshold`.

### Quality Gate: Don't Cache What You're Not Sure About

Cache writes are gated on `DataQuality`:

| DataQuality | Meaning | Cached? |
|---|---|---|
| `COMPLETE` | Full nutrition data available | Yes |
| `PARTIAL` | Ingredients present, nutrition missing | Yes (accepted tradeoff) |
| `INSUFFICIENT` | AI couldn't extract enough fields | **No** |

Analysis responses with `confidenceScore < 0.6` are returned to the user but never persisted — preventing low-quality entries from poisoning the cache.

### Race Condition Handling

When two users scan the same new barcode simultaneously, both reads miss the cache and both writes arrive concurrently. The `barcode` unique index causes one write to throw `DuplicateKeyException`. The service catches this and re-fetches the winning document — no data loss, no duplicate entries. One extra read query is the only overhead.

---

## 4. Cost vs Latency Tradeoffs

### Cost Profile per Scan (Relative to Full Fresh Extraction = 100%)

| Scan Scenario | AI Calls | Relative Cost | Latency (est.) |
|---|---|---|---|
| Both caches hit | 1 (personalization) | **10–20%** | ~1.5–2 s |
| `product_data` hit, `product_analysis` miss | 1 (analysis) + 1 (personalization) | **40–60%** | ~3–4 s |
| OFF data path (client-side) | 0 extraction + 1 analysis + 1 personalization | **50–70%** | ~3–4 s |
| Image extraction path | 1 image + 1 analysis + 1 personalization | **110–120%** | ~5–7 s |
| **Break-even point** | — | 2 scans/product | — |

> After 2 unique scans of the same product, every subsequent scan pays only for personalization — permanently.

### Key Tradeoff Decisions

**1. Personalization is never cached**

Personalization is computed fresh on every scan because it depends on a mutable user profile (allergies, diet, conditions). Caching it would require cache invalidation on every profile update — complex, error-prone, and premature at current scale. The call is cheap relative to extraction, so the tradeoff favors simplicity.

**2. Daily scan limit with in-memory staleness**

Per-user daily call counts are tracked with an in-memory Caffeine cache (5-minute TTL, 50 k max entries). This skips a MongoDB aggregation on the hot scanning path. The accepted cost: a user at the daily boundary may overshoot by a few requests within the TTL window. Acceptable for MVP; resolvable with a Redis atomic counter if abuse becomes a concern.

**3. OpenFoodFacts backend fallback timeout at 1.5 s**

The server-side OFF integration uses a hard 1.5 s WebClient timeout. If OFF is slow, the system falls back to AI image extraction rather than blocking the user. OFF's reliability is treated as a nice-to-have speedup, not a hard dependency.

**4. Async-only persistence of hit counts and insights**

`hitCount`, `extractionCount`, and personalized insights regeneration are fire-and-forget `@Async` operations. They do not block the response path. Occasional lost increments during process restarts are acceptable — these are observability counters, not billing data.

**5. Single-provider AI at a time**

Only one AI provider is active at runtime (configured via `factsy.ai.provider`). This avoids fan-out cost and simplifies retry/circuit-breaker reasoning. The provider abstraction (`AiTextProvider` / `AiImageProvider` interfaces + factory) means switching providers is a one-line config change with no code changes.

**6. Prompt separation prevents cache drift**

`AnalysisPromptBuilder` produces strictly user-agnostic prompts. `PersonalizationPromptBuilder` handles all user-profile logic. This separation guarantees that a cached `analysisJson` is always valid input to any user's personalization call — the contract between stages is stable.

---

## 5. API Contract

Base URL: `https://api.factsy.app` (production)

All endpoints require `Authorization: Bearer <jwt>` unless noted.  
All responses follow the envelope: `{ "success": bool, "data": T, "errorCode": string|null, "errorMessage": string|null, "timestamp": ISO-8601 }`.

---

### Authentication

#### `POST /auth/anonymous`
Create a guest session (no credentials required).

**Request**
```json
{
  "deviceId": "abc-123-def",
  "platform": "IOS | ANDROID"
}
```

**Response `200`**
```json
{
  "userId": "usr_abc123",
  "accessToken": "<jwt>",
  "refreshToken": "<opaque>",
  "expiresIn": 604800
}
```

---

#### `POST /auth/login`
Authenticate a registered user.

**Request**
```json
{
  "email": "user@example.com",
  "password": "••••••••"
}
```

**Response `200`** — same shape as `/auth/anonymous`.

---

#### `POST /auth/refresh`
Exchange a refresh token for a new access token.

**Request**
```json
{ "refreshToken": "<opaque>" }
```

**Response `200`** — same shape as `/auth/anonymous`.

---

#### `POST /auth/upgrade`
Upgrade an anonymous session to a full account.

**Request**
```json
{
  "email": "user@example.com",
  "password": "••••••••",
  "name": "Alice"
}
```

---

#### `POST /auth/logout`
Invalidate the current session. No request body.

---

### Product Analysis

#### `POST /capture/analysis`
**Content-Type:** `multipart/form-data`

| Part | Type | Required | Description |
|---|---|---|---|
| `request` | `application/json` | Yes | Scan metadata (see below) |
| `image` | `image/jpeg` or `image/png` | Conditional | Required when barcode is absent or OFF lookup fails. Max 10 MB. |

**`request` part schema**
```json
{
  "barcode": "5901234123457",
  "offData": {
    "code": "5901234123457",
    "product_name": "Organic Oat Milk",
    "brands": "Oatly",
    "ingredients_text": "Water, oats (10%), ...",
    "nutriments": {
      "energy-kcal_100g": 46,
      "fat_100g": 1.5,
      "carbohydrates_100g": 6.7,
      "proteins_100g": 1.0,
      "fiber_100g": 0.8,
      "sodium_100g": 0.1
    },
    "allergens_tags": ["en:gluten"],
    "labels_tags": ["en:organic"],
    "nutriscore_grade": "a",
    "ecoscore_grade": "b",
    "nova_group": 1,
    "quantity": "1L",
    "categories_tags": ["en:plant-based-milks"]
  }
}
```

> Either `barcode`, `offData`, or `image` must be provided. `offData.code` must match `barcode` if both are present.

**Response `200`**
```json
{
  "historyId": "hist_xyz789",
  "capturedAt": "2026-05-11T10:23:00Z",
  "dataSource": "CACHE | OPEN_FOOD_FACTS | AI_EXTRACTED",
  "processingTimeMs": 1847,
  "productInfo": {
    "name": "Organic Oat Milk",
    "brand": "Oatly",
    "category": "Plant-based milks",
    "size": "1L",
    "barcode": "5901234123457"
  },
  "overallResponse": {
    "score": 82,
    "category": "GOOD",
    "summary": "High fibre, low saturated fat, NOVA grade 1."
  },
  "personalizedResponse": {
    "score": 75,
    "suitability": "SUITABLE",
    "insight": "Fits your dairy-free diet. Watch the sodium if you have hypertension.",
    "concerns": ["Added vitamins (B2, D3) may interact with supplements"],
    "tip": "Pair with iron-rich foods to improve absorption."
  },
  "ingredientSummary": {
    "positiveIngredients": ["oats", "tricalcium phosphate"],
    "negativeIngredients": [],
    "unknownIngredients": []
  },
  "regulatoryOverview": {
    "nutriscore": "A",
    "novaGroup": 1,
    "allergens": ["gluten"]
  },
  "environmentImpact": {
    "ecoscore": "B",
    "summary": "Lower carbon footprint than dairy milk."
  },
  "confidenceScore": 0.94,
  "missingData": []
}
```

**Error codes**

| Code | HTTP | Meaning |
|---|---|---|
| `INVALID_REQUEST` | 400 | Missing required fields or `offData.code ≠ barcode` |
| `IMAGE_REQUIRED` | 400 | No valid data source and no image provided |
| `ANALYSIS_LIMIT_EXCEEDED` | 429 | Daily scan limit reached; body includes `resetAt` |

---

### Product Reports

#### `POST /report/product`
Report inaccurate cached product data.

**Request**
```json
{
  "barcode": "5901234123457",
  "reason": "Wrong ingredients listed — this is the full-fat version, not skimmed."
}
```

**Response `200`**
```json
{
  "barcode": "5901234123457",
  "reportCount": 2,
  "threshold": 3,
  "removed": false
}
```

When `reportCount` reaches `threshold`, `"removed": true` is returned and both cache layers are purged.

**Error codes**

| Code | HTTP | Meaning |
|---|---|---|
| `NOT_REPORTABLE` | 400 | Scan has no barcode (image-only) — nothing to report |
| `ALREADY_REPORTED` | 409 | This user already reported this barcode |

---

### Scan History

#### `GET /home/history`
Returns paginated scan history for the authenticated user.

**Query params:** `page` (default 0), `size` (default 20)

**Response `200`**
```json
{
  "content": [ /* array of condensed AnalysisHistory */ ],
  "totalElements": 47,
  "totalPages": 3,
  "page": 0,
  "size": 20
}
```

---

#### `GET /home/history/{historyId}`
Returns full analysis for a single past scan.

---

#### `DELETE /home/history/{historyId}`
Soft-deletes one scan entry.

---

#### `DELETE /home/history`
Bulk soft-delete.

**Request**
```json
{ "historyIds": ["hist_abc", "hist_def"] }
```

---

#### `DELETE /home/history/all`
Clears all scan history for the user.

---

### Profile & Personalization

#### `GET /profile/get`
Returns user profile and current personalization data.

#### `POST /profile/preferences/update`
Updates personalization preferences.

**Request** (example — fields are form-driven)
```json
{
  "diet": ["VEGAN", "GLUTEN_FREE"],
  "allergies": ["NUTS", "SOY"],
  "healthConditions": ["HYPERTENSION"],
  "fitnessGoals": ["WEIGHT_LOSS"]
}
```

---

### Onboarding

#### `GET /onboarding/forms`
Returns available preference form definitions (cached 24 h).

#### `POST /onboarding/submit`
Submits onboarding answers and persists `PersonalizationData`.

#### `GET /onboarding/status`
Returns `{ "completed": true|false }`.

---

### Insights & Feedback

#### `GET /home/insights`
Returns personalized ingredient patterns, allergy alerts, and top ingredients derived from the user's scan history.

#### `POST /feedback`
Submits user feedback on a scan result.

**Request**
```json
{
  "historyId": "hist_xyz789",
  "rating": 4,
  "comment": "Score seems about right but missing fibre info."
}
```

---

## 6. Technology Stack

| Layer | Technology |
|---|---|
| Runtime | Java 17, Spring Boot 4.0 |
| API | Spring MVC (REST), multipart upload |
| Database | MongoDB Atlas (Spring Data MongoDB) |
| Auth | JWT (RS256), Spring Security |
| AI — text | OpenAI GPT / Anthropic Claude / Google Gemini (pluggable) |
| AI — image | OpenAI Vision / Claude Vision / Gemini Vision |
| External data | OpenFoodFacts Open API |
| In-memory cache | Caffeine (daily limits, onboarding forms) |
| Async | Spring `@Async` (hit counters, insights regeneration) |
| Resilience | Spring Retry, Resilience4j circuit breaker |
| Build | Maven, Spring Boot Maven Plugin |
| Logging | Logback, structured log files |

---

## 7. Data Model

### Collections Overview

| Collection | Key | Purpose |
|---|---|---|
| `users` | `userId` (unique) | Accounts, auth state, `PersonalizationData`, `PersonalizedInsights` |
| `analysis_history` | `historyId` (unique) | Per-user scan audit trail |
| `product_data` | `barcode` (unique) | Product metadata cache (Stage 1) |
| `product_analysis` | `barcode` (unique) | User-agnostic analysis cache (Stage 2) |
| `product_reports` | `(userId, barcode)` compound unique | Report audit + threshold counter |
| `onboarding_forms` | `formId` | Form definitions |
| `feedback` | `_id` | User scan feedback |

### Indexes

```
analysis_history:   (userId, isDeleted, capturedAt)  ← primary query pattern
                    (userId, capturedAt)
product_data:       barcode UNIQUE
product_analysis:   barcode UNIQUE
product_reports:    (userId, barcode) UNIQUE COMPOUND
                    barcode            ← threshold count queries
                    userId
```

---

## 8. Resilience & Observability

### Failure Handling

| Failure | Strategy |
|---|---|
| AI provider timeout (>120 s) | `RetryTemplate` with backoff; surface `AnalysisException` after retries |
| OpenFoodFacts slow/down | 1.5 s timeout → fallback to AI image extraction |
| Duplicate barcode write (race) | Catch `DuplicateKeyException` → re-fetch winning document |
| Insights regeneration failure | Circuit breaker (Resilience4j); fail silently — insights update on next scan |
| Daily limit exceeded | 429 with `resetAt` ISO-8601 timestamp |

### Key Observability Signals

| Metric | How to Derive |
|---|---|
| **Cache hit rate** | `count(dataSource=CACHE) / count(all)` in `analysis_history` |
| **AI cost trend** | Cache hit rate × provider pricing per token |
| **Report rate** | `count(product_reports)` grouped by barcode |
| **Low-confidence gate rate** | `count(confidenceScore < 0.6)` — entries returned but not cached |
| **Extraction latency** | `processingTimeMs` in `analysis_history` by `dataSource` |

---

## License

Proprietary — source code not included in this repository.

---

*Backend designed and built by [Vedansh Gupta](https://github.com/vedansh2511).*
