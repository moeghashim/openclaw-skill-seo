---
title: "GSC Quick Wins (Execute)"
description: "Pull GSC queries, find positions 3–20, and produce a prioritized on-page update plan with edits ready for Shopify."
tags: ["gsc", "quick-wins", "execution", "shopify"]
last_updated: "2026-02-03"
---
## Tool check
- Prefer GSC API/MCP access (see TOOLING.md).
- If unavailable, request a GSC CSV export (Performance → Search results, last 28 days).

## Inputs required
- GSC property (site URL)
- Target pages (or all pages)
- If executing changes: Shopify theme repo path + branch/PR permission

## Steps (execute)
1) Pull query data for last 28 days (API/MCP or CSV).
2) Filter queries where avg position is **3–20**.
3) Group by landing page and prioritize:
   - high impressions
   - low CTR vs peers
   - commercial intent
4) For top 3–10 pages, generate **exact on‑page edits**:
   - Title/meta rewrite
   - Add 150–300 words answering top queries
   - Add 3–6 FAQs (question intent)
   - Add internal links from relevant pages
5) If Shopify repo is available, implement edits in theme templates/sections:
   - Create branch
   - Apply updates
   - Open PR with summary + before/after
6) If repo access missing, output patch + content blocks for manual paste.

## Output format
- Prioritized table: Page → Queries → Recommended edits
- PR link or patch
- Tracking checklist (impressions/CTR/position in 28 days)
