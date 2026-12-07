# Memory — The Pearson Co. content engine

Durable facts and current state. Update the Current State block in every content commit.

## Current state

- 2026-12-07 (Monday, cadence guard cleared): 294 posts live (next_index = 976). Window took seq 972-975; one intent-de-duplication skip: seq 973 (sop-template, duplicates free-sop-template.html's single worked-SOP-template intent), marked status "skipped-duplicate" in plan.json. Published seq 972, 974, 975, all role authority, all site/blog/: website-in-the-customer-journey (guide, Customer Journey Mapping, global, 1,650 words; Gartner's 2019 B2B buying-journey research, ~17% of purchase time spent with any one supplier; links up to customer-journey-mapping.html + crm-consulting.html money substitute, customer-journey-mapping-service not yet live), reminder-automation (guide, CRM Automation & Workflow, global, 1,560 words; the Lead Response Management study (Oldroyd, McElheran, Elkington) on lead-response speed; links up to crm-automation.html + crm-consulting.html money substitute, crm-automation-service not yet live), bookings-billings-revenue (comparison, Sales Reporting, Dashboards & Forecasting, global, 1,217 words; FASB ASC 606 revenue recognition standard plus David Skok's SaaS metrics convention; links up to sales-dashboards.html + sales-pipeline-management.html money substitute, sales-dashboard-service not yet live). All three carry a first-hand practitioner scenario, correct byline/JSON-LD author trust signals, today's real publish date. Style gate and JSON-LD both clean. link_graph flagged all three as orphans plus three pre-existing orphans left over from an earlier run (when-to-hire-revops.html, customer-journey-audit.html, workflow-examples.html); all six cleared with one inbound link plus a related-list entry each (dateModified unchanged, per precedent). blog_index and sitemap regenerated (255 posts / 303 URLs, 3 carrying today's lastmod). verify_state.py reconciled next_index to 40 again (the long-standing seq-40 money-page gap, a separate pre-existing issue still needing an owner decision); manually set to 976 per established precedent. Full detail in BUILD-PLAN.md and build_state.json notes.

## Fixed decisions
- Repo `Pearson26/pearson-co`; push to `main` via `gh` as `ngindubai` (accepted write collaborator).
- Static HTML, no build step. Netlify publish dir = repo root.
- Articles match the **live site** design (#B784A7, Playfair Display + DM Sans), not the agency-document look (#7f466f + Inter, which is for review documents only).
- Authority articles -> `/blog/<slug>.html`; pillar + money pages -> `/services/<slug>.html`. Root-relative asset paths.
- Byline author is Lauren Pearson, Founder.
- Barbell strategy: small set of money pages fed by a large body of authority content; pillar-and-cluster.
- 14 pillars, RevOps confirmed as a full pillar (umbrella adopted).

## Content rules (see CLAUDE.md for the full list)
- British English. No em dashes, ever. Banned words: delve, meticulous, comprehensive, leverage, seamless, robust (+ extended blocklist).
- Light scheme only. Headings use an italic last phrase via `<em>`.
- Every regulatory/statistical claim is sourced; no invented data or client names.

## Mistakes to avoid
- Do not push to a feature branch; deploy only fires on `main`.
- Do not modify index.html / styles.css / script.js during a content run (sitewide changes are a separate job).
- Do not pick work by date; progression is by pointer (`next_index`).
- Do not enable tracking IDs or wire Netlify without an explicit instruction.
