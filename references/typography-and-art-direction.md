# Tipografi & Art Direction (v2)

Baca sebelum memilih font, skala tipe, palet, atau komposisi hero. Berlaku untuk Claude Code dan Antigravity.

---

## 1. Font Prioritas Utama (Top Tier 1–3)

**Default-First with Theme Escape Hatch:** Top 3 adalah default utama untuk mayoritas web modern/clean/bisnis; pilih **satu** sesuai karakter project. Font rekomendasi `MASTER.md` (`ui-ux-pro-max`) atau pairing lain **hanya boleh** bila tema project secara kuat tidak cocok dengan sans-serif bersih (mis. luxury/heritage serif, editorial, brutalist, dev-terminal). Setiap keluar dari Top 3: tetap **self-host**, dan jelaskan dalam **1 kalimat di laporan chat** mengapa tema itu butuh font alternatif.

Selalu **self-host** (`.woff2`, `font-display: swap`, `<link rel="preload">` untuk bobot hero, subset Latin + Latin-Ext). Jangan memuat dari CDN pihak ketiga.

| # | Font | Stack | Cocok untuk |
| :-- | :-- | :-- | :-- |
| 1 | **Helvetica** | `"Helvetica Neue", Helvetica, "Inter", Arial, sans-serif` | Netral, presisi, korporat/utilitas, dashboard, produk teknis. Self-host `Inter` sebagai fallback non-Apple agar metrik tetap presisi di Windows/Android. |
| 2 | **Montserrat** | `"Montserrat", "Inter", system-ui, sans-serif` | Display/heading geometris tegas dan modern; brand yang butuh karakter kuat. |
| 3 | **Poppins** | `"Poppins", "Inter", system-ui, sans-serif` | Brand ramah, UI bersih, produk konsumen modern. |

- Maksimal 2 bobot heading + 2 bobot body per halaman (mis. 400/600, atau 500/700).
- Pasang `size-adjust` / `ascent-override` pada `@font-face` fallback agar CLS tetap nol saat font berganti.
- Pairing dengan font pelengkap (mis. serif editorial) **hanya** jika brief atau referensi blueprint menuntut karakter editorial/serif tertentu. Tetap self-host, dan font pelengkap hanya untuk aksen (pull quote, angka besar), bukan body.

## 2. Kontras & Skala Modern

- Heading tegas: `line-height: 0.95–1.1`, `letter-spacing: -0.02em`. Body: `line-height: 1.5–1.65`, tracking normal.
- Skala fluid dengan `clamp()` (rasio 1.2–1.333); hero cukup besar untuk mendominasi tetapi CTA tetap di atas lipatan.
- Angka tabel/harga memakai `font-variant-numeric: tabular-nums`.
- Palet bernuansa: **off-black** (mis. `#0F0E0C`–`#1A1816`) dan **warm paper** (mis. `#F6F3EC`–`#FAF8F3`). Hindari `#000` / `#fff` mentah yang terasa steril. Tetap maksimal 3 warna brand (lihat [ui-anti-slop.md](./ui-anti-slop.md)); kontras teks minimal WCAG AA.
- Wajib ada **satu hero centerpiece** visual yang kuat (produk, komposisi tipografi, ilustrasi matang, atau scene 3D/canvas). Satu fokus per layar, bukan beberapa elemen yang bersaing.

## 3. Dua Mode Desain

Pilih mode di awal berdasarkan brief; tulis pilihannya di laporan chat (bukan di UI).

**Mode A — Sharp Business / Utility** (default untuk bisnis, SaaS, layanan, dashboard)
- Bersih, konversi tinggi, cepat dipindai dalam 5 detik.
- Hierarki jelas, satu CTA primer per viewport, motion halus dan fungsional.
- Hero: headline + visual produk nyata/komposisi grafis rapi.

**Mode B — Creative / Editorial Showcase** (setara MotionSites; untuk portofolio, brand kreatif, peluncuran, atau saat user meminta inspirasi)
- Boleh: display editorial tebal, hero full-bleed, pinned scroll storytelling, layering 3D/canvas.
- Syarat mutlak: 60fps (animasikan `transform`/`opacity` saja), kohesif satu konsep, hormati `prefers-reduced-motion`, bebas klise AI slop, dan tetap terbaca di mobile.
- Maksimal 1–2 signature effect (lihat [motion-choreography.md](./motion-choreography.md)).
- Sebelum merancang, jalankan SOP Live Inspiration di [mcp-routing-protocol.md](./mcp-routing-protocol.md).
- **Multi-source:** padukan 2–3 referensi dari galeri berbeda (scroll/motion, komposisi/tipografi, whitespace/hierarki) menjadi satu arah orisinal; jangan bertumpu pada satu situs.

## 4. Checklist Cepat

- [ ] Font dari Top 3 (atau escape hatch tema + alasan 1 kalimat di chat), self-host, preload bobot hero, fallback ber-`size-adjust`.
- [ ] Heading `0.95–1.1` / `-0.02em`; body nyaman dibaca.
- [ ] Tanpa `#000`/`#fff` mentah; palet off-black + warm paper.
- [ ] Ada satu hero centerpiece; mode A/B dipilih sadar.
