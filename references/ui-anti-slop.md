# Panduan Visual & Copywriting — Anti-AI Slop

Gunakan checklist ini sebelum menyusun wireframe, layout, sistem warna, tipografi, aset media, atau copywriting halaman web maupun aplikasi. Setiap komponen dan section harus lolos seluruh poin **STRICT DO** dan bebas total dari seluruh poin **STRICT DON'T**.

---

## Bagian 1 — WAJIB DITERAPKAN (STRICT DO)

- [ ] **1. Simple navigation**
  Navigasi ringkas, mudah dipindai dalam 2 detik, maksimal 5–7 item tingkat atas. Gunakan label 1–2 kata yang literal ("Harga", "Layanan", "Kontak", bukan istilah puitis). Di mobile, sediakan menu toggle yang jelas dan fokus terjaga.

- [ ] **2. Clear page headings**
  Bangun hierarki heading semantik yang tegas (`<h1>` hanya 1 per halaman, diikuti `<h2>`, `<h3>` berurutan tanpa melompat level). Ukuran, ketebalan, dan jarak antar-heading harus langsung memperlihatkan struktur konten saat halaman di-scroll cepat.

- [ ] **3. A headline that says what we do**
  Headline utama (`<h1>`) harus langsung menjelaskan **apa produk/layanan ini, untuk siapa, dan hasil konkretnya** dalam satu kalimat tajam. Jangan menulis slogan abstrak atau metafora kosong.
  - *Contoh Benar:* "Sistem Kasir & Inventori Multi-Cabang untuk Toko Ritel."
  - *Contoh Salah:* "Empowering Next-Gen Commerce Excellence."

- [ ] **4. Short, left-aligned copy**
  Seluruh body copy dan paragraf deskriptif harus singkat (2–4 baris per blok), **rata kiri (`text-left`)**, dan dibatasi lebar keterbacaannya (`max-w-[65ch]`). Teks rata tengah hanya boleh untuk label ultra-singkat atau header tertentu jika layout memaksa, bukan paragraf bacaan.

- [ ] **5. Specific service descriptions**
  Jelaskan setiap layanan atau fitur secara konkret dan terukur: apa yang dikerjakan, bagaimana alurnya, atau output nyata apa yang diterima pengguna. Hindari klaim umum seperti "cepat, aman, dan terpercaya" tanpa rincian mekanisme.

- [ ] **6. Clear calls to action**
  Setiap tombol CTA harus memakai kata kerja aksi yang spesifik sesuai konsekuensinya ("Jadwalkan Demo 15 Menit", "Unduh Laporan PDF", "Buat Akun Gratis"). Batasi satu CTA primer per viewport/section agar pengguna tidak bingung memilih.

- [ ] **7. Visible contact details**
  Jika situs mewakili bisnis, agensi, SaaS komersial, atau layanan publik, tampilkan informasi kontak nyata (email resmi, nomor telepon/WhatsApp bisnis, alamat kantor/operasional, atau jam layanan) secara jelas di footer dan/atau halaman kontak—bukan tersembunyi di balik form misterius.

- [ ] **8. Real business photos**
  Prioritaskan foto bisnis nyata (produk asli, tim, lokasi, tangkapan layar aplikasi aktual). Jika foto asli belum tersedia saat tahap prototype, isi dengan visual nyata yang relevan (foto berlisensi bebas, ilustrasi SVG/Canvas yang matang, atau komposisi grafis rapi), **bukan** kotak kosong dan bukan ilustrasi stok murahan. Protokol aset sementara, arsitektur easy-swap, dan tabel "Aset yang Diperlukan" ada di Bagian 3 (hanya di laporan chat, tidak pernah di UI).

- [ ] **9. Real customer proof**
  Testimoni, logo klien, dan studi kasus wajib berasal dari data nyata milik user. Jika user belum memberikan data testimoni asli:
  - jangan mengarang nama orang, jabatan, perusahaan, atau kutipan;
  - tanyakan ke user di chat, atau **hilangkan section tersebut dari UI** sampai data asli tersedia (catat di laporan chat, jangan tampilkan penanda di halaman).

- [ ] **10. Consistent spacing**
  Terapkan skala spacing matematis yang konsisten (misal kelipatan `4px` / `8px`: `8, 16, 24, 32, 48, 64, 96px`). Jarak antar elemen dalam satu grup harus lebih rapat daripada jarak antar grup/section (Hukum Kedekatan / Proximity).

- [ ] **11. Only 3 brand colours**
  Batasi palet warna brand secara disiplin maksimal **3 peran warna utama** (di luar warna netral dasar hitam/putih/abu-abu teks dan warna semantik status error/warning/success):
  1. **Primary** (identitas utama / permukaan dominan atau brand ink),
  2. **Secondary / Surface** (kontras latar atau struktur pendukung),
  3. **Accent** (1 warna aksen khusus untuk CTA utama dan indikator aktif).

- [ ] **12. One button style**
  Tetapkan **satu gaya tombol utama** yang konsisten di seluruh aplikasi (radius, padding, tinggi, ketebalan font, dan perilaku hover/active seragam), didampingi maksimal varian sekunder/outline atau ghost yang hierarki visualnya jelas lebih rendah.

---

## Bagian 2 — DILARANG KERAS (STRICT DON'T — ANTI-AI SLOP)

Tolak dan hapus pola-pola berikut dari desain FigCraft maupun kode frontend:

- [ ] **1. Stock icons generik yang tidak konsisten**
  Dilarang mencampur ikon dari banyak set berbeda (misal Lucide garis tipis dicampur Heroicons solid dan emoji). Pilih 1 set ikon konsisten dengan ketebalan stroke seragam dan ukuran proporsional.

- [ ] **2. Centred paragraphs**
  Dilarang membuat paragraf penjelasan panjang (> 2 baris) rata tengah (`text-center`). Mata pembaca kehilangan titik awal baris sehingga melelahkan untuk dipindai.

- [ ] **3. Giant hero text yang tidak proporsional**
  Dilarang memakai ukuran font hero raksasa (`text-8xl` / `120px+`) tanpa alasan editorial yang kuat sehingga mendorong seluruh informasi penting dan CTA keluar dari area awal layar (*above the fold*).

- [ ] **4. Pill-shaped buttons berlebihan**
  Dilarang menjadikan semua tombol, badge, tag, input, dan kartu berbentuk pil (`rounded-full`) secara seragam tanpa pertimbangan sistem bentuk. Gunakan radius terukur (misal `6px`–`10px` untuk tombol/input) dan simpan bentuk pil hanya bila memang bagian dari bahasa desain spesifik.

- [ ] **5. Random animations tanpa tujuan fungsional**
  Dilarang menaruh elemen melayang-layang terus-menerus (`animate-bounce`, floating cards tak berujung), spinner dekoratif, atau animasi masuk lambat di setiap paragraf tanpa fungsi navigasi, feedback, atau penjelas relasi ruang.

- [ ] **6. Fake reviews**
  Dilarang keras mengarang testimoni seperti *"Sarah Jenkins, CEO at TechFlow: 'This changed our life!'"* atau avatar AI palsu.

- [ ] **7. Fake statistics**
  Dilarang keras mengarang metrik pembuktian seperti `"99.9% Satisfaction"`, `"10,000+ Happy Users"`, `"500% ROI"`, atau `"4.9/5 Rating"` tanpa sumber data nyata yang diberikan user.

- [ ] **8. Fake headlines**
  Dilarang keras menulis headline buzzword kosong seperti *"Unleash the Power of Synergy"*, *"Revolutionize Your Future"*, atau *"Next-Gen AI Solution for Everyone"*.

- [ ] **9. Glowing backgrounds / neon blur generik**
  Dilarang memakai blob radial-gradient berpendar neon di belakang kartu atau teks sebagai pengisi kekosongan visual. Bangun kedalaman lewat kontras tipografi, grid presisi, border halus (`1px`), dan elevasi permukaan yang wajar.

- [ ] **10. Purple gradients klise ala template AI**
  Dilarang menggunakan kombinasi gradasi ungu-biru-pink klise (`from-purple-600 via-indigo-500 to-cyan-400`) baik pada background, teks gradasi (`bg-clip-text`), maupun border bercahaya—kecuali warna brand resmi milik user memang secara eksplisit memintanya.

- [ ] **11. 3-column card grids repetitif dan membosankan**
  Dilarang menyusun seluruh landing page hanya sebagai deretan section berisi 3 kartu identik (ikon di kotak kecil + judul + 2 baris teks) berulang kali. Variasikan ritme layout: daftar terstruktur, perbandingan dua kolom, preview produk interaktif, tabel spesifikasi, atau tata letak asimetris yang fungsional.

- [ ] **12. Unnecessary sections**
  Dilarang menambah section pengisi ("Our Mission", "Why Choose Us" generik, "Newsletter" kosong) jika tidak membantu pengguna memahami produk atau mengambil keputusan. Setiap section wajib punya satu tujuan jelas.

---

## Bagian 3 — ZERO DEV / DEBUG / TECHNICAL LEAKAGE (WAJIB KETAT)

Seluruh copy dan interaksi di layar harus 100% terasa seperti produk rilis asli yang ditulis untuk manusia/pelanggan. **Dilarang keras** menampilkan di UI yang dilihat pengguna:

- **Debug HUD:** koordinat kursor/pixel mentah (mis. `"LOUPE X:529px Y:337px"`), FPS counter, indikator breakpoint, grid/baseline overlay.
- **Label teknis atau nama aturan skill:** mis. `"(TABULAR FIGURES)"`, `"(Tanpa Grid Kartu Klise)"`, `"CLS tetap 0"`, `"Rasio 3:2 (1200x800)"`, `"validasi on blur, anti-XSS"`, nomor/nama aturan checklist, nama font/token/class CSS sebagai teks, atau catatan "TODO/Lorem/dummy".
- **Teks placeholder mentah:** `"[PLACEHOLDER: ...]"` atau kotak abu-abu kosong bertuliskan apa pun.
- **Efek hover/loupe/zoom pada kotak kosong.** Interaksi hanya boleh dipasang pada konten nyata.
- **Istilah teknis berlebih di copy utama:** nama alat ukur, parameter, istilah internal industri, atau jargon developer yang membingungkan pembaca awam. Headline, subcopy, dan deskripsi utama memakai bahasa hasil ("fokus kembali tajam"), bukan bahasa manual teknik. Detail teknis hanya boleh muncul sebagai keterangan sekunder yang ringkas. Batas panjang dan nada copy ada di [copywriting-and-whitespace.md](./copywriting-and-whitespace.md).

Aturan aset (**Zero Empty Box**):
- Jika project butuh aset nyata (foto produk/lokasi, video hero, logo, ilustrasi, foto tim, gambar OG) dan user belum memberikannya:
  1. **Jangan pernah** menyisakan kotak abu-abu kosong, ikon gambar pecah, atau teks `[PLACEHOLDER: ...]` di UI.
  2. Tutup tiap slot dengan **aset sementara buatan agent** yang menyatu dengan tema, palet, dan proporsi layout: ilustrasi/diagram SVG presisi, visual Canvas/WebGL ringan, komposisi grafis editorial, atau foto bebas lisensi yang dipastikan termuat tanpa error.
  3. **Easy-Swap:** pusatkan semua referensi aset sementara di satu tempat (`public/images/` atau `src/data/assets.ts`) dengan `aspect-ratio` terkunci, sehingga user cukup menimpa file/path saat aset asli siap.
- **Laporan "Aset yang Diperlukan dari User" wajib di akhir respons chat** (bukan di UI, komentar HTML produksi, atau `alt`) setiap kali ada aset sementara. Tabel ringkas dengan kolom: **Slot/Lokasi** | **Jenis & Arahan Visual** | **Rasio & Resolusi Minimum** | **Path File Pengganti**. Contoh: `Hero` | foto makro meja kerja, cahaya hangat | `3:2`, min `1600×1066px` | `public/images/hero.jpg`.
- Spesifikasi teknis (rasio, ukuran, validasi) tetap diterapkan di kode, tidak pernah dijadikan teks di layar.

**AI Asset Prompt Handoff & Parallel Workflow** (aset kompleks: objek 3D/GLB, sprite sheet animasi, foto makro/editorial realistis, tekstur WebGL, video intro, yang jauh lebih baik bila di-generate AI visual/3D daripada SVG paksaan):
1. **Upfront Prompt Pack:** jika desain butuh aset kompleks yang akan dianimasikan dan user belum punya, keluarkan **Asset Prompt Pack segera setelah konsep disetujui atau di awal tahap build** (salin ke `ASSETS_PROMPTS.md` bila aset > 2), lalu **lanjutkan coding, animasi, dan QA** sambil user men-generate di AI pilihannya.
2. Tiap item pack wajib berisi: **Target & Format** (PNG transparan/WebP/GLB/MP4, rasio, resolusi minimum) | **Prompt siap copy-paste** (bahasa Inggris; subjek, pencahayaan selaras palet, sudut kamera, isolasi background, mis. `isolated on solid neutral background for clean cutout` atau `orthographic front view` bila akan dianimasikan/dipotong jadi sprite) | **Path file drop-in** persis (mis. `public/assets/hero-lens.webp`).
3. **Zero-Rework Wiring:** semua komponen dan animasi **sudah terhubung ke path tujuan** dengan fallback visual ringan (auto-fallback bila file belum ada; tanpa kotak kosong/ikon pecah). Saat user menaruh file di path itu, aset langsung terpasang dan ikut beranimasi tanpa bongkar kode.
4. **Tetap bikin sendiri:** ikon UI sederhana, pola geometris ringan, dan diagram teknis minimalis cukup dibuat langsung dengan SVG bersih; jangan merepotkan user.

Gate sebelum selesai: telusuri halaman di browser dan baca ulang semua teks terlihat; jika ada kalimat yang hanya bermakna bagi developer, hapus atau tulis ulang untuk pelanggan.

---

## Bagian 4 — Quick Visual Audit Gate

Sebelum lanjut ke tahap motion atau implementasi detail, pastikan 5 pertanyaan ini terjawab **YA**:
0. Apakah nol debug HUD, nol label teknis/nama aturan, dan nol `[PLACEHOLDER]` terlihat di layar (Bagian 3)?
1. Jika seluruh warna dan gambar dihapus (hanya wireframe hitam-putih rata kiri), apakah struktur, headline, dan CTA masih langsung terpahami dalam 5 detik?
2. Apakah nol testimoni karangan, nol angka statistik palsu, dan nol buzzword kosong di halaman?
3. Apakah palet warna terbatas pada maksimal 3 warna brand + netral?
4. Apakah tata letak bebas dari purple gradient klise, glowing blur generik, dan grid 3-kolom repetitif?
