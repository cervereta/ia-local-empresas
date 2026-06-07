# Tasks — Landing Page "IA Local 2026"

## Phase 1: OpenSpec ✓
- [x] Create repo `cervereta/ia-local-empresas`
- [x] Initialize OpenSpec (`openspec init --tools none`)
- [x] Create spec: `aws-gpu-cloud`
- [x] Create spec: `gpu-cloud-pymes`
- [x] Create spec: `hardware-gpu`
- [x] Create change proposal: `landing-page`

## Phase 2: Hallmark Design
- [ ] Run pre-flight scan
- [ ] Apply design-context gate (audience, use case, tone = technical)
- [ ] Pick macrostructure from Hallmark catalog
- [ ] Pick theme (Terminal or Quiet)
- [ ] Load visual ruleset
- [ ] Decide hero enrichment (none — typography only)
- [ ] Generate preview block
- [ ] Write `tokens.css`

## Phase 3: Build
- [ ] Read full report data from `ia-local-informe-completo.md`
- [ ] Build `index.html` with 7 sections
  - [ ] Hero section
  - [ ] AWS section (table + pricing + pros/cons)
  - [ ] RunPod/Vast.ai section (pricing table + task costs)
  - [ ] Hardware Local section (GPU tables + VRAM matrix)
  - [ ] Cost Comparison section (task scenarios)
  - [ ] User Profiles section
  - [ ] Conclusions section
- [ ] Run Hallmark slop test (69 gates)
- [ ] Self-critique + stamp

## Phase 4: Deploy
- [ ] Commit `index.html` + `tokens.css` + `openspec/`
- [ ] Push to `main`
- [ ] Activate GitHub Pages
- [ ] Verify deploy with `curl`
- [ ] Archive OpenSpec change
