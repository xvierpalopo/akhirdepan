# Visual & Copy — Anti-AI Slop

Checklist sebelum wireframe/layout/warna/tipografi/aset/copy. Setiap section lolos semua **DO**, bebas semua **DON'T**.

## Bagian 1 — STRICT DO

1. **Simple navigation:** terpindai 2 detik, maks 5–7 item level atas, label literal 1–2 kata ("Harga", "Kontak"); mobile: toggle jelas, fokus terjaga.
2. **Clear headings:** satu `<h1>`, `<h2>`/`<h3>` berurutan tanpa lompat level; ukuran/bobot/jarak langsung menampakkan struktur saat scroll cepat.
3. **Headline yang menyebut apa yang dikerjakan:** `<h1>` = produk, untuk siapa, hasil konkret, 1 kalimat. ✅ "Sistem Kasir & Inventori Multi-Cabang untuk Toko Ritel." ❌ "Empowering Next-Gen Commerce Excellence."
4. **Short, left-aligned copy:** blok 2–4 baris, `text-left`, `max-w-[65ch]`. Rata tengah hanya label ultra-singkat/header bila layout memaksa.
5. **Specific descriptions:** sebut apa yang dikerjakan, alurnya, atau output nyata; tanpa "cepat, aman, terpercaya" tanpa mekanisme.
6. **Clear CTA:** kata kerja spesifik ("Jadwalkan Demo 15 Menit", "Unduh Laporan PDF"); satu CTA primer per viewport/section.
7. **Visible contact:** bisnis/agensi/SaaS/layanan publik menampilkan kontak nyata (email, telepon/WA, alamat, jam layanan) di footer/halaman kontak.
8. **Real business photos:** utamakan foto nyata (produk, tim, lokasi, screenshot aktual); sebelum tersedia: visual relevan (foto berlisensi bebas, SVG/Canvas matang), bukan kotak kosong/stok murahan (Bagian 3).
9. **Real customer proof:** testimoni, logo klien, studi kasus hanya dari data nyata user; tanpa data: jangan mengarang, tanya user atau **hapus section** (catat di chat, tanpa penanda di halaman).
10. **Consistent spacing:** kelipatan 4/8px (`8, 16, 24, 32, 48, 64, 96`); jarak dalam grup < antar grup/section (Proximity).
11. **Only 3 brand colours** (di luar netral & semantik error/warning/success): **Primary** (identitas/brand ink), **Secondary/Surface** (kontras/struktur), **Accent** (1 warna untuk CTA utama & indikator aktif).
12. **One button style:** satu gaya utama (radius, padding, tinggi, bobot, hover/active seragam) + maks varian outline/ghost berhierarki lebih rendah.

## Bagian 2 — STRICT DON'T (Anti-AI Slop)

1. **Ikon campur-aduk:** jangan campur set (Lucide + Heroicons solid + emoji); 1 set, stroke seragam, ukuran proporsional.
2. **Centred paragraphs:** paragraf > 2 baris dilarang `text-center`.
3. **Giant hero text:** tanpa alasan editorial kuat dilarang `text-8xl`/`120px+` yang mendorong info & CTA keluar *above the fold*.
4. **Pill berlebihan:** jangan `rounded-full` untuk semua tombol/badge/tag/input/kartu; radius terukur (`6–10px`), pil hanya bila bagian bahasa desain.
5. **Random animations:** tanpa fungsi (navigasi/feedback/relasi spasial) dilarang `animate-bounce`, floating cards tanpa ujung, spinner dekoratif, entrance lambat di tiap paragraf (ambient idle satu centerpiece: [motion-choreography.md](./motion-choreography.md) Bagian E).
6. **Fake reviews:** dilarang testimoni karangan / avatar AI palsu ("Sarah Jenkins, CEO at TechFlow…").
7. **Fake statistics:** dilarang `99.9% Satisfaction`, `10,000+ Happy Users`, `500% ROI`, `4.9/5` tanpa sumber nyata dari user.
8. **Fake headlines:** dilarang buzzword kosong ("Unleash the Power of Synergy", "Revolutionize Your Future", "Next-Gen AI Solution for Everyone").
9. **Glowing/neon blur generik:** dilarang blob radial-gradient berpendar sebagai pengisi; kedalaman dari kontras tipografi, grid, border `1px`, elevasi wajar.
10. **Purple gradient klise:** dilarang ungu-biru-pink (`from-purple-600 via-indigo-500 to-cyan-400`) di background, `bg-clip-text`, border bercahaya, kecuali brand resmi user memintanya.
11. **Grid 3 kartu repetitif:** dilarang landing = deretan section 3 kartu identik; variasikan (daftar terstruktur, perbandingan 2 kolom, preview interaktif, tabel spesifikasi, asimetris fungsional).
12. **Section pengisi:** dilarang "Our Mission", "Why Choose Us" generik, "Newsletter" kosong; tiap section punya satu tujuan jelas.

## Bagian 3 — Zero Leakage, Zero Empty Box & Asset Prompt Pack

### 3a. Zero dev/debug/technical leakage
Layar harus terasa produk rilis untuk pelanggan. Dilarang tampil di UI:
- **Debug HUD:** koordinat kursor/pixel (`LOUPE X:529px Y:337px`), FPS, indikator breakpoint, overlay grid/baseline.
- **Label teknis/nama aturan:** `(TABULAR FIGURES)`, `(Tanpa Grid Kartu Klise)`, `CLS tetap 0`, `Rasio 3:2 (1200x800)`, `validasi on blur, anti-XSS`, nomor/nama checklist, nama font/token/class CSS, `TODO`/`Lorem`/`dummy`.
- **Placeholder mentah:** `[PLACEHOLDER: ...]`, kotak abu-abu bertuliskan apa pun. Tanpa hover/loupe/zoom pada kotak kosong.
- **Jargon di copy utama:** pakai bahasa hasil ("fokus kembali tajam"), bukan manual teknik; detail teknis hanya sekunder. Batas copy: [copywriting-and-whitespace.md](./copywriting-and-whitespace.md).
- Gate: baca ulang semua teks terlihat di browser; kalimat yang hanya bermakna bagi developer → hapus/tulis ulang.

### 3b. Zero Empty Box (aset belum ada)
1. Jangan sisakan kotak abu-abu, ikon gambar pecah, atau `[PLACEHOLDER]`.
2. Tutup tiap slot dengan **aset sementara buatan agent** selaras tema/palet/proporsi: SVG/diagram presisi, Canvas/WebGL ringan, komposisi editorial, atau foto bebas lisensi yang pasti termuat.
3. **Easy-Swap:** pusatkan di `public/images/` atau `src/data/assets.ts`, `aspect-ratio` terkunci; user cukup menimpa file.
4. **Laporan "Aset yang Diperlukan dari User"** wajib di akhir chat (bukan UI/komentar HTML/`alt`): tabel **Slot** | **Jenis & Arahan Visual** | **Rasio & Resolusi Min** | **Path Pengganti**. Contoh: `Hero` | foto makro meja kerja, cahaya hangat | `3:2`, min `1600×1066` | `public/images/hero.jpg`.

### 3c. Multi-Asset 3D / Asset Prompt Pack
Untuk aset kompleks (objek 3D/GLB, sprite animasi, foto makro/editorial realistis, tekstur WebGL, video intro) yang lebih baik di-generate AI visual/3D daripada SVG paksaan. **Wajib penuh bila user memilih `4A` atau `4B` di Tahap 0.** Dilarang menyajikan SVG/gambar 2D datar yang digeser-geser sebagai "3D".
1. **Rancang kebutuhan menyeluruh, bukan 1 aset:** 3, 4, 5+ aset, mis. hero 3D centerpiece, objek melayang pendukung, tekstur/background, ikon/kartu 3D per section.
2. **Inline Priority Batch:** **cetak langsung di chat** 3–5 prompt aset prioritas utama (hero/centerpiece dulu) dalam blok kode siap copy (format `.glb`/`.webp`, rasio/orientasi, lighting, isolasi background, path `public/assets/...`) **sebelum** menulis kode UI; dilarang hanya menyembunyikannya di `ASSETS_PROMPTS.md`. Aset sekunder (mis. belasan thumbnail kecil) cukup di `ASSETS_PROMPTS.md` (root project) + fallback SVG rapi; lalu **lanjutkan coding, animasi, QA paralel**.
3. **Tiap item memuat:**
   - **Peran:** di section mana & fungsinya (hero, pendukung, background, kartu).
   - **Format/rasio/resolusi:** WebP transparan/MP4, rasio, resolusi min; `.glb` (Y-up, pivot tengah, ≤ 5 MB, Draco/meshopt; Meshy/Tripo3D/Rodin/Blender).
   - **Prompt Inggris siap copy-paste:** subjek, **lighting selaras palet**, sudut kamera, **isolasi background** (`isolated on solid neutral background for clean cutout`, atau `orthographic front view` bila akan dianimasikan/dipotong jadi sprite).
   - **Nama file persis:** `public/assets/<nama-file>` (mis. `public/assets/hero-lens.webp`).
4. **Zero-Rework Wiring:** komponen & animasi **sudah terhubung ke `public/assets/<nama-file>`** dengan fallback (auto-fallback bila file belum ada; tanpa kotak kosong/ikon pecah). Begitu user menaruh file, aset langsung tampil & ikut bergerak tanpa ubah kode. `.glb` → viewer lazy-load + **fallback 3D prosedural**; `.webp` → kedalaman nyata ([motion-choreography.md](./motion-choreography.md) Bagian F).
5. **Buat sendiri:** ikon UI, pola geometris, diagram minimalis → SVG bersih.
6. **Dilarang mengotomasi web chat AI ber-login**; CLI/API resmi hanya bila user minta dan kredensial tersedia.

## Bagian 4 — Quick Visual Audit Gate (semua harus YA)

0. Nol debug HUD, label teknis/nama aturan, `[PLACEHOLDER]` di layar?
1. Tanpa warna & gambar (wireframe hitam-putih rata kiri), struktur, headline, CTA terpahami dalam 5 detik?
2. Nol testimoni karangan, statistik palsu, buzzword kosong?
3. Palet maks 3 warna brand + netral?
4. Bebas purple gradient klise, glow blur generik, grid 3 kolom repetitif?
