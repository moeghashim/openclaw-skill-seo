---
title: "GA4 Opportunities (Execute)"
description: "Use GA4 to identify high-traffic, low-conversion pages and generate prioritized CRO/SEO fixes."
tags: ["ga4", "analytics", "execution", "cro"]
last_updated: "2026-02-03"
---
## Tool check
- Prefer GA4 MCP (see TOOLING.md).
- If unavailable, use GA4 API creds or request a GA4 export.

## Inputs required
- GA4 property ID
- Goal/conversion definition
- Target pages or site‑wide scope

## Steps (execute)
1) Pull last 28–90 days: page path, sessions, conversions, revenue (if e‑comm).
2) Identify pages with:
   - high sessions
   - low conversion rate
   - high exit rate
3) For top 5–10 pages, produce **actionable fixes**:
   - intent mismatch fixes
   - CTA/hero rewrite
   - speed/UX issues
   - internal link improvements
4) If Shopify repo available, implement changes in Liquid/sections and open PR.
5) If repo access missing, provide copy blocks + layout guidance for manual update.

## Output format
- Prioritized list: Page → KPI issue → Recommended change
- PR link or patch
- Follow‑up measurement plan
