# akhirdepan v2.8

Skill SOP untuk Claude Code & Antigravity: membuat, mendesain ulang, dan mengaudit halaman web/UI/aplikasi frontend dengan standar anti-AI-slop, tipografi Top 3, fisika motion, UX ergonomis, zero debug leakage, copy budget, routing MCP gratis, serta guardrail produksi/legal. Otomatis mengaktifkan mode `ponytail`.

Baru di v2.8: **aset 3D/visual/media dipindah ke skill `visualkan`** (`4A/4B/4C`, Multi-Asset Prompt Pack, Inline Priority Batch, True 3D, ComfyUI lokal opsional); **urutan otoritas** `CLAUDE.md`/`AGENTS.md` proyek > `akhirdepan` > skill UI lain, dengan font Top 3, token, `shadcn-ui`/Tailwind, `ui-ux-pro-max --persist`, dan `motion/react` menjadi **default** bila proyek belum punya design system; **hook `manusiakan`** (Tahap 2.1 dan 4.3) dengan jaminan kutip/elipsis tipografis UI tetap utuh; pengecualian ComfyUI lokal pada larangan otomasi web-chat AI.

Sebelumnya: v2.7 (aset 3D jujur `4A/4B/4C`, Inline Priority Batch, Light/Dark parity + scroll sweep, fallback browser galeri JS-heavy); Creative Kickoff Menu, Multi-Asset Prompt Pack, Living & Reactive Motion, kompresi `references/` (v2.6); ui-ux-pro-max & galeri tambahan (v2.5); Async Asset Prompt Handoff (v2.4); multi-source inspiration (v2.3).

Skill pendamping opsional: `visualkan`, `manusiakan`, `ingatindong`, `ui-ux-pro-max` dan 5 skill Vercel (`vercel-react-best-practices`, `vercel-optimize`, `deploy-to-vercel`, `vercel-react-view-transitions`, `vercel-composition-patterns`).

## Struktur

```
akhirdepan/
├── SKILL.md            # SOP 5 tahap (0–4) + Definition of Done (<100 baris)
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
