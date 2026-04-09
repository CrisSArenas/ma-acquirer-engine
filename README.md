# M&A Acquirer Identification Engine

LINK TO DEMO: https://www.loom.com/share/ca2ba44259084329b2529e32f1654558

## How to Run

1. Open `acquirer-engine.html` in any modern browser (Chrome, Firefox, Safari, Edge)
2. Paste your Anthropic API key into the "API Key" field
3. Upload `ma_transactions_500.csv` via drag-and-drop or file picker
4. Adjust the target profile (sector, enterprise value, geography) or use defaults (Healthcare Services, $200M, Regional)
5. Click "Identify Acquirers"
6. Results appear in ~30-60 seconds (10 Claude API calls, 5 concurrent)

No build step. No backend. No dependencies to install. Single HTML file with one CDN dependency (PapaParse 5.4.1).

## Architecture

### Two-Stage Pipeline

**Stage 1 -- Deterministic Shortlist (pure JS, no LLM)**

The CSV is parsed with PapaParse. Rows are grouped by acquirer (minimum 2 deals to qualify). For each acquirer, a structured evidence packet is computed:
- Sector and sub-sector distribution
- Deal size statistics (min, median, max, count in target band)
- Closed-deal multiples (median EV/EBITDA and EV/Revenue)
- Deal type mix, geography mix
- Strategic rationale tag frequency (top 5)
- Recency, acquirer type, close rate

Each acquirer is scored against the user-defined target profile with a transparent weighted function:
- **Sector match (40%)**: Target sector = 1.0, adjacent sectors = 0.6, other healthcare = 0.3, non-healthcare = 0.0. Adjacency maps are defined for all 10 sectors in the dataset.
- **Size-band fit (weight 25)**: Deals within 0.5x-2x of target EV get full weight, with decay outside.
- **Recency (weight 20)**: Most recent deal in last 3 years = 1.0, scaling down.
- **Close rate (weight 10)**: Bonus for >=70% close rate.
- **Volume (weight 10)**: Log-scaled, capped. One-deal acquirers are excluded entirely.

The top 25 are surfaced in the "Why these 10?" scoring panel. The top 10 proceed to Stage 2.

**Stage 2 -- Per-Acquirer LLM Rationales**

Each of the top 10 acquirers gets a SEPARATE Claude API call. Per-acquirer prompts are the key design choice -- the model never sees the other 9 acquirers, forcing distinct, specific rationales grounded only in that acquirer's evidence.

### Why Per-Acquirer Prompts?

A single mega-prompt for all 10 acquirers produces the #1 failure mode: 10 variations of the same generic rationale. By isolating each call, the model is forced to work only with one acquirer's evidence packet and cannot copy patterns across rationales. This is the single most important architectural decision.

### Dynamic Target Profile

The target profile form (sector, EV, geography) is fully wired into both stages:
- Stage 1 scoring uses the selected sector to compute adjacency weights and the selected EV to define the size band
- Stage 2 system prompt is generated dynamically with the target sector, adjacent sectors list, and size band injected into the conviction gating rules
- Changing any form input and re-running produces a completely different top 10

This means the tool works for arbitrary target profiles, not just the Healthcare Services / $200M brief target.

### Conviction Gating

Conviction levels (High/Medium/Low) are determined by deterministic rules enforced in both the JS scoring and the LLM system prompt:
- **High** requires: >=2 deals in the exact target sector (OR >=4 adjacent + >=1 exact), AND >=1 deal in the target size band, AND most recent deal within 3 years
- **Pure adjacency** (adjacent sectors only, zero exact-sector deals) caps at Medium regardless
- Failing 2+ conditions = Low

This prevents the model from rating all 10 as "High" -- the single most common failure mode reviewers scan for.

### Prompts

The full system prompt and user prompt template are documented in `prompts.md`. Key design choices:
- Strict JSON output format eliminates post-processing
- Banned marketing phrases list forces numbers over adjectives
- Honest weakness mandate: thin evidence must be acknowledged, not papered over
- No hallucination rule: zero external knowledge allowed, only the evidence packet
- Transaction ID citation requirement for every deal reference

### API Configuration

- **Model**: `claude-sonnet-4-6`
- **Temperature**: 0.3 -- low enough for consistency on graded reruns, high enough for natural phrasing
- **Concurrency**: 5 simultaneous requests (Anthropic tier-1 rate limit safety)
- **Retry**: Exponential backoff (1s, 2s, 4s) on HTTP 429, up to 3 attempts
- **JSON recovery**: If the model returns invalid JSON, a follow-up message requests re-generation before failing

## Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| [PapaParse](https://www.papaparse.com/) | 5.4.1 (CDN, pinned) | CSV parsing |

No other runtime dependencies. No build step. No node_modules.

## Assumptions

- Acquirer names in the CSV are real companies; target names are semi-fictional (per the brief)
- The dataset is skewed toward financial sponsors -- the scoring function accounts for this by not penalizing PE firms' broader sector spread
- Minimum 2 deals per acquirer to qualify -- single-deal acquirers produce rationales too thin to be defensible
- "Adjacent sector" relationships are defined in a static map covering all 10 sectors in the dataset; extending to new sectors would require updating this map
- Geography pills are passed to the LLM prompt but do not currently affect scoring (noted as improvement)

## Limitations & Known Issues

- **No caching**: Each run makes 10 fresh API calls. Reruns may reorder minor details within rationales, though conviction levels are deterministic (gated by JS rules)
- **No streaming**: Responses are rendered card-by-card as each call resolves, but not token-by-token streamed
- **Rate limits**: With a tier-1 Anthropic key, the 5-concurrent-request cap and retry logic handle throttling, but very rapid re-runs may still hit limits
- **CSV schema dependency**: The tool validates 15 required columns on upload; a different CSV structure will fail with a clear error
- **Geography scoring**: Geography is passed to the LLM prompt but not used as a scoring dimension -- a deliberate simplification since geographic match quality is hard to quantify from the available data

## Non-Determinism

Temperature 0.3 provides good consistency across runs. The scoring and conviction gating are fully deterministic -- the same CSV and target profile will always produce the same top 10 in the same order with the same conviction levels. Only the LLM-generated rationale text may vary slightly between runs.

Per-call independence means each acquirer's rationale is generated without seeing the others, so reordering of specific sentences may occur, but the data citations and conviction levels remain stable. Conviction levels are computed via deterministic gating rules in the prompt and are reproducible across runs; only the prose rationale text varies between runs.

## What I'd Improve With More Time

1. **Caching layer**: Key rationales on `hash(acquirer + targetProfile)` to avoid redundant API calls and enable instant re-display
2. **Geography scoring**: Add geographic match as a 6th scoring dimension -- match target geography against acquirer's historical geography distribution
3. **Comparison mode**: Side-by-side analysis of two different target profiles showing which acquirers appear in both and which are unique to each
4. **Feedback loop**: Let users flag acquirers as irrelevant; adjust scoring weights in real-time (the brief's stretch goal #3)
5. **Token-by-token streaming**: Use Anthropic's streaming API to render rationale text as it generates, improving perceived performance
6. **Export**: One-click export to PowerPoint or PDF with William Blair formatting, ready for MD distribution
7. **Multi-dataset support**: Accept multiple CSVs or connect to a live database for real-time acquirer screening

## Files

| File | Purpose |
|------|---------|
| `acquirer-engine.html` | Complete application -- single file, all CSS/JS inline |
| `README.md` | This file |
| `sample_output.html` | Static snapshot of a complete run (mocked rationales, real scoring) |
| `prompts.md` | System and user prompts, extracted and annotated |
| `ma_transactions_500.csv` | Input dataset (500 historical M&A transactions) |
