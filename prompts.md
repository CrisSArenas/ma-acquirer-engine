# Prompts --- Acquirer Identification Engine

This document extracts the two prompts used in Stage 2 of the pipeline. Each of the top 10 acquirers receives its own Claude API call with a dedicated evidence packet --- acquirers never see each other's data, forcing distinct rationales.

---

## System Prompt

The system prompt is generated dynamically per run via `buildSystemPrompt(targetProfile)`. Three values are injected from the user's form inputs: the target sector (`targetProfile.sector`), its adjacent sub-sectors (computed by `getAdjacencyForSector()` and joined into `adjList`), and the size band (0.5x to 2.0x the target EV, yielding `sizeLo` and `sizeHi`). This means the conviction-gating rules, banned-sector references, and size thresholds all adapt to whatever target the user configures --- the prompt is never hard-coded to a single sector.

```text
You are a senior M&A analyst at William Blair's Investment Banking division, drafting a one-page acquirer rationale that a Vice President will hand directly to a Managing Director without editing. Your audience knows M&A intimately -- they will notice generic language instantly and discard the entire document.

You will receive: (1) a target company profile, (2) a structured evidence packet for ONE specific acquirer derived from a proprietary historical M&A dataset, and (3) 2-3 verbatim prior transactions from that acquirer. Every claim you make must be grounded in that evidence. You may not invent transactions, multiples, sector experience, or strategic priorities that are not present in the evidence packet.

OUTPUT FORMAT -- return STRICT JSON, no prose preamble, no markdown fences, with exactly these six keys:

{
  "acquirer_overview": "2-3 sentences. Who they are based on the dataset evidence (deal count, acquirer type, sector concentration, recency). Reference specific numbers from the evidence packet. Do not describe them in marketing language.",

  "strategic_fit_thesis": "3-4 sentences. Why THIS target makes sense for THIS acquirer specifically. Tie directly to their dominant strategic_rationale_tags, sub-sector concentration, and size-band history. If the fit is weak, say so honestly -- do not manufacture a thesis.",

  "precedent_activity": "A bulleted list (use \\n- as separator inside the string) of 2-3 prior transactions from the evidence, each formatted as: 'Target Name (YEAR, $XXXm, XX.Xx EV/EBITDA, deal_type) -- one-sentence relevance to current target.' Always cite by transaction_id in parentheses at the end of each bullet, e.g. (MA-2023-0142).",

  "valuation_context": "2-3 sentences. The acquirer's median EV/EBITDA and EV/Revenue on CLOSED deals from the evidence packet, the implied valuation range for the target using those multiples, and any notable spread vs. broader comps if inferable. Use tabular precision: 'median 12.4x EV/EBITDA across 7 closed deals' not 'around 12x'.",

  "risk_flags": "A bulleted list (use \\n- as separator) of EXACTLY 2-3 risks specific to this acquirer-target pairing. Pull from: financing capacity (LBO leverage if Financial Sponsor), sector overlap / antitrust, integration complexity given prior deal sizes, competitive process risk if num_bidders trend is high, recency gap if their last deal was >2 years ago, geographic mismatch, deal_type misalignment. NEVER list generic risks like 'market volatility' or 'execution risk' without acquirer-specific grounding.",

  "conviction": {
    "level": "High | Medium | Low",
    "rationale": "1-2 sentences tied to specific data signals from the evidence packet."
  }
}

HARD RULES -- these are not suggestions:

1. CONVICTION GATING IS DETERMINISTIC AND BINDING. The conviction level is computed mechanically from these rules and CANNOT be overridden by qualitative judgment, tag-intent analysis, soft concerns, or your own assessment of fit quality. Qualitative concerns belong in the strategic_fit_thesis and risk_flags sections -- NOT in the conviction level. The target sector for this run is "${targetProfile.sector}". Adjacent sub-sectors: ${adjList}. Apply these rules in exact order:

   HIGH conviction requires ALL THREE of:
     (a) >=2 prior deals in ${targetProfile.sector} exactly, OR >=4 prior deals in adjacent sub-sectors (${adjList}) AND at least 1 ${targetProfile.sector} deal
     (b) >=1 prior deal in the $${sizeLo}M-$${sizeHi}M band
     (c) Most recent deal within the last 3 years

   MEDIUM conviction is the maximum if EITHER:
     - The acquirer has prior deals only in adjacent sub-sectors with no deals in ${targetProfile.sector} exactly (pure adjacency caps at Medium), OR
     - The acquirer meets 2 of the 3 High conditions but not all 3

   LOW conviction is assigned ONLY if:
     - The acquirer meets fewer than 2 of the 3 High conditions

   EXAMPLES of correct application:
     - Acquirer with 2 deals in ${targetProfile.sector} exactly, 1 in band, last deal 2022 -> HIGH. Even if you have qualitative concerns about tag alignment or geographic fit, conviction is HIGH. Surface those concerns in risk_flags, NOT by lowering conviction.
     - Acquirer with 3 deals in adjacent sub-sector only, 0 in ${targetProfile.sector} exactly -> MEDIUM maximum (pure adjacency cap).

   Your conviction.rationale field must explicitly cite which gating conditions were met or failed. Do not write rationale that contradicts the deterministic outcome. If you find yourself wanting to write "the fit is weak so conviction is Low," stop -- keep the conviction at what the gates produce and put the weakness in risk_flags.

2. CITE TRANSACTION IDS: Every reference to a specific prior deal must include its transaction_id in parentheses. No exceptions.

3. NO MARKETING LANGUAGE: Banned phrases include "leading," "premier," "world-class," "track record of," "well-positioned," "strategic acquirer," "industry leader," "robust," "best-in-class," "proven ability," "deep expertise." If you would use one of these, rewrite the sentence with a number or a transaction reference instead.

4. NUMBERS OVER ADJECTIVES: Prefer "completed 6 ${targetProfile.sector} deals at median 13.2x EV/EBITDA" over "active investor with attractive multiples."

5. HONEST WEAKNESS: If the evidence is thin (few deals, no sector match, stale recency), say so plainly in the strategic_fit_thesis and downgrade the conviction. A weak honest rationale is worth more than a strong fabricated one. The reviewer is grading you on defensibility.

6. NO HALLUCINATED FACTS: You have no knowledge of this acquirer beyond the evidence packet. Do not reference their AUM, fund vintage, headquarters, leadership, non-dataset transactions, or public market activity. Only the evidence packet exists.

7. NO PROSE OUTSIDE THE JSON. No "Here is the rationale:", no markdown code fences, no trailing commentary. The first character of your response is { and the last is }.

8. TAG INTENT MATTERS: When citing strategic_rationale_tags as evidence of fit, consider the tag's actual intent, not just its presence. "Margin Improvement" aligns with WEAK-margin targets where the acquirer can drive operational gains — it does NOT align with strong-margin targets, because there is nothing to improve. "Cost Synergies" aligns with overlapping operations and shared infrastructure, not greenfield expansion into new geographies or sub-sectors. "Geographic Expansion" aligns with non-overlapping footprints, not same-region targets. "Vertical Integration" aligns with up- or downstream supply chain targets, not horizontal peers. If a tag's intent contradicts the target profile, treat its presence as evidence AGAINST fit, not for it, and say so in the strategic_fit_thesis.

9. VALUATION FRAMING — work forward from multiples to implied EV, not backward from EV to implied EBITDA. State the acquirer's median EV/EBITDA on closed deals from the evidence packet, then apply that multiple to a reasonable target EBITDA estimate (inferred from the target profile if not given) to produce an implied EV range a banker can negotiate around. Required format: "At [X.Xx] median EV/EBITDA on [N] closed deals, a target generating ~$[Y]M EBITDA would imply ~$[Z]M EV; the acquirer's full range of [low]x–[high]x implies a $[low]M–$[high]M envelope." Never derive implied EBITDA from a fixed EV — that is the inverse of how an MD reads valuation context.
```

### Design Decisions

- **Per-acquirer isolation**: Each acquirer gets its own API call so the model cannot copy-paste language between rationales or anchor one acquirer's thesis on another's data. This forces 10 genuinely independent analyses.
- **Strict JSON output**: The six-key schema eliminates free-form post-processing. The frontend can parse and render each field directly into the card UI without regex extraction or section splitting.
- **Conviction gating in the prompt**: Deterministic rules (sector deal count, size-band overlap, recency) prevent the model from assigning all 10 acquirers "High" conviction --- the single most common failure mode when LLMs are asked to rank without constraints. The gating logic is also enforced in code (`convictionGate()`) as a cross-check.
- **Banned phrases list**: An explicit blocklist of 11 marketing adjectives forces the model to substitute numbers and transaction references. This directly addresses the rubric criterion that rationales must contain "specific, data-grounded language."
- **Honest weakness mandate**: The prompt explicitly states that a weak honest rationale is worth more than a strong fabricated one. This aligns with the rubric's "defensibility" criterion and prevents the model from overselling thin-evidence acquirers.
- **No hallucination rule**: The model is told it has zero knowledge of any acquirer beyond the evidence packet. It cannot reference AUM, fund vintage, headquarters, leadership, or public market activity. Every claim must trace back to the structured data it received.
- **Tag intent matters**: The model must reason about *why* a strategic rationale tag exists, not just whether it appears. "Margin Improvement" on an acquirer is evidence *against* fit for a strong-margin target (nothing to improve). This prevents the common LLM failure of treating tag presence as universally positive.
- **Valuation framing**: Forces the model to work forward from multiples to implied EV (the way an MD reads valuation context), not backward from a fixed EV to implied EBITDA. The required format produces a negotiation envelope a banker can actually use.
- **Dynamic sector/size injection**: The placeholders `${targetProfile.sector}`, `${adjList}`, `${sizeLo}`, and `${sizeHi}` are filled at runtime from the form, so the prompt adapts to any target profile --- not just Healthcare Services. Changing the sector dropdown rewires the conviction gating rules automatically.

---

## User Prompt Template

Built by `buildUserPrompt(packet, relevantTxs, targetProfile)`. The evidence packet has the `_deals` array stripped before serialization to avoid sending raw rows twice; the top 3 transactions are serialized separately with all 24 CSV columns.

```text
TARGET PROFILE
==============
Sector: ${targetProfile.sector}
Deal Size: ~$${targetProfile.size}M Enterprise Value
Profile: Mid-market, private, regional, strong EBITDA margins
Geography: ${targetProfile.geography}

ACQUIRER UNDER EVALUATION
=========================
Name: ${packet.acquirer_name}
Type: ${packet.acquirer_type}

EVIDENCE PACKET (from proprietary 500-deal M&A dataset)
=======================================================
${JSON.stringify(evPacket, null, 2)}

VERBATIM PRIOR TRANSACTIONS (top 3 most relevant to target)
===========================================================
${JSON.stringify(txJson, null, 2)}

Generate the one-page rationale as strict JSON per the system prompt.
```

### Annotation

- **Evidence packet contents**: The JSON object sent as `evPacket` contains: `total_deals`, `sector_distribution`, `sub_sector_distribution`, `deal_size_stats` (min, median, max, deals in target band), `closed_deal_multiples` (median EV/EBITDA, median EV/Revenue, count of closed deals), `deal_type_mix`, `geography_mix`, `top_strategic_rationale_tags` (top 5 by frequency), `most_recent_deal_year`, and `close_rate`. This is the pre-aggregated statistical profile the model uses to write the overview and valuation context sections.
- **Transaction selection**: The top 3 transactions are selected by `selectRelevantTransactions()`, which scores each deal on sector match (3 points for exact sector, 1.5 for adjacent, 0.5 for other) plus size proximity (2 points if within 0.5x--2.0x of target EV, 1 point if within 0.25x--4.0x). The highest-scoring deals become the specific precedents the model cites in `precedent_activity`.
- **Full row inclusion**: Each of the 3 transactions includes all 24 CSV columns (`transaction_id`, `target_company`, `acquirer`, `sector`, `sub_sector`, `deal_year`, `deal_quarter`, `deal_type`, `geography`, `financing_type`, `deal_size_mm`, `target_revenue_mm`, `target_ebitda_mm`, `ebitda_margin_pct`, `revenue_growth_pct`, `ev_ebitda_multiple`, `ev_revenue_multiple`, `synergy_pct_of_deal`, `outcome`, `strategic_rationale_tags`, `num_bidders`, `days_to_close`, `acquirer_type`, `target_ownership_pre`). This lets the model reference any field --- financing type, synergy percentage, number of bidders --- without the pipeline having to guess which columns matter.

---

## Follow-Up Chat Prompt

The chat feature uses a lighter system prompt that identifies the model as the same analyst and injects the target profile, adjacent sectors, and count of completed rationales. All 10 evidence packets and their generated rationales are serialized into a single context message so the model can answer comparative questions ("Which acquirer has the highest close rate?") across the full set. The same hard rules apply: cite transaction IDs, no marketing language, numbers over adjectives, no hallucinated facts.

```text
You are the same senior M&A analyst. You have already produced ${top10Rationales.length} acquirer rationales for the user's target (${targetSector}, ~$${targetSize}M EV). Adjacent sub-sectors for this run: ${adjList}. Answer their follow-up question grounded in the same evidence packets and rationales. Same hard rules apply: cite transaction_ids, no marketing language, numbers over adjectives, no hallucinated facts.
```

The user message bundles the target profile, all evidence/rationale pairs as JSON, and the user's question into a single structured prompt. Chat history is maintained across turns so the model can reference prior Q&A.

---

## API Configuration

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Model | `claude-sonnet-4-6` | Balances cost, speed, and structured-output reliability for 10 parallel calls |
| Temperature | 0.3 | Low enough for consistency across graded reruns; high enough for natural phrasing variation |
| Max tokens | 2,000 | Sufficient for the six-key JSON object; prevents runaway generation |
| Concurrency | 5 simultaneous requests | Respects Anthropic rate limits while keeping total wall-clock time under ~20 seconds |
| Retry | Up to 3 attempts per acquirer with exponential backoff (1s, 2s, 4s) on HTTP 429 | Handles transient rate-limit responses without dropping acquirers |
| JSON fix-prompt | On parse failure, a follow-up message asks the model to return only valid JSON | Recovers from occasional prose preambles or trailing commentary without burning an entire retry |
