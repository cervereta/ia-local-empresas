# Design — Landing Page "IA Local 2026"

## Technical decisions

### Architecture
- **Single file**: `index.html` — no build step, no dependencies, no npm
- **CSS**: All inline in `<style>` block with OKLCH custom properties
- **Fonts**: Google Fonts — load a technical monospace + refined body pairing
- **Responsive**: Mobile-first, 320/375/414/768 px breakpoints
- **No JS**: Pure HTML+CSS, zero JavaScript — page works on any browser

### Design system (delegated to Hallmark skill)
Hallmark will determine:
- **Macrostructure**: One of 21 named structures — likely Stat-Led, Long Document, or Workbench
- **Theme**: Technical tone — candidates are Terminal (monospace, phosphor accent) or Quiet (system-native, restrained)
- **Typography**: 2+1 font rule — display face + body face + optional monospace for data
- **Color**: OKLCH palette with CSS custom properties, paper band dark/mid
- **Spacing**: 4px scale with semantic names

### Anti-AI-slop constraints (hard floor)
- **No**: Inter font, violet-blue gradients, identical cards in a loop, particles, glow effects, "trusted by 50,000+ teams", hero illustration, fake browser chrome, invented metrics
- **Yes**: Real data from the report, technical tone, honest trade-offs, structural variety between sections, data tables with character

### Data presentation
- Tables for GPU specs (not cards — data belongs in tables)
- Callout boxes for conclusions
- Pros/cons columns for comparison sections
- Cost examples with real task scenarios (fine-tuning 7B, inference 70B)

### Sections (7)
1. **Hero** — headline, subtitle, no illustration
2. **AWS** — instance table, pricing models, enterprise pros/cons
3. **RunPod + Vast.ai** — pricing comparison, task-based costs, SME advantages
4. **Hardware Local** — consumer GPUs, VRAM requirements, RTX 4090 vs A100 vs H100
5. **Cost Comparison** — task scenarios: fine-tuning + inference
6. **Perfiles de Usuario** — empresa grande, PYME, freelance, investigador
7. **Conclusiones** — 6 key takeaways as callout cards

### Delivery
- GitHub Pages at `cervereta.github.io/ia-local-empresas/`
- Commit message: `🔥 Landing IA Local 2026 — diseño Hallmark + datos reales`
