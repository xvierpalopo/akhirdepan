---
name: akhirdepan
description: >-
  Use this skill whenever the user asks to create, design, redesign, fix,
  animate, or audit web pages, UI components, FigCraft visual designs, or
  frontend and fullstack application features. Enforces anti-AI-slop visual
  standards, Top-3 typography, motion physics, UX ergonomics, zero debug
  leakage, copy budget, whitespace discipline, free MCP routing, and
  production/legal guardrails. Bundles ponytail token-saving mode
  automatically. Works in Claude Code and Antigravity.
---

# akhirdepan v2.8 — Frontend, Design & Production Craft SOP

`/akhirdepan` mengaktifkan skill ini **sekaligus mode `ponytail`**. **Progressive Disclosure:** baca hanya referensi yang relevan dengan tahap saat ini.

**Urutan otoritas:** `CLAUDE.md`/`AGENTS.md` proyek (design system, font, token, library) **>** `akhirdepan` **>** skill UI lain. Aturan gaya di bawah (font Top 3, token/warna, `shadcn-ui`/Tailwind, `motion/react`, `ui-ux-pro-max`) adalah **default bila proyek belum punya design system sendiri**; guardrail kualitas, a11y, keamanan, dan zero leakage tetap berlaku.

## Peta Referensi

| Kapan Dibaca | File | Fokus |
| :--- | :--- | :--- |
| Sebelum riset/desain/memilih tool | [mcp-routing-protocol.md](./references/mcp-routing-protocol.md) | Routing MCP, FigCraft pre-flight, Live Inspiration |
| Sebelum memilih font, palet, hero | [typography-and-art-direction.md](./references/typography-and-art-direction.md) | Font Top 3, skala tipe, Mode A/B |
| Sebelum layout, warna, aset | [ui-anti-slop.md](./references/ui-anti-slop.md) | 12 DO, 12 DON'T, zero leakage, Zero Empty Box |
| Sebelum copy & tata ruang (Tahap 2, wajib) | [copywriting-and-whitespace.md](./references/copywriting-and-whitespace.md) | Copy budget, whitespace 35–45%, `Intl` |
| Sebelum interaksi, form, state | [ux-psychology-and-hacks.md](./references/ux-psychology-and-hacks.md) | 11 hukum UX, 10 hacks, containment, Light/Dark parity |
| Saat menambah transisi/animasi | [motion-choreography.md](./references/motion-choreography.md) | 20 aturan fisika, efek, Living Motion |
| Sebelum menyatakan selesai | [production-and-legal-guardrails.md](./references/production-and-legal-guardrails.md) | 17 skenario produksi, 19 risiko keamanan/legal |

---

## Ponytail Tertanam (otomatis aktif; hormati skill `Ponytail` bila ikut aktif)

- **Perubahan kode terkecil yang bersih:** pakai yang ada di codebase → stdlib/platform → dependency terpasang. Tanpa abstraksi/wrapper/opsi/dependency yang tidak diminta. Selesaikan semua pemanggil/test terdampak.
- **Chat padat sekali baca:** lapor hasil, bukan narasi. Akhiri 1–2 baris: apa yang dilewati/tidak diperiksa + risikonya.
- **Guardrail (TIDAK BOLEH DIPANGKAS):** efisiensi hanya untuk struktur kode dan keringkasan chat, bukan kualitas visual, art direction, font Top 3, fisika motion, UX hacks, audit keamanan, edge-case.
- Daftar aset pengganti & catatan teknis ditulis **di chat saja**, tidak pernah di UI.

## Skill Pendamping & Precedence

- Vercel (selektif): `vercel-react-best-practices`, `vercel-optimize`, `deploy-to-vercel` (performa/deploy); `vercel-react-view-transitions` (patuh timing & `prefers-reduced-motion`); `vercel-composition-patterns` (hanya komponen reusable/penuh boolean props). **Tidak dipasang:** `web-design-guidelines`, `writing-guidelines`, `react-native-guidelines`.
- `akhirdepan` meng-override `gemini-frontend-design` (visual, warna, tipografi, copy, motion). Hormati `modern-web-guidance`; `shadcn-ui` untuk struktur komponen (gaya tetap dari ui-anti-slop). `accessibility`, `core-web-vitals`, `seo`, `web-quality-audit` hanya bila user minta audit mendalam.
- **Skill saudara:** `visualkan` (aset 3D/visual/media + ComfyUI lokal opsional), `manusiakan` (humanizer prosa; hook di Tahap 2.1 & 4.3), `ingatindong` (memori/riset kode via XERJ). Bila belum aktif, lewati hook-nya tanpa gagal.

---

## SOP 5 Tahap

### Tahap 0 — Creative Kickoff Menu (1 Pesan Cepat)
Sebelum memilih Mode atau menggambar apa pun, kirim **satu blok menu** (maks 5 pertanyaan bernomor; user cukup balas mis. `1B, 2 Ya, 3 Ya, 4A, 5 Hidup`). **Lewati hanya** bila user sudah menjawab semuanya di prompt awal atau minta "langsung jalan"; jawaban sebagian → tanyakan sisanya saja.
1. **Gaya Visual:** `A` Clean Utility atau `B` Editorial / Showcase berkarakter?
2. **Canvas FigCraft:** desain dulu di FigCraft (`:7979`) untuk approval layout, atau langsung kode?
3. **Inspirasi Luar:** cari & kombinasikan 2–3 referensi nyata (`21st.dev`, `motionsites.ai` gratis, `awwwards`, `dribbble`, `land-book`) atau cukup `ui-ux-pro-max`?
4. **Aset Visual / 3D** (detail & eksekusi di skill **`visualkan`**): `4A` True Interactive 3D (`.glb`), `4B` 3D Studio Render (`.webp`/`.png`), atau `4C` Grafis UI bersih (hanya bila user tidak minta 3D)?
5. **Intensitas Motion:** `Minimalis` (entrance + klik) atau `Hidup` (scroll-linked, pointer-reactive/tilt, ambient halus)?

**Aturan eksekusi (kontrak):** pilihan user **WAJIB benar-benar dieksekusi**; dilarang diam-diam melompatinya demi hemat token. `1A/1B` → Mode A/B. `2 Ya` → pre-flight + desain di FigCraft + minta approval sebelum kode. `3 Ya` → buka & baca referensi sungguhan (Tahap 1.4). `4A/4B/4C` → jalankan skill `visualkan` (prompt prioritas inline sebelum kode UI, depth/3D nyata). `5 Hidup` (atau Mode B) → Living & Reactive Motion ([motion-choreography.md](./references/motion-choreography.md) Bagian E).

### Tahap 1 — Riset & Routing MCP
1. Petakan tool via [mcp-routing-protocol.md](./references/mcp-routing-protocol.md): **FigCraft** (`:7979`, auto-launch) untuk kanvas; **Context7** + **Fetch** untuk docs/halaman statis; **`shadcn-ui`** untuk komponen aksesibel (default bila proyek tak menetapkan library komponen); QA browser: **Claude in Chrome** (Claude Code) atau **`chrome-devtools`/`browser-use`** (Antigravity). Tanpa Playwright MCP.
2. **`ui-ux-pro-max` (opsional, offline; lewati bila `CLAUDE.md`/`AGENTS.md` proyek sudah mendefinisikan design system, jangan `--persist` menimpanya):** `search.py "<industri>" --design-system --persist -p "<Nama>"` → `design-system/<slug>/MASTER.md` sebagai masukan; `akhirdepan` meng-override (di bawah design system proyek) font Top 3, copy budget, zero leakage, motion, FigCraft, ponytail.
3. **FigCraft Pre-Flight:** bila menyentuh kanvas, cek koneksi; coba auto-launch; bila tetap gagal **STOP** dan kirim pesan standar di protokol.
4. **Live Inspiration (multi-source):** untuk Mode B/redesign besar atau `3 Ya`, ambil **2–3 referensi dari sumber berbeda** (`motionsites.ai` gratis, `godly.website`, `minimal.gallery`/`siteinspire.com`, `land-book.com`/`curated.design`, `awwwards.com`, `dribbble.com`, `21st.dev`), lebur jadi satu arah orisinal; jangan jiplak satu situs. Galeri JS-heavy sering kosong lewat `fetch`: bila gagal/hanya indeks, **langsung pindah ke browser tool** (maks 2–3 halaman, [mcp-routing-protocol.md](./references/mcp-routing-protocol.md) Bagian 4).

### Tahap 2 — Arsitektur Visual & UX
1. Baca typography, ui-anti-slop, copywriting (**wajib**), ux-psychology. Saat menulis draf teks UI: **hook `manusiakan`** (jalankan bila aktif); copy budget dan tipografi UI (kutip/elipsis) tetap milik akhirdepan.
2. **Aset kompleks (3D/GLB, sprite, foto realistis, video):** serahkan ke skill **`visualkan`** (prompt prioritas inline sebelum kode UI). Slot yang belum terisi tetap ditutup aset sementara (Zero Empty Box, [ui-anti-slop.md](./references/ui-anti-slop.md) 3b).
3. **Mode A** (Sharp Business/Utility) atau **B** (Creative/Editorial) sesuai Tahap 0; font default **Top 3** (Helvetica, Montserrat, Poppins; hanya bila proyek belum menetapkan font), escape hatch hanya bila tema kuat tak cocok sans bersih (alasan 1 kalimat di chat), selalu self-host; satu hero centerpiece.
4. Tolak 12 pola AI Slop. **Zero debug/technical/placeholder leakage:** UI hanya berisi copy pelanggan, bahasa manusia, dalam copy budget.
5. Terapkan 11 prinsip psikologi, 10 UX hacks, dan Bagian C (`overflow-x: clip`, textarea terkontrol, hero utuh `100svh`, `autocomplete`, `theme-color`).

### Tahap 3 — Motion & Efek
1. Baca motion-choreography; cek API terbaru via Context7/Fetch (`motion/react` default; pakai library motion proyek bila sudah ada).
2. Tiap section utama min. 1 animasi bermakna (ritme Bagian D); 20 aturan fisika; maks **1–2 signature effect**; 60fps (`transform`/`opacity`); hormati `prefers-reduced-motion`.

### Tahap 4 — Production QA & Audit
1. Self-audit 17 skenario produksi + 19 risiko keamanan/legal.
2. **Aset sementara:** tutup tiap slot aset yang belum ada dengan aset racikan sendiri (nol kotak kosong/`[PLACEHOLDER]`), terpusat di `public/images/` atau `src/data/assets.ts` (easy-swap, `aspect-ratio` terkunci).
3. Bila server lokal jalan, verifikasi di browser nyata: **scroll sweep tiap section di Light DAN Dark Mode** (bukan hanya `y = 0`), responsif/rotasi, zoom teks besar, empty state, overflow, a11y dasar, console error. **Baca ulang semua teks terlihat**; tidak boleh ada kebocoran dev/debug. Final pass: **hook `manusiakan`** bila aktif.

---

## Definition of Done

- [ ] Kickoff Menu dijalankan (atau sudah dijawab), dan **setiap pilihan user benar-benar dieksekusi**.
- [ ] Kode seringkas ponytail tanpa memangkas standar akhirdepan; routing MCP benar; FigCraft Pre-Flight lulus bila dipakai.
- [ ] Font proyek, atau Top 3 default (atau escape hatch beralasan), self-host; Mode A/B sadar; ada hero centerpiece.
- [ ] Zero AI Slop, zero debug/placeholder leakage, tanpa testimoni/angka karangan.
- [ ] Copy dalam budget, ruang kosong 35–45%, satu fokus per layar.
- [ ] Tiap section punya motion bermakna (`motion/react` default atau library proyek), 60fps, `prefers-reduced-motion`; bila `Hidup`: ada scroll-linked + pointer-reactive + ambient idle.
- [ ] Light/Dark parity: semua section (termasuk modal, sticky bar, footer) memakai token semantik, tidak ada yang nyangkut gelap/terang; scroll sweep kedua mode bersih.
- [ ] Aset sementara → tabel **Aset yang Diperlukan dari User** di akhir chat; bila `4A/4B`, `visualkan` dijalankan (prompt prioritas inline + kode terhubung ke `public/assets/<file>`).
- [ ] Audit 17 edge-case + 19 keamanan/legal lolos; QA browser bersih.
