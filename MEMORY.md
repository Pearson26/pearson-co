# Memory — The Pearson Co. content engine

Durable facts and current state. Update the Current State block in every content commit.

## Current state

- 2026-12-14 (Monday, cadence guard cleared): 303 posts live (next_index = 987). Window took seq 984-986, no intent-de-duplication skips. Published all three, all role authority, all site/blog/: day-in-the-life-map (guide, Customer Journey Mapping, global, 1,592 words; Beyer and Holtzblatt's "Contextual Design" (1998) contextual-inquiry method cited; links up to customer-journey-mapping.html, the only live pillar/money page in the cluster), process-mapping-techniques (guide, Process Mapping & SOP Creation, global, 1,513 words; four named frameworks cited, swimlane/Rummler and Brache 1990, SIPOC/Motorola Six Sigma, value stream mapping/Rother and Shook 1998, plus the spaghetti diagram; links up to process-mapping.html, the only live pillar/money page in the cluster), crm-automation-checklist (template, CRM Automation & Workflow, global, 1,103 words; a six-field checklist, trigger/action/owner/exceptions/failure behaviour/review date; links up to crm-automation.html + crm-consulting.html money substitute, crm-automation-service not yet live). All three carry a first-hand practitioner scenario (each deliberately distinct in industry and root cause from scenarios already published in the same clusters, to avoid duplication), correct byline/JSON-LD author trust signals, today's real publish date. Style gate and JSON-LD both clean. link_graph flagged all three as orphans; cleared with one inbound link plus a related-list entry each into what-is-customer-journey-mapping.html, how-to-create-a-process-map.html and crm-automation-strategy.html (dateModified unchanged, per precedent). blog_index and sitemap regenerated (264 posts / 312 URLs, 3 carrying today's lastmod). verify_state.py reconciled next_index to 40 again (the long-standing seq-40 money-page gap, a separate pre-existing issue still needing an owner decision); manually set to 987 per established precedent. Full detail in BUILD-PLAN.md and build_state.json notes.
- 2026-12-11 (Friday, cadence guard cleared): 300 posts live (next_index = 984). Window took seq 980-983; one intent-de-duplication skip: seq 982 (funnel-stage-conversion-rates, duplicates funnel-conversion-benchmarks.html's identical funnel-stage benchmark intent, near-identical h2 outline), marked status "skipped-duplicate" in plan.json and plan-rows.js. Published seq 980, 981, 983, all role authority, all site/blog/: map-before-you-automate (guide, CRM Automation & Workflow, global, 1,574 words; Bill Gates's 1999 "Business @ the Speed of Thought" line on automation magnifying efficiency/inefficiency; links up to crm-automation.html + crm-consulting.html money substitute, crm-automation-service not yet live), sales-reporting-best-practices (listicle, Sales Reporting, Dashboards & Forecasting, global, 1,105 words; John Doerr's "Measure What Matters" (2018) on review cadence; links up to sales-dashboards.html + sales-pipeline-management.html money substitute, reporting-setup-service not yet live), free-revops-tools (listicle, Revenue Operations (RevOps), global, 1,325 words; named real free tools, HubSpot free CRM, Google Sheets, Zapier free tier, Looker Studio, Calendly free tier, described generically to avoid stale pricing figures; links up to revenue-operations.html + revops-consulting.html, both live, as specified). All three carry a first-hand practitioner scenario, correct byline/JSON-LD author trust signals, today's real publish date. Style gate and JSON-LD both clean. link_graph flagged all three as orphans; cleared with one inbound link plus a related-list entry each into crm-automation-strategy.html, types-of-sales-reports.html and revops-tools-for-startups.html (dateModified unchanged, per precedent). blog_index and sitemap regenerated (261 posts / 309 URLs, 3 carrying today's lastmod). verify_state.py reconciled next_index to 40 again (the long-standing seq-40 money-page gap, a separate pre-existing issue still needing an owner decision); manually set to 984 per established precedent. Full detail in BUILD-PLAN.md and build_state.json notes.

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
