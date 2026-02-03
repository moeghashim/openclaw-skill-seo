# OpenClaw SEO Skill

Public skill package that adds SEO/GEO playbooks to OpenClaw without touching core.

## Install
1) Download `seo.skill` from the latest release or from `dist/seo.skill`
2) Install in OpenClaw (Skills UI or CLI)

## What's included
- 25 SEO recipes (backlinks, pSEO, GSC, AEO/GEO, schema, MCP, local SEO)
- Deterministic prompts for AI visibility audits and codebase SEO refactors

## Update
Re-run packaging after changes:
```bash
python3 /opt/homebrew/lib/node_modules/clawdbot/skills/skill-creator/scripts/package_skill.py seo ./dist
```

## Repo structure
```
seo/            # skill folder
  SKILL.md
  references/
dist/           # packaged seo.skill
```
