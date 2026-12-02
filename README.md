# akhirdepan v2.6

Skill SOP untuk Claude Code & Antigravity: membuat, mendesain ulang, dan mengaudit halaman web/UI/aplikasi frontend dengan standar anti-AI-slop, tipografi Top 3, fisika motion, UX ergonomis, zero debug leakage, copy budget, routing MCP gratis, serta guardrail produksi/legal. Otomatis mengaktifkan mode `ponytail`.

Baru di v2.6: **Tahap 0 — Creative Kickoff Menu** (5 pertanyaan cepat: gaya, FigCraft, inspirasi, aset 3D, intensitas motion; pilihan user wajib dieksekusi), **Multi-Asset 3D Prompt Pack** (3–5+ aset, `ASSETS_PROMPTS.md`, zero-rework wiring ke `public/assets/`), **Living & Reactive Motion** (scroll-linked, pointer-reactive, ambient idle), dan kompresi 7 file `references/` (~71 KB → <42 KB) tanpa membuang aturan. Sebelumnya: ui-ux-pro-max & galeri tambahan (v2.5), Async Asset Prompt Handoff (v2.4), multi-source inspiration (v2.3).

Skill pendamping opsional: `ui-ux-pro-max` dan 5 skill Vercel (`vercel-react-best-practices`, `vercel-optimize`, `deploy-to-vercel`, `vercel-react-view-transitions`, `vercel-composition-patterns`).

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
