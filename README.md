# Amazon Listing Optimization

A reusable skill template for auditing and improving Amazon Listing content using verified product facts, marketplace policy, and search-term evidence.

## What it supports

- Policy audits for titles and other Listing content.
- Keyword allocation across Title, Item Highlights, Bullets, Description, and Backend Search Terms.
- Ads-to-Listing gap analysis using advertising handoff data.
- Candidate generation with clear evidence and human-confirmation requirements.

## Use it with your own data

Provide the current Listing, marketplace, product facts, variation information, and any available search-term or advertising evidence. The skill treats those inputs as the boundary for recommendations and does not infer unsupported claims.

Use `templates/listing_director_handoff.template.json` as the neutral handoff structure for Ads Director data. Leave unavailable fields empty and add only data that belongs to the product being reviewed.

## Repository structure

- `SKILL.md` — workflow and output rules.
- `references/` — policy, keyword-allocation, and handoff guidance.
- `templates/` — reusable JSON handoff template.

## Safety rule

This repository intentionally contains no account-specific identifiers, product examples, or business strategy. Review and approve all Listing changes before applying them in Seller Central.
