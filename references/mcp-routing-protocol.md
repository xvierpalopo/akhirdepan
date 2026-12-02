# Protokol Routing MCP (Stack 100% Gratis, Bebas Duplikasi & Jangka Panjang)

Dokumen ini mengatur orkestrasi Model Context Protocol (MCP) dan skill pendamping agar tidak terjadi tabrakan antar-tool, menghemat context token, dan memastikan alur kerja **100% gratis, open-source, dan berkelanjutan** tanpa layanan berbayar atau duplikasi tool browser.

---

## 1. Prinsip Single Source of Truth (Anti-Tabrakan)

Setiap domain hanya memiliki satu jalur otoritatif (plus fallback gratis bila relevan). Jangan mencampur output dua tool untuk domain yang sama.

| Domain Pekerjaan | Tool / MCP Utama (Gratis) | Fallback (Gratis) | Aturan Anti-Konflik & Hemat Token |
| :--- | :--- | :--- | :--- |
| **Desain Visual & Canvas** | **FigCraft MCP** (GUI Auto-Launch Wrapper `:7979`) | Tidak ada (stop jika gagal terhubung) | Satu-satunya tool desain/canvas. Dilarang menimpa atau mencampur struktur desain dari tool desain lain kecuali diminta eksplisit oleh user. |
| **Komponen UI Fungsional** | **Skill global `shadcn-ui`** (+ shadcn CLI/registry resmi gratis) | Komponen semantik lokal + Tailwind/Radix | Gunakan untuk struktur/instalasi komponen aksesibel (Dialog, Select, Table, Form, Toast), lalu wajib paksakan styling sesuai [ui-anti-slop.md](./ui-anti-slop.md). |
| **Dokumentasi Library & API** | **Context7 MCP** (Gratis) | **Fetch MCP** (Official Lokal Gratis) | Khusus menarik dokumentasi library terbaru (`motion/react`, GSAP, Tailwind CSS, Next.js, React, Three.js, dll). Gunakan Fetch MCP jika Context7 tidak aktif atau user memberi URL referensi spesifik. |
| **Performa & Deploy React/Vercel** | **Skill Vercel terpilih:** `vercel-react-best-practices`, `vercel-optimize`, `deploy-to-vercel` (+ `vercel-react-view-transitions`, `vercel-composition-patterns` bila relevan) | Tidak ada | Hanya untuk React/Next.js/Vercel. Gaya visual, copy, dan motion tetap diatur akhirdepan; `web-design-guidelines`, `writing-guidelines`, dan `react-native-guidelines` sengaja tidak dipasang. |
| **QA & Verifikasi Visual Browser** | Di **Claude Code**: **Claude in Chrome**. Di **Antigravity**: **`chrome-devtools` MCP** | **`browser-use`** (Antigravity, alur multi-langkah) / Audit statis | Tahap 4 untuk memeriksa aplikasi yang berjalan di browser nyata (dark mode, responsivitas/rotasi, big text, empty state, overflow teks, console error, a11y), serta SOP Live Inspiration (Bagian 4). Dilarang memakai browser tool hanya untuk membaca halaman statis jika Context7/Fetch sudah cukup. |

### Larangan Dependensi Berbayar & Duplikasi Tool Browser
- **Tanpa Playwright MCP:** Claude Code sudah punya **Claude in Chrome**, Antigravity sudah punya **`chrome-devtools` MCP** dan **`browser-use`**. **Dilarang menambahkan atau mensyaratkan Playwright MCP** agar tidak memicu konflik tool dan pemborosan token context.
- **Dilarang mengotomasi web UI chat AI yang butuh login** (`gemini.google.com`, ChatGPT, Midjourney web, dsb. lewat Chrome/`browser-use`) untuk men-generate gambar/aset: rapuh terhadap verifikasi akun, lambat, boros token, dan berisiko bagi privasi profil browser. Selalu pakai jalur **Async Asset Prompt Handoff** ([ui-anti-slop.md](./ui-anti-slop.md) Bagian 3) ke user; CLI/API media generation resmi (mis. `gemini-api-cli` di Antigravity) hanya bila user memintanya eksplisit **dan** kredensial API memang tersedia.
- **Tanpa Layanan Berbayar / Freemium Ketat:** Dilarang meminta atau mengasumsikan MCP/akun berbayar (`60fps.design`, `21st.dev` Pro, item **crown/premium** MotionSites, dll). Seluruh standar visual dan timing motion sudah tertanam mandiri di [ui-anti-slop.md](./ui-anti-slop.md), [typography-and-art-direction.md](./typography-and-art-direction.md), dan [motion-choreography.md](./motion-choreography.md). Situs inspirasi publik yang bisa dibuka gratis boleh dikunjungi lewat Bagian 4.
- Jika user memberi URL referensi publik secara langsung, baca isinya menggunakan **Fetch MCP** lokal.

---

## 2. Protokol Khusus FigCraft MCP (GUI Auto-Launch Wrapper `:7979`)

Pada instalasi lokal ini, server `figcraft` dijalankan melalui wrapper `/Users/evanskano/.local/bin/figcraft-mcp-wrapper.sh`. Saat Claude Code atau Antigravity memulai MCP `figcraft`, wrapper akan memeriksa `127.0.0.1:7979`, meluncurkan jendela GUI `/Applications/FigCraft.app/Contents/MacOS/FigCraft --control 7979` secara otomatis jika belum aktif (output dialihkan agar stdio MCP tetap bersih), melakukan polling hingga port terbuka, lalu menyambungkan `figcraft-cli mcp --attach 7979` sehingga kanvas desain dapat dipantau secara live.

### Pre-Flight Check & Auto-Recovery Wajib
Setiap kali task membutuhkan membaca, membuat, atau memodifikasi desain, token, frame, atau layout di kanvas FigCraft:
1. Uji koneksi tool FigCraft MCP terlebih dahulu dengan memanggil perintah read-only ringan / daftar frame / status kanvas.
2. Jika merespons normal dan kanvas terbaca, lanjutkan eksekusi desain menggunakan FigCraft sebagai satu-satunya sumber kebenaran visual.

### Auto-Launch Saat Port `7979` Mati & Graceful Fallback
Jika pemanggilan FigCraft MCP mengembalikan error koneksi (`ECONNREFUSED`, `Connection refused`, `timeout`, socket error, atau `server not found`) baik di awal maupun di tengah sesi (misal karena jendela FigCraft sempat ditutup user):

1. **Coba nyalakan ulang GUI FigCraft terlebih dahulu:** jalankan `/Applications/FigCraft.app/Contents/MacOS/FigCraft --control 7979 </dev/null >/dev/null 2>&1 &` (detached di background agar tidak memblokir terminal), lalu polling `nc -z 127.0.0.1 7979` hingga maksimal 12 detik (24 x 0.5s).
2. Jika `nc -z 127.0.0.1 7979` sukses, uji ulang koneksi FigCraft MCP dan langsung lanjutkan pekerjaan desain.
3. **Jika peluncuran otomatis tetap gagal setelah timeout**, **STOP proses desain otomatis seketika.**
4. **DILARANG KERAS** mengarang layout sendiri secara diam-diam sebagai pengganti FigCraft.
5. Langsung beritahu user dengan pesan ringkas berikut ini:

> "Server FigCraft MCP belum terdeteksi aktif di port 7979 setelah percobaan auto-launch. Tolong cek jendela FigCraft atau nyalakan `FigCraft --control 7979` secara manual, lalu kabari kalau sudah jalan supaya aku lanjutkan."

6. Tunggu konfirmasi user sebelum melanjutkan pekerjaan desain FigCraft.

---

## 3. Alur Eksekusi & Urutan Routing

Ikuti urutan berikut pada setiap task web/aplikasi:

0. **Tahap 0 — Live Inspiration (opsional):** Mode B atau user minta inspirasi? Jalankan SOP Bagian 4 sebelum mendesain.
1. **Tahap 1 — Cek Kanvas & Docs:**
   - Ada tugas desain/baca kanvas? -> Jalankan **FigCraft Pre-Flight Check**. Jika offline, STOP dan kirim pesan standar.
   - **`ui-ux-pro-max` (opsional, offline):** sebelum desain FigCraft/coding, jalankan `python3 ~/.agents/skills/ui-ux-pro-max/scripts/search.py "<industri/topik>" --design-system --persist -p "<NamaProject>"` (jalankan dari root project; tanpa `-I`, script mengimpor modul sebelahnya) untuk membuat `design-system/<slug>/MASTER.md` (pola landing, style, palet industri, anti-pattern). Perlakukan sebagai masukan, bukan hukum. **Precedence:** `akhirdepan` selalu meng-override `ui-ux-pro-max` untuk font default Top 3 (font `MASTER.md`/pairing lain hanya lewat Theme Escape Hatch di [typography-and-art-direction.md](./typography-and-art-direction.md), atau bila user memintanya), copy budget & bahasa manusiawi, zero debug leakage, fisika motion, workflow FigCraft, dan keringkasan `ponytail`.
   - Butuh syntax API library terbaru? -> Panggil **Context7 MCP** (fallback ke **Fetch MCP** jika Context7 tidak tersedia atau ada URL spesifik).
2. **Tahap 2 — Fondasi Komponen & Standar Modern:**
   - Baca [copywriting-and-whitespace.md](./copywriting-and-whitespace.md) sebelum menulis copy atau menata ruang.
   - Hormati `modern-web-guidance` untuk API web standar (HTML/CSS/DOM).
   - Gunakan skill global `shadcn-ui` untuk komponen interaktif standar, lalu terapkan aturan visual [ui-anti-slop.md](./ui-anti-slop.md) dan [ux-psychology-and-hacks.md](./ux-psychology-and-hacks.md).
3. **Tahap 3 — Motion & Efek:**
   - Verifikasi API animasi lewat **Context7 MCP** / **Fetch MCP**, lalu terapkan fisika dari [motion-choreography.md](./motion-choreography.md).
4. **Tahap 4 — QA & Visual Audit di Browser Nyata:**
   - Jika local dev server berjalan, gunakan **Claude in Chrome** (di Claude Code) atau **`chrome-devtools` MCP** / **`browser-use`** (di Antigravity) guna memeriksa:
     - Light mode & dark mode;
     - Viewport desktop (`1440x900`), mobile portrait (`390x844`), dan mobile landscape/rotate (`844x390`);
     - Skala font besar (`1.5x`–`2x`) dan nama/string super panjang;
     - Empty state / zero state & error state;
     - Konsistensi a11y dasar, serta nol `console.error`, `pageerror`, dan horizontal overflow (`scrollWidth > clientWidth`).

---

## 4. SOP Live Inspiration Hunting

Dipakai sebelum mendesain halaman baru, terutama **Mode B** ([typography-and-art-direction.md](./typography-and-art-direction.md)) atau saat user meminta inspirasi. Lewati untuk perubahan kecil atau Mode A yang briefnya sudah jelas.

1. **Buka galeri publik gratis** lewat browser tool: **Claude in Chrome** (Claude Code) atau **`chrome-devtools` / `browser-use`** (Antigravity). Gunakan **Fetch MCP** hanya untuk halaman statis; situs yang dirender JS dibuka lewat browser. Item berbayar/terkunci (crown) dilewati.
2. **Wajib Multi-Source Synthesis:** kumpulkan **2–3 referensi dari sumber berbeda**, jangan hanya satu item `motionsites.ai`. Kombinasikan sesuai kebutuhan project:

   | Sumber | Ambil untuk |
   | :--- | :--- |
   | `motionsites.ai` (hanya gratis/non-crown) | Arsitektur scroll & motion centerpiece |
   | `godly.website` | Komposisi visual modern, tipografi bold, interaksi unik |
   | `minimal.gallery` / `siteinspire.com` | Disiplin whitespace, grid editorial, kesederhanaan mewah |
   | `land-book.com` / `curated.design` | Struktur landing page bisnis, kejelasan hierarki konten |
   | `awwwards.com` | Art direction buatan manusia, scroll storytelling, interaksi kelas atas |
   | `dribbble.com` | Komposisi visual, estetika UI, detail komponen dari desainer manusia (saring ulang lewat UX & copy budget akhirdepan) |
   | `21st.dev` | Struktur hero section & komponen React/Tailwind modern gratis (akses publik via browser/fetch, tanpa MCP berbayar) |

3. **Aturan Kombinasi Orisinal:** ambil kekuatan **berbeda** dari tiap referensi (mis. ritme layout & ruang kosong dari A, mekanik interaksi/scroll dari B, kontras permukaan/komposisi kartu dari C), lalu lebur jadi **satu arah desain kohesif** yang cocok dengan brand user. **Dilarang menjiplak 1:1** dari satu situs; jangan salin copy, logo, gambar, kode, atau aset aslinya.
4. **Hemat kuota (`ponytail`):** maksimal **2–3 referensi terarah per task**; baca struktur (hero, tipografi, palet, ritme scroll, jenis motion), bukan menjelajah seluruh galeri.
5. **Tetap patuhi** font default Top 3 (escape hatch hanya untuk tema yang jelas tidak cocok), [ui-anti-slop.md](./ui-anti-slop.md) (termasuk zero debug leakage), dan batas 60fps.
6. Sebutkan referensi yang dipakai dan apa yang diambil dari masing-masing **di laporan chat saja**, tidak di UI.
