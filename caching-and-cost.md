# Caching and Cost

## The core idea

Product analysis is expensive because it is AI-driven. But most of that expense is *repeatable* — if 500 users scan Amul Taaza milk, the ingredient breakdown, Nutriscore, and environmental impact are identical for all 500. Only the personalized score differs per user.

The caching strategy exploits this: separate the repeatable part (product analysis) from the user-specific part (personalization), and cache only the repeatable part. The cache key is the **barcode** — a globally unique, externally assigned identifier that requires no hashing and has zero collision risk.

---

## Two cache layers

```
Layer 1: product_data  (MongoDB collection)
─────────────────────────────────────────────────────────
barcode (unique index)  →  ProductData document

Stores: productName, brand, ingredients list, nutritional
        info, certifications, dataQuality, dataSource,
        extractionCount

Purpose: avoid re-running OFF API calls or vision-model
         extraction for known products

TTL: none (permanent, user-report-based eviction)
─────────────────────────────────────────────────────────

Layer 2: product_analysis  (MongoDB collection)
─────────────────────────────────────────────────────────
barcode (unique index)  →  ProductAnalysis document

Stores: analysisJson (serialized AnalysisResponse —
        scores, ingredient breakdown, regulatory, env),
        hitCount, createdAt

Purpose: avoid re-running the user-agnostic text LLM call

TTL: none (permanent, user-report-based eviction)
─────────────────────────────────────────────────────────
```

A scan that hits Layer 2 skips both the OFF lookup and the analysis AI call. It pays only for one personalization call.

---

## Why barcode, not SHA-256 of normalized ingredients

The alternative — hashing the normalized ingredient text extracted in Stage 1 to produce a content-addressed cache key — is architecturally cleaner for image-only scans (where no barcode exists). It would allow two different photos of the same product to share a cache entry.

We chose barcode-first for four reasons:

1. **Barcode is available before extraction.** The client reads the barcode before calling the API. We can check the cache before any AI call fires. A hash-based key requires running extraction first, then checking the cache — which defeats the purpose for the expensive case.
2. **Normalization is ambiguous.** Hashing normalized ingredients requires defining "normalized." Should `"Water, Oats (10%)"` and `"Oats (10%), Water"` produce the same hash? Probably yes — but writing that normalization function correctly for hundreds of product categories is a significant engineering investment.
3. **Barcode is collision-free by construction.** GS1 barcodes are globally unique per product variant. SHA-256 of ingredient text can collide in theory, and more practically, can produce false positives if two products have similar ingredient text.
4. **Image-only scans are a minority.** Most users scan barcodes. The complexity of a content-addressed image cache is not worth it for the minority path. Documented in [ai-pipeline.md](ai-pipeline.md) as a v2 improvement.

---

## Cache write policy

Not every extraction is cached. Three conditions must all be true:

| Condition | Why |
|---|---|
| Barcode is present | No stable key without it |
| `dataQuality ≥ PARTIAL` | INSUFFICIENT quality scans should not persist |
| `confidenceScore ≥ 0.6` | Low-confidence extractions should not poison the cache |

If any condition fails, the result is returned to the user but not written. The next scan re-runs extraction.

---

## Cache invalidation — user-driven reports

There is no TTL. Cache entries are permanent until a user reports the product as inaccurate.

```
User taps "Report inaccurate data" in app
        │
        ▼
POST /report/product  { barcode, reason }
        │
        ▼
product_reports collection
unique index: (userId, barcode)   ← one report per user per product
        │
        ▼
countByBarcode(barcode) ≥ 3?
  YES  → DELETE product_data entry
         DELETE product_analysis entry
         next scan: full re-extraction
  NO   → return { reportCount, threshold: 3, removed: false }
```

**Why 3?** A threshold of 1 means one user (or a bad actor) can force re-extraction of any product at will. A threshold of 3 from distinct users is enough signal to indicate a genuine data quality problem while making mass abuse impractical. The number is configurable.

**Why no TTL?** Products don't change often. A product cached today will have the same ingredients in six months. Forced re-extraction via TTL would burn AI budget for no quality gain. User reports are a more accurate signal than time.

---

## Race condition: two users, same new product, simultaneous scans

Both users miss the cache. Both hit Stage 1. Both write `ProductData` to MongoDB. The `barcode` unique index causes one write to throw `DuplicateKeyException`. The service catches this exception and re-fetches the winning document — one extra read query, no data loss, no error surfaced to the user. This is safe because both writes would produce identical content (same barcode, same OFF/extraction data).

---

## Cost math

**Inputs (approximate, GPT-5.4-mini, `reasoning_effort=low`):**

| Call | Input tokens | Output tokens | Cost per call |
|---|---|---|---|
| Stage 1: vision extraction | ~800 + image | ~600 | ~$0.0025 |
| Stage 2: text analysis | ~1,800 | ~800 | ~$0.0008 |
| Stage 3: personalization | ~900 | ~300 | ~$0.0003 |

**Per-scan cost by path:**

| Path | Calls | Approx. cost (USD) |
|---|---|---|
| Full image extraction (no cache) | 3 | ~$0.0036 |
| OFF data + analysis (no cache) | 2 | ~$0.0011 |
| Both caches hit | 1 (personalization only) | ~$0.0003 |
| **Cache hit savings** | — | **~92% vs full path** |

**Break-even:** 2 scans of the same product across all users. From the third scan onward, every scan pays only ~$0.0003.

**At scale (10,000 scans/day, 70% cache hit rate):**

| Scenario | Daily cost |
|---|---|
| No caching (all full path) | ~$36 |
| With caching (70% hit rate) | ~$12.5 |
| **Saving** | **~$23.5/day** |

The cache hit rate improves over time as the product catalog fills. A product scanned once is cached; the 10th, 100th, and 1,000th scan of the same product all pay only for personalization.

---

## Observability

| Metric | Derivation |
|---|---|
| Cache hit rate | `count(dataSource=CACHE) / count(all)` in `analysis_history` |
| Cost trend | cache_hit_rate × personalization_cost + (1 − cache_hit_rate) × full_cost |
| Report rate | `count(product_reports)` grouped by barcode — spikes indicate bad cache entries |
| Low-confidence gate rate | `count(confidenceScore < 0.6)` — extraction quality signal |
| Hit count per product | `product_analysis.hitCount` — identifies high-traffic products |
