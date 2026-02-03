# TOOLING.md — SEO Skill Contract

Use this file to record tool access for Codex/Claude Code executions. The skill MUST read this file first and verify access before running any recipe.

## Required tools (preferred: MCP)
### Ahrefs
- MCP server: https://github.com/ahrefs/ahrefs-mcp-server
- Status: [ ] available   [ ] not available
- Access notes: (token location / auth steps)
- Verify: run a simple backlink query (domain) and confirm results

### Google Analytics (GA4)
- MCP server: https://github.com/googleanalytics/google-analytics-mcp
- Status: [ ] available   [ ] not available
- GA4 property ID(s):
- Verify: run a basic users/sessions query for last 7 days

### Google Search Console (GSC)
- MCP server: (none official)
- Preferred: custom MCP server or direct API
- Status: [ ] API available   [ ] CSV export only
- GSC site URL(s):
- API auth notes (service account / OAuth):
- Verify: pull queries for last 28 days

## Shopify execution (for content changes)
### Theme repo (preferred)
- GitHub repo URL:
- Default branch:
- Local path (if any):
- PR workflow: create branch → edit Liquid/JSON/sections → commit → open PR

### Admin API (fallback)
- Store domain:
- Admin API access token:
- Allowed writes: [ ] pages  [ ] metafields  [ ] templates/assets

## Graceful fallback rules
- If MCP/API access is missing, request a CSV export or ask for credentials.
- If repo access is missing, draft changes and handoff as patches.
- Always confirm target property/site/domain before executing writes.
