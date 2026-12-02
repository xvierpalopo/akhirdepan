---
name: akhirdepan
description: >-
  Use this skill whenever the user asks to create, design, redesign, fix,
  animate, or audit web pages, UI components, FigCraft visual designs, or
  frontend and fullstack application features. Enforces anti-AI-slop visual
  standards, Top-3 typography, motion physics, UX ergonomics, zero debug
  leakage, copy budget, whitespace discipline, free MCP routing, and production/legal guardrails. Bundles
  ponytail token-saving mode automatically. Works in Claude Code and Antigravity.
---

# akhirdepan v2.2 — Frontend, Design & Production Craft SOP

Satu panggilan (`/akhirdepan`) mengaktifkan skill ini **sekaligus mode `ponytail`**. Arsitektur **Progressive Disclosure**: baca hanya referensi yang relevan dengan tahap kerja saat ini.

## Peta Referensi

| Kapan Dibaca | File | Fokus |
| :--- | :--- | :--- |
| Sebelum riset/desain/memilih tool | [mcp-routing-protocol.md](./references/mcp-routing-protocol.md) | Routing MCP Claude Code & Antigravity, FigCraft pre-flight, Live Inspiration |
| Sebelum memilih font, palet, hero | [typography-and-art-direction.md](./references/typography-and-art-direction.md) | Font Top 3, skala tipe, Mode A/B |
| Sebelum layout, warna, copy | [ui-anti-slop.md](./references/ui-anti-slop.md) | 12 DO, 12 DON'T, zero debug/technical leakage |
| Sebelum menulis copy & menata ruang (Tahap 2, wajib) | [copywriting-and-whitespace.md](./references/copywriting-and-whitespace.md) | Copy budget, bahasa manusia, whitespace 35–45%, format `Intl` |
| Sebelum interaksi, form, state | [ux-psychology-and-hacks.md](./references/ux-psychology-and-hacks.md) | 11 hukum psikologi, 10 UX hacks, layout containment & browser polish |
| Saat menambah transisi/animasi | [motion-choreography.md](./references/motion-choreography.md) | 20 aturan fisika, efek dasar & signature |
| Sebelum menyatakan selesai | [production-and-legal-guardrails.md](./references/production-and-legal-guardrails.md) | 17 skenario produksi, 19 risiko keamanan/legal |

---

## Ponytail Tertanam (otomatis aktif; hormati skill `Ponytail` bila ikut aktif)

- **Perubahan kode terkecil yang bersih:** pakai yang sudah ada di codebase, lalu stdlib/platform, lalu dependency terpasang. Tanpa abstraksi, wrapper, opsi, atau dependency yang tidak diminta. Selesaikan semua pemanggil/test yang terdampak.
- **Chat padat sekali baca:** lapor hasil, bukan narasi. Akhiri dengan 1–2 baris: apa yang dilewati/tidak diperiksa dan risikonya.
- **Guardrail (TIDAK BOLEH DIPANGKAS):** efisiensi ini hanya untuk struktur kode dan keringkasan chat. Dilarang memangkas kualitas visual, art direction, font Top 3, fisika motion, UX hacks, audit keamanan, maupun edge-case. Itu bukan "over-engineering".
- Daftar aset yang perlu diganti klien dan catatan teknis ditulis **di chat saja**, tidak pernah di UI.

## Skill Vercel Pendamping (selektif, hanya bila relevan)

- `vercel-react-best-practices`, `vercel-optimize`, `deploy-to-vercel`: performa dan deploy React/Next.js/Vercel.
- `vercel-react-view-transitions`: transisi rute/halaman, tetap patuh timing dan `prefers-reduced-motion` di [motion-choreography.md](./references/motion-choreography.md).
- `vercel-composition-patterns`: hanya untuk komponen yang benar-benar reusable atau penuh boolean props; komponen sederhana tetap YAGNI.
- Sengaja **tidak dipasang**: `web-design-guidelines`, `writing-guidelines`, `react-native-guidelines` (bentrok dengan akhirdepan).

## Precedence Global Skills

- `akhirdepan` meng-override `gemini-frontend-design` untuk visual, warna, tipografi, copy, dan motion.
- Hormati `modern-web-guidance` (API web modern) dan gunakan `shadcn-ui` untuk struktur komponen, dengan gaya tetap dari [ui-anti-slop.md](./references/ui-anti-slop.md).
- Delegasikan ke `accessibility`, `core-web-vitals`, `seo`, `web-quality-audit` hanya bila user meminta audit mendalam topik tersebut.

---

## SOP 4 Tahap

### Tahap 1 — Riset & Routing MCP
1. Petakan tool sesuai [mcp-routing-protocol.md](./references/mcp-routing-protocol.md):
   - **FigCraft MCP** (`:7979`, auto-launch) untuk desain/kanvas.
   - **Context7** + **Fetch** untuk dokumentasi library dan halaman statis.
   - **`shadcn-ui`** untuk struktur komponen aksesibel.
   - Browser/QA: **Claude in Chrome** (Claude Code) atau **`chrome-devtools` / `browser-use`** (Antigravity). Tanpa Playwright MCP.
2. **`ui-ux-pro-max` (opsional, offline):** `search.py "<industri>" --design-system --persist -p "<Nama>"` → `design-system/<slug>/MASTER.md` sebagai masukan. `akhirdepan` meng-override untuk font Top 3, copy budget, zero leakage, motion, FigCraft, ponytail.
3. **FigCraft Pre-Flight:** jika task menyentuh kanvas, cek koneksi dulu; coba auto-launch; bila tetap gagal, **STOP** dan kirim pesan standar di protokol.
4. **Live Inspiration (multi-source):** untuk Mode B/redesign besar, ambil **2–3 referensi dari sumber berbeda** (`motionsites.ai` gratis, `godly.website`, `minimal.gallery`/`siteinspire.com`, `land-book.com`/`curated.design`, `awwwards.com`, `dribbble.com`, `21st.dev`), lebur kekuatan masing-masing jadi satu arah orisinal; jangan jiplak satu situs. Maks 2–3 referensi per task (hemat kuota).

### Tahap 2 — Arsitektur Visual & UX
1. Baca [typography-and-art-direction.md](./references/typography-and-art-direction.md), [ui-anti-slop.md](./references/ui-anti-slop.md), [copywriting-and-whitespace.md](./references/copywriting-and-whitespace.md) (**wajib**), dan [ux-psychology-and-hacks.md](./references/ux-psychology-and-hacks.md).
2. **Aset kompleks (3D/GLB, sprite, foto realistis, video):** keluarkan **Asset Prompt Pack** (format, prompt Inggris siap salin, path drop-in) di awal build lalu lanjut coding; wiring ke path itu dengan fallback ringan. Dilarang mengotomasi web chat AI ber-login.
3. Pilih **Mode A** (Sharp Business/Utility) atau **Mode B** (Creative/Editorial Showcase); font default **Top 3** (Helvetica, Montserrat, Poppins), escape hatch hanya bila tema kuat tak cocok sans bersih (alasan 1 kalimat di chat), selalu self-host; satu hero centerpiece.
4. Tolak 12 pola AI Slop. **Zero debug/technical/placeholder leakage:** UI hanya berisi copy untuk pelanggan, dalam bahasa manusia dan di dalam copy budget.
5. Terapkan 11 prinsip psikologi, 10 UX hacks, dan Bagian C (`overflow-x: clip`, textarea terkontrol, hero utuh dalam `100svh`, `autocomplete`, `theme-color`).

### Tahap 3 — Motion & Efek
1. Baca [motion-choreography.md](./references/motion-choreography.md); cek API animasi terbaru via Context7/Fetch.
2. Pakai `motion/react` (cek API via Context7); tiap section utama punya min. 1 animasi bermakna (ritme per section di Bagian D).
3. Patuhi 20 aturan fisika UI; maksimal **1–2 signature effect**, 60fps (`transform`/`opacity`), hormati `prefers-reduced-motion`.

### Tahap 4 — Production QA & Audit
1. Self-audit terhadap 17 skenario produksi dan 19 risiko keamanan/legal di [production-and-legal-guardrails.md](./references/production-and-legal-guardrails.md).
2. **Aset sementara:** tutup tiap slot aset yang belum ada dengan aset racikan sendiri (nol kotak kosong/`[PLACEHOLDER]`), terpusat di `public/images/` atau `src/data/assets.ts` (easy-swap, `aspect-ratio` terkunci).
3. Jika server lokal berjalan, verifikasi di browser nyata: dark mode, responsif/rotasi, zoom teks besar, empty state, overflow, a11y dasar, console error. **Baca ulang seluruh teks yang terlihat** dan pastikan tidak ada kebocoran dev/debug.

---

## Definition of Done

- [ ] Kode seringkas ponytail, tanpa memangkas standar akhirdepan.
- [ ] Routing MCP benar per platform; FigCraft Pre-Flight lulus bila dipakai; `MASTER.md` ui-ux-pro-max (bila dipakai) tidak melanggar precedence akhirdepan.
- [ ] Font Top 3 (atau escape hatch beralasan) self-host; Mode A/B dipilih sadar; ada hero centerpiece.
- [ ] Zero AI Slop, zero debug/technical/placeholder leakage, tanpa testimoni/angka karangan.
- [ ] Copy dalam budget, bahasa manusia, ruang kosong 35–45%, satu fokus per layar.
- [ ] UX hacks tertanam; tiap section punya motion bermakna (`motion/react`), 60fps, menghormati `prefers-reduced-motion`.
- [ ] Jika memakai aset sementara: tabel **Aset yang Diperlukan dari User** (slot, arahan visual, rasio/resolusi min, path pengganti) ada di akhir chat, bukan di UI.
- [ ] Aset kompleks: Asset Prompt Pack sudah dikirim, kode terhubung ke path drop-in (zero-rework), tanpa otomasi web chat AI.
- [ ] Audit 17 edge-case + 19 keamanan/legal lolos; QA browser bersih.
