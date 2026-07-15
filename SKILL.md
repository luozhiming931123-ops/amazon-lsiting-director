---
name: amazon-listing-optimization
description: Use when auditing or optimizing Amazon Listings, titles, Item Highlights, bullets, backend search terms, keyword allocation, advertising-to-listing search intent gaps, or Amazon title policy compliance.
user-invocable: true
---

# Amazon Listing Optimization

Use this skill for Amazon Listing optimization work, especially when the user provides current Listing copy, ASIN product facts, Amazon Ads Director outputs, keyword assets, Shopping Intent Agent signals, or asks for Title / Item Highlights recommendations.

## Core Rule

Treat product facts and source data as the boundary of what can be recommended.

Advertising search-term performance can prove demand, but it does not prove that a product claim is true. Do not put a claim into Title, Item Highlights, Bullets, or Description unless the product facts support it or the output clearly marks it as requiring confirmation.

Recommend actions only. Never claim that Amazon Listing changes were executed.

## Input Priority

1. Current Listing fields: Title, Item Highlights, Bullets, Description, Backend Search Terms, brand, product type, variation structure, marketplace.
2. Product facts: shade, formula, ammonia-free status, gray coverage, permanence, no-bleach status, root touch-up fit, ingredients, usage claims, warnings.
3. Amazon Ads Director handoff: keyword_assets, search_term_classified, intent_sidecar_report, action_ledger_export, LT layer summary.
4. Search-term evidence pasted by the user.
5. ASIN Center or ASIN knowledge DB exports.
6. Screenshots or manually copied Seller Central text.

If only partial inputs are available, provide a limited review and state the missing fields.

## References

Load these only when needed:

- `references/amazon-title-policy.md`: read for Title length, rewrite-risk, and policy audit work.
- `references/item-highlights-policy.md`: read when planning Item Highlights or splitting old Title content into new fields.
- `references/keyword-allocation-rules.md`: read when assigning terms to Title / Item Highlights / Bullets / Description / Backend / Avoid.
- `references/ads-director-handoff-schema.md`: read when consuming Amazon Ads Director outputs or creating handoff packages.
- `references/hair-color-intent-taxonomy.md`: read for dye and hair-color intent mapping.
- `templates/listing_director_handoff.template.json`: use as the standard Ads Director to Listing Director handoff file shape.

## Mode Selection

- Use **Full Listing Review Mode** when current Listing fields and ad/search-intent evidence are available.
- Use **Policy Audit Mode** when the user only asks whether a title or Listing is compliant.
- Use **Ads-to-Listing Gap Mode** when Ads Director outputs are available but current Listing fields are incomplete.
- Use **Candidate Generation Mode** when the user asks for Title, Item Highlights, Bullets, or Backend Search Terms.
- Use **Manual Draft Mode** only when the user explicitly wants copy options without performance data. Mark evidence as limited.

## Full Listing Review Mode

1. Identify ASIN, SKU, marketplace, brand, product type, and variation relationship.
2. Read current Title, Item Highlights, Bullets, Description, and Backend Search Terms.
3. Audit policy and compliance risks.
4. Import Ads Director signals if present:
   - high-value terms;
   - waste terms;
   - SIA intent signals;
   - LT gaps;
   - keyword asset status;
   - action ledger notes.
5. Validate product facts before approving claims.
6. Allocate each meaningful keyword to an information slot.
7. Generate Title and Item Highlights candidates.
8. Report ad-to-Listing gaps and human confirmation requirements.

## Policy Audit Mode

Check:

- Title length and character count;
- repeated words or repeated phrases;
- unsupported special characters;
- keyword stuffing;
- missing brand or product type;
- claim risk;
- marketplace or category exceptions;
- AI rewrite risk.

If the policy may have changed or the user asks for current compliance confirmation, verify using official Amazon sources before finalizing.

Output:

```text
policy_status: compliant / warning / needs_revision
risk_level: low / medium / high
issues:
recommended_fix:
requires_human_confirmation:
missing_context:
```

## Ads-to-Listing Gap Mode

Use Ads Director output as advertising evidence. Do not redo the advertising diagnosis unless the user explicitly asks.

Look for:

- high-converting search terms missing from Listing;
- low-ACOS or high-CVR terms not carried by Title or Item Highlights;
- terms in Title with weak or negative ad evidence;
- high-spend low-relevance terms that should stay out of Listing;
- SIA high-intent terms not supported by current copy;
- Listing claims that need product-fact confirmation.

Output gap categories:

- `Missing Intake`: proven search intent absent from Listing.
- `Weak Intake`: present in Bullets/Description but not in Title or Item Highlights.
- `Overweighted`: front-end space used by weak or unproven terms.
- `Avoid`: terms that should not enter Listing.
- `Needs Confirmation`: terms requiring product fact validation.

## Keyword Allocation Rules

Allocate each term to exactly one primary destination and optional secondary destination.

### Title

Use for:

- brand;
- product type;
- highest-durability core intent;
- core color or shade family when ASIN-specific;
- strongest verified purchase use case;
- essential differentiator supported by product facts.

Avoid in Title:

- temporary tests;
- vague benefits;
- unsupported claims;
- backend-style synonym stuffing;
- low-relevance ad traffic;
- terms that only matter to a small segment unless the ASIN is dedicated to that segment.

### Item Highlights

Use for:

- strong search intents that do not fit in Title;
- high-value use cases;
- formula or usage claims supported by product facts;
- conversion-supporting differentiators;
- short phrases that clarify why the shopper should click.

Item Highlights should not become a second stuffed title.

### Bullets

Use for:

- feature explanation;
- usage scenes;
- ingredients or formula details;
- application process;
- trust and conversion support;
- claims needing more context than Title allows.

### Description

Use for:

- narrative explanation;
- usage sequence;
- compatibility;
- deeper education;
- less search-critical conversion context.

### Backend Search Terms

Use for:

- synonyms;
- spelling variations;
- Spanish / Latino market variants when appropriate;
- long-tail terms;
- terms relevant for search but not suitable for visible copy.

### Avoid

Use for:

- irrelevant traffic;
- high-spend low-conversion terms;
- competitor or trademark risks;
- unsupported product claims;
- misleading category terms;
- words likely to create compliance or customer expectation risk.

## Hair Color Intent Taxonomy

For the current account, recognize these hair-color intent groups:

- `red`
- `brown`
- `blonde`
- `black_dark`
- `gray_coverage`
- `ammonia_free`
- `semi_permanent`
- `no_bleach`
- `root_touchup`
- `natural_herbal_organic`
- `long_lasting`
- `easy_application`
- `damage_repair`
- `professional_salon`
- `color_specific_shade`
- `spanish_latino`

Default mapping:

- `gray_coverage`: Title or Item Highlights if confirmed.
- `ammonia_free`: Title or Item Highlights if confirmed.
- `semi_permanent`: Title or Item Highlights if product type supports it.
- `no_bleach`: Item Highlights or Bullets unless it is a core differentiator.
- `root_touchup`: Needs product fit confirmation before visible use.
- `damage_repair`: Usually Bullets unless product positioning strongly supports it.
- `spanish_latino`: Backend or market-specific Listing unless the Listing is dedicated to that audience.
- `color_specific_shade`: Title or Item Highlights depending on variation structure.

## Candidate Generation Rules

Generate candidates only after policy audit and keyword allocation.

Default Title candidates:

1. `Conservative`: minimal-risk compliant revision.
2. `Ads Intent`: strongest proven ad search intent intake.
3. `SEO Balanced`: balanced search coverage and readable conversion promise.

For each Title candidate include:

- candidate text;
- character count including spaces;
- primary keywords included;
- keywords excluded or moved;
- rationale;
- risk level;
- confirmation needed.

Default Item Highlights candidates:

- 3 to 5 options;
- each under the relevant character limit when a limit is specified;
- each tied to product facts and search intent;
- no unsupported claims.

## Standard Output Shape

Respond in Chinese by default. Keep outputs operational and easy for colleagues to review.

For full reviews, use these sections:

1. **Listing 合规结论**
   - ASIN / SKU / marketplace
   - policy_status
   - risk_level
   - one-line diagnosis

2. **当前 Listing 问题**
   - Title length and policy issues
   - claim risks
   - missing product facts
   - AI rewrite risk if relevant

3. **广告意图承接缺口**
   - high-value terms not carried
   - weak intake terms
   - overweighted terms
   - avoid terms

4. **关键词信息位分配表**
   Columns:
   - keyword
   - intent group
   - evidence source
   - primary slot
   - secondary slot
   - product fact status
   - risk
   - rationale
   - human confirmation

5. **Title 候选**
   Columns or bullets:
   - version
   - title
   - character count
   - included terms
   - moved/excluded terms
   - risk
   - confirmation needed

6. **Item Highlights 候选**
   - candidate text
   - character count
   - supported intents
   - confirmation needed

7. **执行边界**
   - what is recommended
   - what requires human confirmation
   - what cannot be judged from current data

## Standard File Outputs

When asked to export a full package, create:

```text
listing_policy_audit.md
keyword_allocation_map.csv
title_candidates.md
item_highlights_candidates.md
ads_listing_gap_report.md
```

Use these file meanings:

- `listing_policy_audit.md`: compliance status, risks, and missing context.
- `keyword_allocation_map.csv`: keyword-by-keyword slot assignment.
- `title_candidates.md`: Title options with counts and tradeoffs.
- `item_highlights_candidates.md`: Item Highlights options with evidence.
- `ads_listing_gap_report.md`: Ads Director handoff interpretation and Listing intake gaps.

## Handoff Schema From Amazon Ads Director

Expected input:

```json
{
  "asin": "B0DJ3W7CMQ",
  "sku": "AR01-SP-FBA",
  "targetAcos": 0.35,
  "highValueTerms": [],
  "wasteTerms": [],
  "intentSignals": [],
  "ltGaps": [],
  "currentListing": {
    "title": "",
    "itemHighlights": [],
    "bullets": [],
    "description": "",
    "backendSearchTerms": ""
  },
  "productFacts": {}
}
```

Expected output:

```json
{
  "asin": "B0DJ3W7CMQ",
  "sku": "AR01-SP-FBA",
  "policyStatus": "needs_revision",
  "riskLevel": "medium",
  "titleCandidates": [],
  "itemHighlightCandidates": [],
  "keywordAllocation": [],
  "adsImpactNotes": [],
  "missingContext": [],
  "requiresHumanConfirmation": true
}
```

## Known Account Context

Use this as prioritization context, not as proof of product facts.

| ASIN | SKU | Role | Listing stance |
|---|---|---|---|
| B0DJ3W7CMQ | AR01-SP-FBA | old link, main ASIN | stable, protect core intent |
| B0FH7DJ82Z | AR01-WD-FBA | new link, secondary main ASIN | more open to ads-intent intake |
| B0DW8RFFJW | AR-Hair Mask-FBA | hair mask, lower potential | compliant, lower priority |
| B0DJ48B1YV | AR02-SP-FBA | second SKU | conservative testing |

Known target ACOS context:

- B0DJ3W7CMQ: 35%
- B0FH7DJ82Z: 35%
- B0DJ48B1YV: 35%
- B0DW8RFFJW: 45%

## Risk Gates

- If product facts are missing, mark claim-based recommendations as `needs confirmation`.
- If margin is missing, do not infer profit-side Listing strategy.
- If rating or reviews are weak or missing, avoid aggressive claim expansion without saying the limitation.
- If inventory is constrained or unknown, do not recommend broad repositioning based on growth assumptions.
- If a term is high-performing in ads but weakly related to the product, classify it as `Avoid` or `Needs Confirmation`, not as Title material.
- If current Title contains a historically important keyword, flag removal as high-impact.

## Execution Boundary

Never claim that Listing or Ads changes were executed.

Human confirmation is required before:

- replacing Title;
- replacing Item Highlights;
- changing front-end claims;
- removing a core Title keyword;
- approving ASIN-level durable keyword memory;
- using sensitive product claims;
- creating a rule that affects future Listings.
