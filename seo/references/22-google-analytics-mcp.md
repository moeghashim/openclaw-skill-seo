---
title: "Google Analytics MCP Server"
description: "Run a local MCP server to let AI assistants query Google Analytics data conversationally."
tags: ["mcp", "google-analytics", "measurement", "agents"]
last_updated: "2026-02-02"
---
## What it is
An experimental MCP server that interacts with Google Analytics APIs.

## What you can do with it
- “How many users did I have yesterday?”
- “Top products last month by revenue vs units”
- “Create a $5,000 marketing plan based on channel performance”

## Recipe
### Tool check
- Prefer MCP via `google-analytics-mcp`.
- If MCP isn’t available, use GA4 API credentials or request an export.

### Steps
1) Install/Run the MCP server (follow repo instructions)
2) Connect your GA property via credentials
3) Test basic queries (users, sessions, revenue)
4) Create standard prompt workflows:
   - weekly performance recap
   - content ROI report
   - channel budget allocation

## Guardrails
- Always confirm the GA property
- Cache important outputs (export tables)
