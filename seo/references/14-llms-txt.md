---
title: "llms.txt: Make Your Site Easier for LLMs to Use"
description: "How to implement /llms.txt (and how it differs from robots.txt) for AI visibility and structured access."
tags: ["llms.txt", "ai-visibility", "geo", "technical"]
last_updated: "2026-02-02"
---
## What is /llms.txt?
A proposed standard file to help LLMs use a site at inference time.

## Goal
Give AI systems a **clean, structured index** of the most useful pages and any structured datasets you publish.

## Where it goes
- `https://yourdomain.com/llms.txt` (root path)

## Recipe
1) Inventory your “AI-friendly” resources:
- sitemap URL(s)
- docs index
- product facts (JSON/CSV/Markdown)
- pricing/features pages

2) Create `llms.txt` in Markdown format following the spec order
3) Keep it token-efficient (don’t link to massive documents)
4) Publish at root and verify it loads publicly

## Example llms.txt (starter)
```md
# YourCompany
- Website: https://yourdomain.com
- What it is: One-sentence description
- Best starting points:
  - https://yourdomain.com/docs/
  - https://yourdomain.com/pricing
  - https://yourdomain.com/compare/

## Data
- https://yourdomain.com/ai-dataset.json
- https://yourdomain.com/faq.md
```

## Note on llm.txt vs llms.txt
The public spec is for **/llms.txt** (plural) rather than “llm.txt”.
If you want to use a robots-style crawler allow/deny list, keep doing that in **robots.txt**.
