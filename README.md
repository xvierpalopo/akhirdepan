# akhirdepan v2.5

Skill SOP untuk Claude Code & Antigravity: membuat, mendesain ulang, dan mengaudit halaman web/UI/aplikasi frontend dengan standar anti-AI-slop, tipografi Top 3, fisika motion, UX ergonomis, zero debug leakage, copy budget, routing MCP gratis, serta guardrail produksi/legal. Otomatis mengaktifkan mode `ponytail`.

Baru di v2.5: integrasi opsional `ui-ux-pro-max` (design system offline → `design-system/<slug>/MASTER.md`, `akhirdepan` tetap override untuk font/copy/motion/FigCraft/ponytail), galeri inspirasi tambahan (`awwwards.com`, `dribbble.com`, `21st.dev`), ritme motion per section dengan `motion/react`, dan butir resilient text/IME di UX hacks. Sebelumnya: Async Asset Prompt Handoff (v2.4), multi-source inspiration dan aset sementara easy-swap (v2.3).

Skill pendamping opsional: `ui-ux-pro-max` dan 5 skill Vercel (`vercel-react-best-practices`, `vercel-optimize`, `deploy-to-vercel`, `vercel-react-view-transitions`, `vercel-composition-patterns`).

## Struktur

```
akhirdepan/
├── SKILL.md            # SOP 4 tahap + Definition of Done (<100 baris)
└── references/         # dibaca bertahap (progressive disclosure)
    ├── mcp-routing-protocol.md
    ├── typography-and-art-direction.md
    ├── ui-anti-slop.md
    ├── copywriting-and-whitespace.md
    ├── ux-psychology-and-hacks.md
    ├── motion-choreography.md
    └── production-and-legal-guardrails.md
```

## Install

```bash
git clone https://github.com/xvierpalopo/akhirdepan.git ~/dev/akhirdepan

# Antigravity
mkdir -p ~/.gemini/config/skills
ln -s ~/dev/akhirdepan ~/.gemini/config/skills/akhirdepan

# Claude Code
mkdir -p ~/.claude/skills
ln -s ~/dev/akhirdepan ~/.claude/skills/akhirdepan
```

Opsional, `ui-ux-pro-max` (butuh `python3`; berjalan offline):

```bash
npx ui-ux-pro-max-cli init --ai antigravity --global   # -> ~/.agents/skills/ui-ux-pro-max
ln -s ../../.agents/skills/ui-ux-pro-max ~/.claude/skills/ui-ux-pro-max
```

Panggil dengan `/akhirdepan`.
