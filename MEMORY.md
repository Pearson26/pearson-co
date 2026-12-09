# Memory — The Pearson Co. content engine

Durable facts and current state. Update the Current State block in every content commit.

## Current state

- 2026-12-09 (Wednesday, cadence guard cleared): 297 posts live (next_index = 980). Window took seq 976-979; one intent-de-duplication skip: seq 976 (how-to-fix-a-leaking-sales-funnel, duplicates where-your-sales-funnel-leaks.html's identical diagnose-and-fix-a-leaking-funnel intent), marked status "skipped-duplicate" in plan.json. Published seq 977, 978, 979, all role authority, all site/blog/: revops-and-customer-journey (guide, Revenue Operations (RevOps), US, 1,506 words; Gartner's 2019 prediction that 75% of highest-growth companies would have a dedicated RevOps function by 2025; links up to revenue-operations.html + revops-consulting.html, both live, as specified), customer-support-journey (guide, Customer Journey Mapping, global, 1,501 words; CEB's "Stop Trying to Delight Your Customers", HBR 2010, on effort beating delight; links up to customer-journey-mapping.html + crm-consulting.html money substitute, customer-journey-mapping-service not yet live), sop-vs-policy (comparison, Process Mapping & SOP Creation, global, 1,049 words; ISO 9001:2015's policy-vs-procedure distinction; links up to standard-operating-procedures.html + process-mapping.html, both live pillar pages, no process-sop money page live yet). All three carry a first-hand practitioner scenario, correct byline/JSON-LD author trust signals, today's real publish date. Style gate and JSON-LD both clean. link_graph flagged all three as orphans; cleared with one inbound link plus a related-list entry each into revops-framework.html, retention-stage-journey.html and how-to-create-an-sop.html (dateModified unchanged, per precedent). blog_index and sitemap regenerated (258 posts / 306 URLs, 3 carrying today's lastmod). verify_state.py reconciled next_index to 40 again (the long-standing seq-40 money-page gap, a separate pre-existing issue still needing an owner decision); manually set to 980 per established precedent. Full detail in BUILD-PLAN.md and build_state.json notes.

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
