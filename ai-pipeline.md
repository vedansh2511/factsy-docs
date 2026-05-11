# AI Pipeline

## Why two stages instead of one end-to-end LLM call

A single call — "here's the image and the user profile, give me a score" — has three problems:

1. **Not cacheable.** The user profile is embedded in the prompt, so two users scanning the same product produce different inputs and different outputs. You pay for a full LLM call on every scan, forever.
2. **Not auditable.** You can't inspect the intermediate product representation to debug a wrong score. Was the score wrong because the LLM misread the ingredients, or because it scored them incorrectly for this user's diet? You can't tell.
3. **Not reproducible.** Mixed-context prompts (image + profile + scoring rules) are harder to pin to `temperature=0`, because the personalization dimension wants to be slightly creative ("here's a tip for you") while the extraction dimension absolutely does not.

The two-stage split solves all three: Stage 1 output is user-agnostic (cacheable, auditable, reproducible). Stage 2 is always a fresh, cheap text call on a clean input.

---

## Stage 1 — Product Data Extraction

### Vision model choice

The image analysis path uses a vision LLM (OpenAI Vision / Claude Vision / Gemini Vision, selected by config). The choice of vision LLM over OCR + LLM was deliberate: OCR on ingredient labels fails frequently due to curved packaging, small fonts, and photo angles. OCR errors cascade — a misread ingredient changes the downstream score. A vision model reads the image directly, handling layout and font challenges natively.

### Temperature = 0

Stage 1 runs at `temperature=0`. Ingredient extraction is not creative — there is exactly one correct answer. Deterministic outputs mean two calls on the same product will produce the same ingredient list, which is a hard requirement for caching to be safe.

### Structured output schema

The vision prompt requests a strict JSON schema:

```
{
  "productName": string,
  "brand": string,
  "category": string,
  "size": string,
  "rawIngredientsText": string,
  "ingredientsList": [string],
  "nutritionalInfo": { [key]: string },
  "certifications": [string],
  "claimedBenefits": [string],
  "confidenceScore": float (0–1),
  "missingFields": [string]
}
```

The system prompt instructs the model to return exactly this schema and nothing else. No prose, no explanation, no markdown fences unless the model is being corrected.

### Image preprocessing (client-side)

The mobile client compresses images before upload:
- **Target:** JPEG, ≤ 600 KB
- **Max dimension:** 1024 px on the long edge
- **Format:** JPEG (not PNG) — smaller payload, no meaningful quality loss for label text

This runs client-side, not server-side, for two reasons: it reduces upload time on 4G (especially relevant in India), and it keeps server egress costs down. The tradeoff is that iOS code carries compression logic; see [tradeoffs.md](tradeoffs.md).

### Confidence gate

After Stage 1, the service checks `confidenceScore`. If it is below 0.6:
- The result is returned to the user as-is
- The result is **not** persisted to the product cache
- The next scan of the same product re-runs extraction

This prevents a blurry-photo extraction from poisoning the cache for every future user of that product.

### Non-barcode path (image-only)

When no barcode is present, Stage 1 output is **never cached** — there is no stable key. The user gets a full fresh extraction and personalization on every scan. This is a deliberate tradeoff: the complexity of a content-addressed image cache (SHA-256 of normalized pixel data, or SHA-256 of normalized ingredient text) is not worth it for the minority of image-only scans.

---

## Stage 2 — User-Agnostic Analysis

Stage 2 takes the `ProductData` entity from Stage 1 (or from cache) and runs a text LLM call to produce:

- **Overall score** (0–100) with category (EXCELLENT / GOOD / MODERATE / POOR)
- **Ingredient summary** — positive, negative, unknown ingredients with brief explanations
- **Regulatory overview** — Nutriscore, NOVA group, allergen flags
- **Environmental impact** — Ecoscore, carbon summary

### Prompt engineering decisions

**System prompt vs user prompt split.** The system prompt carries the scoring rubric and output schema. The user prompt carries only the product data. This split means the system prompt is cacheable at the provider level (Anthropic prompt caching, OpenAI system message caching) — a cost win on high-volume repeat calls.

**No few-shot examples in production.** Few-shot examples in the user prompt increase input tokens on every call. Since output format is enforced by the schema instruction in the system prompt, few-shot is not needed for formatting. It was tested and removed.

**No streaming in Stage 2.** The Stage 2 response is short (~800 output tokens) and must be fully parsed before Stage 3 can start. Streaming would complicate the pipeline with no UX benefit.

**Token budget.** Typical call: ~1,800 input tokens, ~800 output tokens (GPT-5.4-mini, `reasoning_effort=low`).

---

## Stage 3 — Personalization

Stage 3 is a text-only call. Input:
- Condensed product summary from Stage 2 output
- User's `PersonalizationData`: diet labels, allergens, health conditions, fitness goals

Output:
```
{
  "score": int (0–100),
  "category": "SUITABLE | CAUTION | AVOID",
  "insight": string (1–2 sentences),
  "concerns": [string],
  "tip": string
}
```

**Temperature** is slightly above 0 here (0.3) to allow natural variation in the `insight` and `tip` fields — users scanning the same product multiple times should not see identical text.

**Token budget.** ~900 input tokens, ~300 output tokens.

---

## Prompt engineering decisions (cross-stage)

| Decision | Rationale |
|---|---|
| JSON schema in system prompt, not user prompt | System prompt is stable across calls → provider-level cache hit |
| `temperature=0` for extraction, `0.3` for personalization | Extraction is factual; personalization allows natural language variation |
| No chain-of-thought / reasoning in output | Adds tokens, not needed — scoring is rule-driven, not reasoned |
| No few-shot examples | Schema enforcement via system prompt is sufficient; examples doubled input tokens |
| `reasoning_effort=low` (OpenAI o-series) | Ingredient scoring does not require deep reasoning; cuts latency ~40% |

---

## Failure modes and handling

| Failure | Detection | Handling |
|---|---|---|
| Malformed JSON from model | `JsonParseException` on response parse | Spring Retry (2 retries with backoff) → surface `AnalysisException` to client |
| Model refuses to answer | Response is prose, not JSON | Same retry path; after retries exhausted, return `confidenceScore=0`, full `missingFields` |
| Partial extraction (some fields null) | `missingFields[]` non-empty in response | Return to user with `missingData` populated; cache only if `dataQuality ≥ PARTIAL` |
| Unknown ingredient | Not in model's knowledge | Returned in `unknownIngredients[]`; does not fail the call |
| Provider timeout (>120 s) | `ReadTimeoutException` | Circuit breaker (Resilience4j); fallback to `503` with retry-after header |
| Image unreadable | `confidenceScore < 0.2` | Return `IMAGE_QUALITY_LOW` error code; prompt user to retake |

---

## What I would do differently in v2

**Structured outputs with guaranteed schema.** OpenAI's `response_format: json_schema` and Anthropic's tool-use mode enforce JSON structure at the model level, eliminating the retry-on-malformed-JSON path entirely. This wasn't available or stable when Stage 1 was designed.

**Streaming Stage 3 to the client.** The personalization response (insight, tip) could stream to the mobile client while Stage 2 is still being processed, cutting perceived latency significantly. The mobile client would need to handle partial state rendering — doable but adds complexity.

**SHA-256 content-addressed cache for image-only scans.** Hash the normalized ingredient text extracted in Stage 1. Two different photos of the same product produce the same ingredient list → same hash → same cached analysis. Requires a high-confidence threshold before writing to avoid poisoning the cache with bad extractions. Currently deprioritized because image-only scans are a minority and the implementation complexity is non-trivial.

**Provider-level prompt caching.** Anthropic's prompt caching and OpenAI's cached messages reduce cost by ~90% on the system-prompt portion of repeated calls. Worth implementing for Stage 2, where the system prompt (scoring rubric) is identical across all calls.
