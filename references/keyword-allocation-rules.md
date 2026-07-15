# Keyword Allocation Rules

## Principle

Advertising performance proves demand. Product facts prove permission.

A keyword should only enter a visible Listing field when both are acceptable:

```text
relevance + product fact support + policy safety + slot fit
```

## Slot Priority

### Title

Use for:

- brand;
- product type;
- product-specific variation or attribute;
- highest-durability purchase intent;
- strongest confirmed differentiator.

Do not use for:

- unsupported claims;
- temporary tests;
- backend synonyms;
- weak long-tail terms;
- high-spend low-conversion terms;
- terms that create a different customer expectation.

### Item Highlights

Use for:

- high-intent terms that do not fit in Title;
- confirmed formula attributes;
- recommended use cases;
- comparison-friendly differentiators;
- secondary but valuable ad search terms.

### Bullets

Use for:

- expanded claim explanation;
- application process;
- ingredients or formula detail;
- usage scenarios;
- trust and conversion support.

### Description

Use for:

- longer usage story;
- education;
- compatibility;
- care or warning context;
- low-density conversion detail.

### Backend Search Terms

Use for:

- synonyms;
- spelling variants;
- Spanish / Latino variants;
- long-tail variants;
- search-relevant terms not suitable for visible copy.

### Avoid

Use for:

- irrelevant ad traffic;
- high-spend low-CVR terms;
- unsupported claims;
- competitor or trademark risk;
- terms implying a different category;
- terms likely to disappoint customers.

## Decision Ladder

1. Confirmed product facts.
2. Confirmed user rule or approved ASIN memory.
3. Ads Director high-value or waste evidence.
4. SIA intent classification.
5. Policy and claim-risk review.
6. Human confirmation for high-impact or uncertain terms.

## Output Columns

Use these columns for `keyword_allocation_map.csv`:

```csv
keyword,intent_group,evidence_source,primary_slot,secondary_slot,product_fact_status,risk,rationale,human_confirmation
```
