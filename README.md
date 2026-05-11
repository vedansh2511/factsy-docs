# Factsy — Backend System Design

**Factsy** is a live consumer app that scans product barcodes and images, then delivers a personalized health, ingredient, and sustainability analysis in under two seconds on a cache hit.

[![App Store](https://img.shields.io/badge/App%20Store-iOS-black?logo=apple)](https://apps.apple.com/in/app/factsy-ingredient-scanner-ai/id6758789163)
[![Play Store](https://img.shields.io/badge/Play%20Store-Android-green?logo=google-play)](https://play.google.com/store/apps/details?id=com.whybex.factsy)
[![Website](https://img.shields.io/badge/Website-factsy.app-blue)](https://factsy.app/)
[![Stack](https://img.shields.io/badge/stack-Spring%20Boot%204%20%2B%20MongoDB-brightgreen)](architecture.md)
[![AI](https://img.shields.io/badge/AI-OpenAI%20%7C%20Claude%20%7C%20Gemini-blueviolet)](ai-pipeline.md)

> **Live on both stores.** Real users, real scans, real cost pressure — which is why caching and pipeline design matter.

---

## The headline decision

Most AI product-scan apps send image + user profile to one LLM call and hope for the best. Factsy splits that into two stages:

1. **Product extraction** — vision model extracts ingredients and nutrition from image or barcode. Result is user-agnostic and cached forever by barcode.
2. **Personalization** — a cheap text call scores the product against *this user's* diet, allergies, and health conditions. Always fresh, never cached.

**Effect:** after 2 scans of the same product across all users, every subsequent scan pays only for personalization — roughly 10–15% of the original cost. The product data is already there.

---

## Two-stage pipeline (overview)

```
Mobile client
     │  POST /capture/analysis
     │  ├─ barcode (optional)
     │  ├─ offData (optional – client-side OpenFoodFacts payload)
     │  └─ image   (optional – JPEG/PNG ≤ 10 MB)
     ▼
┌─────────────────────────────────────────────────────┐
│  STAGE 1 — PRODUCT DATA RESOLUTION                  │
│                                                     │
│  barcode present?                                   │
│  ├─ YES → check product_data cache (MongoDB)        │
│  │         ├─ HIT  → skip extraction entirely       │
│  │         └─ MISS → offData mapping (no AI)        │
│  │                   OR server-side OFF lookup      │
│  │                   OR vision LLM extraction       │
│  └─ NO  → vision LLM extraction (image required)   │
│                                                     │
│  Result: ProductData entity (deterministic schema)  │
└─────────────────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────────────────┐
│  STAGE 2 — USER-AGNOSTIC ANALYSIS                   │
│                                                     │
│  check product_analysis cache (keyed by barcode)    │
│  ├─ HIT  → skip AI call entirely                    │
│  └─ MISS → text LLM: score + ingredient breakdown   │
│             + regulatory + environment impact       │
│             persist result to cache                 │
└─────────────────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────────────────┐
│  STAGE 3 — PERSONALIZATION  (always fresh)          │
│                                                     │
│  text LLM: score against user's diet/allergies/     │
│            health conditions                        │
└─────────────────────────────────────────────────────┘
     │
     ▼
  ApiResponse  ←  merged result + async history write
```

Full request-flow walkthrough → [architecture.md](architecture.md)  
AI stage internals → [ai-pipeline.md](ai-pipeline.md)  
Caching design and cost math → [caching-and-cost.md](caching-and-cost.md)  
Design tradeoffs → [tradeoffs.md](tradeoffs.md)

---

## API at a glance

| Method | Path | What it does |
|---|---|---|
| `POST` | `/auth/anonymous` | Guest session (deviceId + platform) |
| `POST` | `/auth/login` | Email/password auth |
| `POST` | `/capture/analysis` | **Core scan endpoint** — multipart: barcode/offData/image |
| `POST` | `/report/product` | Flag inaccurate cached product data |
| `GET` | `/home/history` | Paginated scan history |
| `GET` | `/home/insights` | Personalized ingredient pattern summary |
| `POST` | `/onboarding/submit` | Save diet / allergy / condition preferences |

All responses: `{ success, data, errorCode, errorMessage, timestamp }`

---

## Stack

| Layer | Choice |
|---|---|
| Runtime | Java 17, Spring Boot 4.0 |
| Database | MongoDB Atlas (Spring Data) |
| Auth | JWT, Spring Security |
| AI — vision | OpenAI Vision / Claude Vision / Gemini Vision (pluggable) |
| AI — text | GPT / Claude / Gemini (same abstraction, config-driven) |
| External data | OpenFoodFacts API |
| In-memory cache | Caffeine (daily limits, form definitions) |
| Resilience | Spring Retry, Resilience4j circuit breaker |

---

## Repository contents

| File | What's in it |
|---|---|
| [architecture.md](architecture.md) | System diagram + full request-flow walkthrough |
| [ai-pipeline.md](ai-pipeline.md) | Two-stage AI design, prompt engineering, failure modes |
| [caching-and-cost.md](caching-and-cost.md) | Barcode-keyed cache design, cost-per-scan math |
| [tradeoffs.md](tradeoffs.md) | 7 explicit design decisions with tradeoff rationale |

---

*Designed and built by [Vedansh Gupta](https://github.com/vedansh2511) · [factsy.app](https://factsy.app/)*
