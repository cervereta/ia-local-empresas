# Proposal: Landing Page "IA Local para Empresas y PYMEs 2026"

## Summary
Create a single-page static HTML landing page that presents the IA Local 2026 report data — GPU cloud pricing (AWS, RunPod, Vast.ai), hardware GPU specs (consumer + data center), task-based cost comparisons, and actionable conclusions — in an anti-AI-slop design deployed via GitHub Pages.

## Motivation
Companies and SMEs need a clear, data-driven resource to decide between AWS GPU cloud, RunPod/Vast.ai, and buying local hardware. Existing comparison pages are either outdated, vendor-biased, or buried in PDFs. This page surfaces the real data from the 2026 IA Local report in a scannable, technically honest format.

## Affected specs
- `aws-gpu-cloud` — AWS instance catalog, pricing models, enterprise advantages, honest trade-offs
- `gpu-cloud-pymes` — RunPod pricing, Vast.ai marketplace, task-based costs, SME advantages
- `hardware-gpu` — Consumer GPU table, data center GPU reference, VRAM by model size, RTX 4090 vs A100 vs H100 matrix

## Scope
- **In scope**: Single `index.html` with CSS inline, 7 sections (Hero, AWS, RunPod/Vast.ai, Hardware Local, Cost Comparison, User Profiles, Conclusions), all data from the verified report, GitHub Pages deploy.
- **Out of scope**: JavaScript frameworks, database, backend, analytics, user accounts, interactive calculators.

## Risks
- **Cache staleness**: GitHub Pages CDN may serve old version — mitigated with query params and hard refresh instructions.
- **Data accuracy**: All numbers from the report file — if the report is updated, the page must be manually synced.

## Deliverables
1. `index.html` — self-contained landing page
2. `openspec/changes/landing-page/` — this proposal + design + tasks
3. Deploy at `https://cervereta.github.io/ia-local-empresas/`
