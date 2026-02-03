---
name: seo
description: "SEO/GEO execution playbooks and prompts. Use for SEO strategy, backlink/citation building, programmatic SEO, technical SEO fixes, AI visibility audits, GSC quick wins, and SEO workflow planning. Triggers when tasks mention SEO, backlinks, pSEO, GSC, AEO/GEO, llms.txt, schema, or AI visibility."
---

# SEO Skill

## Overview
Use this skill to execute repeatable SEO and AI‑visibility workflows. It provides battle‑tested playbooks and prompts for backlinks, pSEO, technical fixes, and quick‑win audits.

## Quick start
1) Read `TOOLING.md` and verify tool access (MCP/API/CSV).  
2) Identify the request type (backlinks, pSEO, technical, analytics, AI visibility).  
3) Open the matching reference file in `references/`.  
4) Execute the recipe as written; capture outputs and checklist items.

## Tooling & execution
- Preferred tool access: **MCP** (Ahrefs + GA4) and **GSC API** (custom MCP or direct API).  
- For site changes: **Shopify theme repo → PR** (preferred), Admin API as fallback.
- If access is missing, **fail gracefully**:
  - Ask for credentials or a CSV export.
  - If repo access is missing, draft changes and hand off patches.
- Always confirm target **property/site/domain** before pulling data or making changes.

## Decision guide
- **Backlinks / directories / citations** → `01-270-free-backlinks-in-24-hours.md`, `12-27-launchpad-directories.md`, `13-modern-backlink-mix-geo.md`, `16-backlink-platforms.md`, `28-ahrefs-backlinks-execute.md`
- **Expired domains / 301s** → `02-expired-domains-301-redirect-play.md`
- **AI citations / GEO / AEO** → `03-writesonic-geo-citation-opportunities.md`, `21-aeo-playbook.md`, `23-seo-to-geo-shift.md`, `24-ai-visibility-audit-prompt.md`, `14-llms-txt.md`
- **pSEO** → `05-programmatic-seo-explainer.md`, `07-pseo-landing-pages-as-converters.md`, `11-pseo-quality-controls.md`
- **GSC quick wins** → `08-gsc-positions-3-20.md`, `18-gsc-missing-keywords.md`, `26-gsc-quick-wins-execute.md`
- **Keyword difficulty check** → `10-keyword-easy-to-rank-check.md`
- **Sprint execution** → `09-blitz-seo-sprint.md`
- **Schema** → `19-homepage-schema.md`
- **Codebase SEO prompt** → `20-codebase-seo-pseo-prompt.md`
- **MCP tooling** → `06-ahrefs-mcp.md`, `22-google-analytics-mcp.md`, `17-gemini-maps-grounding.md`
- **GA4 opportunities** → `27-ga4-opportunities-execute.md`
- **Local SEO workflow** → `25-local-seo-claude-cowork.md`

## Output expectations
- Provide a short plan, then execute the chosen recipe.
- Include checklists and tracking outputs (links, rankings, GSC exports, etc.).
- Call out risks (e.g., expired domains, backlink quality).

## Resources
### references/
All SEO recipes live here. Open only what you need.
