# akhirdepan v2.4

Skill SOP untuk Claude Code & Antigravity: membuat, mendesain ulang, dan mengaudit halaman web/UI/aplikasi frontend dengan standar anti-AI-slop, tipografi Top 3, fisika motion, UX ergonomis, zero debug leakage, copy budget, routing MCP gratis, serta guardrail produksi/legal. Otomatis mengaktifkan mode `ponytail`.

Baru di v2.4: Async Asset Prompt Handoff (Asset Prompt Pack lebih awal, wiring zero-rework ke path drop-in, kerja paralel) dan larangan otomasi web chat AI ber-login. Sebelumnya (v2.3): sintesis inspirasi multi-sumber dan aset sementara easy-swap.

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

Panggil dengan `/akhirdepan`.
