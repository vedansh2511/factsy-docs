# Design Tradeoffs

Seven decisions where there was a real alternative and a real cost to the choice we made. Format: **we chose X over Y because Z. The cost is W.**

---

## 1. Vision LLM over OCR + LLM

**We chose** a vision model for ingredient extraction over an OCR → text → LLM pipeline.

**Because:** OCR on product packaging fails frequently. Labels are curved, fonts are small, print quality varies, and photos are angled. OCR errors cascade — a misread "gluten" becomes a missed allergen, which is a product safety issue, not just a UX bug. A vision model reads the image directly, handling layout and font challenges natively.

**The cost:** Higher per-call inference price. OCR + text LLM would be cheaper because OCR is near-free and the resulting text call is shorter. The price difference is meaningful at scale.

**Why we kept it:** Accuracy is the product. A fast, cheap answer that misses an allergen is worse than no answer. The cost delta is manageable with caching (most products are scanned more than once).

---

## 2. Two AI calls over one end-to-end call

**We chose** to split product extraction and personalization into two separate LLM calls rather than one call that receives image + user profile and returns a score.

**Because:** A single mixed-context call cannot be cached — the user profile is embedded in the prompt, making every scan unique. Two calls allow the product-analysis result to be cached by barcode and reused across all users.

**The cost:** Two round-trips add ~200–400 ms of overhead on a cache miss. On a cache hit, Stage 2 is skipped entirely, so the overhead disappears.

**Why we kept it:** The cache hit economics make this the obvious choice at scale. After 2 scans of any product, every subsequent scan is faster and cheaper with two calls than it ever could be with one.

---

## 3. Client-side image compression over server-side

**We chose** to compress product images on-device (JPEG ≤ 600 KB, 1024 px max) before uploading, rather than accepting a raw image and compressing server-side.

**Because:** Smaller uploads are faster on mobile networks. In India, where most users are on 4G, a 4 MB photo takes meaningfully longer to upload than a 500 KB compressed JPEG. Perceived latency is a product metric.

**The cost:** iOS and Android client code carries compression logic. This is duplication — both platforms independently implement the same constraints. A future change to compression parameters requires releasing app updates on both platforms.

**Why we kept it:** Upload latency affects every single scan. Server-side egress costs and upload reliability on mobile networks make client-side compression the right default at this stage.

---

## 4. Permanent cache with report-based eviction over TTL

**We chose** to cache product analysis permanently and evict only when ≥ 3 distinct users report an inaccuracy, rather than using a time-based TTL.

**Because:** Products don't change. The ingredients in Britannia Good Day biscuits are the same today as they were six months ago. A TTL forces re-extraction at regular intervals whether or not the data is stale — burning AI budget for no quality gain.

**The cost:** Bad cache entries persist until enough users report them. A product that changes formulation (rare, but it happens) will show stale data until 3 users flag it. There is no background refresh.

**Why we kept it:** The expected staleness rate is very low, and user reports are a higher-quality signal than time. A single report from a motivated user is more informative than an arbitrary 30-day TTL.

---

## 5. In-memory daily limit tracking over database aggregation

**We chose** to track per-user daily scan counts in an in-memory Caffeine cache (5-minute TTL) rather than running a MongoDB aggregation on every scan.

**Because:** A MongoDB aggregation (`count where userId=X and date=today`) on the hot scanning path adds ~20–50 ms per request. At 1,000 scans/day per server, that's meaningful throughput overhead.

**The cost:** A user at the daily limit boundary may overshoot by a few scans within the 5-minute cache window. The limit is enforced approximately, not exactly.

**Why we kept it:** A small overshoot at a boundary is not a billing problem — the daily limit is a product guard rail, not a monetization hard cap. The throughput benefit is real and continuous. Resolvable with a Redis atomic counter if the limit becomes revenue-critical.

---

## 6. Single-provider AI at runtime over fan-out or fallback chain

**We chose** to configure one active AI provider at a time (OpenAI, Claude, or Gemini, set via config) rather than fanning out to multiple providers or maintaining a fallback chain.

**Because:** Multiple providers in flight means multiple costs per call. A fallback chain means non-deterministic behavior — the same product might be analysed by GPT on one day and Gemini on another, potentially producing different scores for the same cache key.

**The cost:** If the active provider has an outage, the scan endpoint is down. There is no automatic failover.

**Why we kept it:** Provider outages are rare, short, and publicly tracked. The complexity of multi-provider routing with consistent output guarantees is significant. The provider abstraction (`AiTextProvider` / `AiImageProvider` interfaces + factory) means switching providers is a one-line config change — fast manual failover is an acceptable substitute for automatic failover at current scale.

---

## 7. Async persistence of non-critical side-effects over synchronous writes

**We chose** to write hit-count increments (`hitCount`, `extractionCount`) and regenerate personalized insights asynchronously (fire-and-forget `@Async`) rather than blocking the response path.

**Because:** The response the user cares about is their scan result. Updating a usage counter and recalculating an insights summary should not add latency to that response.

**The cost:** Occasional lost increments during process restarts. If the server restarts between a scan and its async write, the hit count is not updated. Hit counts and insights are observability metrics, not billing data — losing a few is acceptable.

**Why we kept it:** The p99 latency benefit is measurable. Users on slow connections especially benefit from not waiting for background writes. The data loss risk is bounded to in-flight requests at restart time, which is a very small window.
