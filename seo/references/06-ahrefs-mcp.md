---
title: "Ahrefs MCP: Connect AI Assistants to Ahrefs Data"
description: "How to use Ahrefs MCP (Model Context Protocol) so ChatGPT/Claude can run SEO analysis with live Ahrefs data."
tags: ["mcp", "ahrefs", "ai", "seo-tooling"]
last_updated: "2026-02-02"
---
## Goal
Let an AI assistant query Ahrefs data (keywords, backlinks, competitors) through **MCP** to speed up analysis and reporting.

Ahrefs MCP documentation + overview:
Ahrefs also documents ChatGPT Web support for MCP (beta status).
Ahrefs provides a local MCP server repo (and notes about key types).

## Choose your setup
1) **Remote MCP** (simpler, runs in supported AI tools)
2) **Local MCP server** (run on your machine; requires API v3 keys, per Ahrefs repo notes)

## Recipe (high level)
### Tool check
- Prefer MCP via `ahrefs-mcp-server`.
- If MCP isn’t available, use Ahrefs API v3 credentials directly.

### Steps
1. Read Ahrefs MCP “Introduction” and the client-specific instructions (ChatGPT/Claude/etc.)
2. Connect your Ahrefs account / key as required
3. Validate by running a simple request (“show backlinks for domain X”)
4. Save a set of standard prompts:
   - competitor gap
   - keyword difficulty + SERP analysis
   - backlink opportunities
   - content clusters

## Standard prompt pack
- “Analyze this domain’s top pages and their top keywords; group into clusters.”
- “Find backlink gaps vs these 3 competitors; prioritize by relevance.”
- “For keyword X, summarize SERP intent + what’s missing in top 5 pages.”

## Safety checks
- Limit scope: run analysis on 1–3 pages/keywords at a time
- Always export important outputs to a spreadsheet (so you don’t lose them)
