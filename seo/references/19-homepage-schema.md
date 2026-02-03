---
title: "Homepage Schema: Organization + WebSite"
description: "Implement two high-utility schema types on your homepage for better entity clarity and SERP presentation."
tags: ["schema", "technical-seo", "organization", "website"]
last_updated: "2026-02-02"
---
## Goal
Add **Organization** and **WebSite** schema on the homepage to strengthen entity signals and help Google interpret site name/brand details.

## Recipe
1. Add Organization JSON-LD
   - name, url, logo, sameAs, contactPoint
2. Add WebSite JSON-LD
   - name, url
   - optional: potentialAction SearchAction (if you have search)

## QA checklist
- [ ] JSON-LD validates (Schema.org validator)
- [ ] Consistent brand name/site name across regions
- [ ] sameAs links point to real official profiles
