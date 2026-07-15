# Ads Director Handoff Schema

## Purpose

Amazon Ads Director sends traffic evidence. Amazon Listing Director returns Listing intake decisions.

Listing Director should not redo LT-layer advertising diagnosis unless explicitly asked.

## Standard File Name

```text
listing_director_handoff.json
```

Expected location when produced by a run:

```text
ads_ops_output/<run_name>/listing_director_handoff.json
```

Template:

```text
templates/listing_director_handoff.template.json
```

## Standard Input

```json
{
  "schemaVersion": "listing_director_handoff.v1",
  "generatedBy": "amazon-ads-director",
  "generatedAt": "YYYY-MM-DDTHH:mm:ssZ",
  "sourceRun": {
    "runId": "",
    "outputDir": "",
    "dateRange": {
      "start": "",
      "end": ""
    },
    "marketplace": "US",
    "currency": "USD"
  },
  "accountContext": {
    "brand": "",
    "accountName": "",
    "notes": []
  },
  "asins": []
}
```

Each `asins[]` item contains ASIN identity, current Listing, product facts, Ads Director signals, missing context, and a handoff recommendation.

## Expected Output

```json
{
  "asin": "B0FH7DJ82Z",
  "sku": "AR01-WD-FBA",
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

## Required ASIN Object

```json
{
  "asin": "B0FH7DJ82Z",
  "sku": "AR01-WD-FBA",
  "role": "new_link_secondary",
  "priority": "high",
  "targetAcos": 0.35,
  "currentListing": {
    "title": "",
    "itemHighlights": [],
    "bullets": [],
    "description": "",
    "backendSearchTerms": "",
    "source": "",
    "capturedAt": ""
  },
  "productFacts": {
    "brand": "",
    "productType": "hair dye",
    "shade": "",
    "variationRole": "",
    "ammoniaFree": null,
    "grayCoverage": null,
    "semiPermanent": null,
    "noBleach": null,
    "rootTouchUp": null,
    "damageRepair": null,
    "ingredients": [],
    "claimEvidence": [],
    "missingFacts": []
  },
  "adsDirectorSignals": {
    "highValueTerms": [],
    "wasteTerms": [],
    "intentSignals": [],
    "ltGaps": [],
    "listingWeakSignals": [],
    "vetoCandidates": [],
    "creativeTestOpportunities": [],
    "notes": []
  },
  "missingContext": [],
  "handoffRecommendation": {
    "reviewMode": "full_listing_review",
    "listingDirectorPriority": "high",
    "whyNow": "",
    "doNotUseTerms": [],
    "claimsNeedingConfirmation": [],
    "humanConfirmationRequired": true
  }
}
```

## Interpretation Rules

- `highValueTerms`: consider for Title, Item Highlights, or Bullets after product fact gate.
- `wasteTerms`: default to Avoid unless product facts and manual evidence contradict.
- `intentSignals`: map to hair-color intent taxonomy and slot allocation.
- `ltGaps`: treat as evidence of Listing intake gap, not as a direct instruction to rewrite Title.
- `targetAcos`: use for priority and risk framing, not for Listing claim decisions.

## Field Mapping From Ads Director

| Listing handoff field | Ads Director source | Listing Director use |
|---|---|---|
| `sourceRun.runId` | Ads Ops run result | Traceability |
| `sourceRun.outputDir` | Ads Ops output path | Source audit |
| `sourceRun.dateRange` | raw report date range | Evidence window |
| `asin`, `sku` | advertised product report / ASIN gate / product DB | ASIN identity |
| `role`, `priority` | known account context + spend share | Review priority |
| `targetAcos` | ASIN gate | Risk framing only |
| `currentListing` | product DB / Seller Central capture | Policy audit and gap analysis |
| `productFacts` | ASIN knowledge DB products table / manual facts | Claim gate |
| `highValueTerms` | keyword_assets, action_ledger, search_term_classified | Candidate intake evidence |
| `wasteTerms` | action_ledger, search_term_classified, intent sidecar vetoes | Avoid evidence |
| `intentSignals` | intent_sidecar_report | Intent taxonomy mapping |
| `ltGaps` | executive_summary / LT layer report | Listing gap context |
| `listingWeakSignals` | intent_sidecar_report | Missing or weak visible-copy intake |
| `vetoCandidates` | intent_sidecar_report | Terms to treat cautiously or avoid |
| `missingContext` | data_quality_report + absent product fields | Review limitations |

## Product Fact Gate

The handoff can pass search demand. It cannot certify claims.

For any term implying a claim, Listing Director must check:

- `productFacts.<claim>` is true; or
- evidence is present in `productFacts.claimEvidence`; or
- output marks it as `needs confirmation`.

## Priority Rules

Recommended priority:

- `high`: main ASIN, high spend share, high-value search terms missing from Listing, or policy risk.
- `medium`: useful Listing intake opportunity with moderate evidence.
- `low`: low spend share, limited potential, or insufficient Listing/product facts.

For the current account:

- B0DJ3W7CMQ: usually high priority but conservative Title changes.
- B0FH7DJ82Z: usually high priority and open to ads-intent intake.
- B0DW8RFFJW: usually low priority unless policy risk is severe.
- B0DJ48B1YV: usually medium or low priority; conservative testing.

## Rejection Rules

Reject or downgrade handoff terms when:

- the term belongs to another product type;
- the term conflicts with ASIN shade or variation;
- product facts do not support the claim;
- the term is high spend but low conversion;
- the term creates trademark or competitor risk;
- the term should be an ad negative or avoid signal rather than Listing copy.

