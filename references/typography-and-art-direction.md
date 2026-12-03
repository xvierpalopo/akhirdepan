# Tipografi & Art Direction

## 1. Font Top 3 (Default-First + Theme Escape Hatch)

**Default bila proyek belum menetapkan font.** Jika `CLAUDE.md`/`AGENTS.md` proyek mendefinisikan font/skala tipe, pakai itu; aturan self-host, `size-adjust`, dan maks bobot tetap berlaku.

Pilih **satu** sesuai karakter project. Font `MASTER.md` (`ui-ux-pro-max`) atau pairing lain **hanya** bila tema kuat tak cocok sans bersih (luxury/heritage serif, editorial, brutalist, dev-terminal); tetap **self-host** dan beri **1 kalimat alasan di chat**.

**Self-host selalu:** `.woff2`, `font-display: swap`, `<link rel="preload">` bobot hero, subset Latin + Latin-Ext; tanpa CDN pihak ketiga.

| # | Font | Stack | Cocok untuk |
| :-- | :-- | :-- | :-- |
| 1 | **Helvetica** | `"Helvetica Neue", Helvetica, "Inter", Arial, sans-serif` | Netral, presisi, korporat/utilitas, dashboard, produk teknis. Self-host `Inter` sebagai fallback non-Apple (metrik presisi di Windows/Android). |
| 2 | **Montserrat** | `"Montserrat", "Inter", system-ui, sans-serif` | Display/heading geometris tegas; brand berkarakter kuat. |
| 3 | **Poppins** | `"Poppins", "Inter", system-ui, sans-serif` | Brand ramah, UI bersih, produk konsumen modern. |

- Maks 2 bobot heading + 2 bobot body (mis. 400/600 atau 500/700).
- `size-adjust` / `ascent-override` pada `@font-face` fallback → CLS nol.
- Font pelengkap (mis. serif editorial) hanya bila brief menuntut; self-host; hanya aksen (pull quote, angka besar), bukan body.

## 2. Kontras & Skala

- Heading: `line-height: 0.95–1.1`, `letter-spacing: -0.02em`. Body: `1.5–1.65`, tracking normal.
- Skala fluid `clamp()` (rasio 1.2–1.333); hero dominan tapi CTA tetap above the fold.
- Angka tabel/harga: `font-variant-numeric: tabular-nums`.
- Palet: **off-black** (`#0F0E0C`–`#1A1816`) + **warm paper** (`#F6F3EC`–`#FAF8F3`); hindari `#000`/`#fff` mentah. Maks 3 warna brand ([ui-anti-slop.md](./ui-anti-slop.md)); kontras teks min WCAG AA.
- Wajib **satu hero centerpiece** (produk, komposisi tipografi, ilustrasi matang, scene 3D/canvas); satu fokus per layar.

## 3. Mode A / B (dipilih di Tahap 0, dicatat di chat, bukan UI)

**Mode A — Sharp Business / Utility** (default bisnis, SaaS, layanan, dashboard): bersih, konversi tinggi, terpindai 5 detik; satu CTA primer per viewport, motion halus-fungsional; hero = headline + visual produk nyata/komposisi grafis rapi.

**Mode B — Creative / Editorial Showcase** (portofolio, brand kreatif, peluncuran, atau user minta inspirasi; setara MotionSites):
- Boleh: display editorial tebal, hero full-bleed, pinned scroll storytelling, layering 3D/canvas.
- Syarat: 60fps (`transform`/`opacity`), satu konsep kohesif, hormati `prefers-reduced-motion`, bebas klise AI slop, terbaca di mobile; maks 1–2 signature effect ([motion-choreography.md](./motion-choreography.md); Living Motion Bagian E berlaku).
- Jalankan SOP Live Inspiration ([mcp-routing-protocol.md](./mcp-routing-protocol.md)); **multi-source:** 2–3 galeri berbeda → satu arah orisinal.

## 4. Checklist

- [ ] Font Top 3 (atau escape hatch + alasan 1 kalimat), self-host, preload hero, fallback `size-adjust`.
- [ ] Heading `0.95–1.1` / `-0.02em`; body nyaman.
- [ ] Tanpa `#000`/`#fff` mentah; off-black + warm paper.
- [ ] Satu hero centerpiece; Mode A/B dipilih sadar.
