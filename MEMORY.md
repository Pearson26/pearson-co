# Memory — The Pearson Co. content engine

Durable facts and current state. Update the Current State block in every content commit.

## Current state

- 2026-12-04 (Friday, cadence guard cleared): 291 posts live (next_index = 972). Window took seq 967-970; two intent-de-duplication skips: seq 968 (sales-metrics-that-matter, duplicates sales-kpi-examples.html) and seq 971 (first-revops-hire, duplicates when-to-hire-revops.html), both marked status "skipped-duplicate" in plan.json (a new status verify_state.py now recognises so the pointer advances past intentional skips automatically). Published seq 967, 969, 970, all role authority, all site/blog/: crm-automation-roi (guide, CRM Automation & Workflow, global, 1,578 words; Nucleus Research June 2014 .71-per-dollar benchmark plus G2 Winter 2025 ~12-month payback window; links up to crm-automation.html + crm-consulting.html money substitute, crm-automation-service not yet live), go-to-market-for-services (guide, Go-to-Market Strategy, global, 1,560 words; Hinge Research Institute's 10th Annual High Growth Study, January 2025; links up to go-to-market-strategy.html + growth-consulting.html money substitute, go-to-market-strategy-consulting not yet live), how-to-measure-cro-impact (how-to, Conversion & Funnel Optimisation, global, 1,506 words; CXL 2018 13.1% test-win benchmark, Datadog winner's-curse framing; links up to its two live declared targets; HowTo schema). All three carry a first-hand practitioner scenario, correct byline/JSON-LD author trust signals, today's real publish date. Style gate and JSON-LD both clean. link_graph orphan flags on all three cleared with one inbound link plus a related-list entry each into crm-automation-strategy.html, why-gtm-strategies-fail.html and cro-goals-and-kpis.html (dateModified unchanged, per precedent). blog_index and sitemap regenerated (252 posts / 300 URLs, 3 carrying today's lastmod). verify_state.py reconciled next_index to 40 again (the long-standing seq-40 money-page gap, 91 money pages across 6 pillars never built, a separate pre-existing issue still needing an owner decision); manually set to 972 per established precedent. Full detail in BUILD-PLAN.md and build_state.json notes. HOUSEKEEPING: trimmed this Current State block from an 85-entry, ~190KB running log down to the single latest entry, since CLAUDE.md asks for "the Current State block" (singular) and the full run-by-run history already lives in BUILD-PLAN.md's session-log table; the old log was costing every future session a large, growing context read for no information BUILD-PLAN.md does not already have.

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
