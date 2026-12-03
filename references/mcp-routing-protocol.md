# Protokol Routing MCP (Stack Gratis, Tanpa Duplikasi)

Orkestrasi MCP & skill: tanpa tabrakan tool, hemat token, **100% gratis**. URL publik dari user → **Fetch MCP**.

## 1. Single Source of Truth

Satu jalur otoritatif per domain (+ fallback gratis). Jangan mencampur output dua tool untuk domain yang sama.

**Urutan otoritas:** `CLAUDE.md`/`AGENTS.md` proyek > `akhirdepan` > skill UI lain. Baris tabel di bawah adalah **default** bila proyek belum menetapkan stack/design system sendiri.

| Domain | Utama (Gratis) | Fallback | Aturan |
| :--- | :--- | :--- | :--- |
| Desain visual & canvas | **FigCraft MCP** (GUI auto-launch `:7979`) | Tidak ada (stop bila gagal) | Satu-satunya tool desain; jangan dicampur tool desain lain kecuali diminta. |
| Komponen UI | Skill **`shadcn-ui`** (+ CLI/registry resmi) | Semantik lokal + Tailwind/Radix | Struktur komponen aksesibel (Dialog, Select, Table, Form, Toast); styling sesuai [ui-anti-slop.md](./ui-anti-slop.md). Default: bila proyek menetapkan library komponen/design system, ikuti proyek. |
| Aset 3D/visual/media | Skill **`visualkan`** | ComfyUI lokal (opsional, atas izin user) | Prompt, format, wiring `public/assets/`; bukan web chat AI ber-login. |
| Docs library & API | **Context7 MCP** | **Fetch MCP** | Docs terbaru (`motion/react`, GSAP, Tailwind, Next.js, React, Three.js). Fetch bila Context7 mati atau user beri URL spesifik. |
| Performa & deploy React/Vercel | `vercel-react-best-practices`, `vercel-optimize`, `deploy-to-vercel` (+ `vercel-react-view-transitions`, `vercel-composition-patterns` bila relevan) | — | Hanya React/Next.js/Vercel; gaya/copy/motion tetap akhirdepan. `web-design-guidelines`, `writing-guidelines`, `react-native-guidelines` sengaja tidak dipasang. |
| QA browser | Claude Code: **Claude in Chrome**. Antigravity: **`chrome-devtools`** | **`browser-use`** (Antigravity, multi-langkah) / audit statis | Tahap 4 + Live Inspiration (Bagian 4). Halaman statis cukup via Context7/Fetch, bukan browser tool. |

### Larangan
- **Tanpa Playwright MCP** (sudah ada Claude in Chrome / `chrome-devtools` / `browser-use`; hindari konflik & pemborosan token).
- **Dilarang mengotomasi web UI chat AI ber-login** (`gemini.google.com`, ChatGPT, Midjourney web, dsb.) untuk generate aset: rapuh, lambat, boros token, berisiko privasi profil. Pakai **Asset Prompt Pack** (skill `visualkan`); CLI/API media resmi (mis. `gemini-api-cli`) hanya bila user minta **dan** kredensial tersedia. **Pengecualian:** ComfyUI lokal/ComfyUI MCP (berjalan lokal, tanpa login) boleh atas izin user.
- **Tanpa layanan berbayar/freemium ketat:** jangan minta/asumsikan MCP/akun berbayar (`60fps.design`, `21st.dev` Pro, item **crown/premium** MotionSites); standar visual & timing sudah tertanam di referensi ini. Situs inspirasi publik gratis boleh dikunjungi (Bagian 4).

## 2. FigCraft MCP (Wrapper `:7979`)

Wrapper `/Users/evanskano/.local/bin/figcraft-mcp-wrapper.sh` memeriksa `127.0.0.1:7979`, meluncurkan `/Applications/FigCraft.app/Contents/MacOS/FigCraft --control 7979` bila mati (output dialihkan agar stdio MCP bersih), polling port, lalu `figcraft-cli mcp --attach 7979`.

### Pre-Flight Wajib
Task yang membaca/mengubah desain, token, frame, layout di kanvas: uji koneksi dengan perintah read-only ringan (daftar frame/status kanvas); bila normal, FigCraft = satu-satunya sumber kebenaran visual.

### Port Mati → Auto-Launch & Graceful Fallback
Bila FigCraft MCP error koneksi (`ECONNREFUSED`, `Connection refused`, `timeout`, socket error, `server not found`), di awal maupun tengah sesi:
1. Nyalakan ulang GUI: `/Applications/FigCraft.app/Contents/MacOS/FigCraft --control 7979 </dev/null >/dev/null 2>&1 &`, lalu polling `nc -z 127.0.0.1 7979` maks 12 detik (24 × 0.5s).
2. Port terbuka → uji ulang MCP dan lanjutkan desain.
3. Tetap gagal → **STOP desain otomatis**. **DILARANG KERAS** mengarang layout sendiri sebagai pengganti FigCraft.
4. Beritahu user:

> "Server FigCraft MCP belum terdeteksi aktif di port 7979 setelah percobaan auto-launch. Tolong cek jendela FigCraft atau nyalakan `FigCraft --control 7979` secara manual, lalu kabari kalau sudah jalan supaya aku lanjutkan."

5. Tunggu konfirmasi user sebelum melanjutkan.

## 3. Urutan Routing per Task

0. **Tahap 0 — Kickoff Menu** ([SKILL.md](../SKILL.md)): pilihan user menentukan jalur di bawah dan **wajib dieksekusi**.
1. **Tahap 1 — Kanvas & Docs:**
   - Menyentuh kanvas → **FigCraft Pre-Flight**; offline → STOP + pesan standar.
   - **`ui-ux-pro-max` (opsional, offline; lewati bila `CLAUDE.md`/`AGENTS.md` proyek sudah mendefinisikan design system, jangan `--persist` menimpanya):** dari root project (tanpa `-I`; script mengimpor modul sebelahnya): `python3 ~/.agents/skills/ui-ux-pro-max/scripts/search.py "<industri/topik>" --design-system --persist -p "<NamaProject>"` → `design-system/<slug>/MASTER.md` (pola landing, style, palet industri, anti-pattern). Masukan, bukan hukum. **`akhirdepan` override** (di bawah design system proyek) untuk: font Top 3 (font `MASTER.md`/pairing lain hanya via Escape Hatch di [typography-and-art-direction.md](./typography-and-art-direction.md) atau bila user minta), copy budget & bahasa manusiawi, zero leakage, fisika motion, workflow FigCraft, keringkasan `ponytail`.
2. **Tahap 2 — Fondasi:** [copywriting-and-whitespace.md](./copywriting-and-whitespace.md) sebelum copy/tata ruang; hormati `modern-web-guidance`; `shadcn-ui` + aturan [ui-anti-slop.md](./ui-anti-slop.md) & [ux-psychology-and-hacks.md](./ux-psychology-and-hacks.md).
3. **Tahap 3 — Motion:** verifikasi API via Context7/Fetch; terapkan [motion-choreography.md](./motion-choreography.md).
4. **Tahap 4 — QA browser nyata** (server lokal jalan; Claude in Chrome / `chrome-devtools` / `browser-use`): light & dark dengan **scroll sweep tiap section** (bukan hanya `y = 0`); desktop `1440x900`, mobile portrait `390x844`, landscape `844x390`; font `1.5x–2x` & string super panjang; empty/zero/error state; a11y dasar; nol `console.error`, `pageerror`, horizontal overflow (`scrollWidth > clientWidth`).

## 4. SOP Live Inspiration

Dipakai sebelum mendesain halaman baru: **Mode B**, user minta inspirasi, atau Kickoff `Inspirasi = Ya`. Lewati untuk perubahan kecil / Mode A brief jelas.

1. Buka galeri publik gratis via browser tool. **Fetch gagal → browser (wajib):** `awwwards.com`, `godly.website`, `minimal.gallery`, `21st.dev`, `motionsites.ai`, dan situs produk JS-heavy sering mengembalikan kerangka kosong/indeks/403 lewat `fetch` mentah. Bila `fetch` gagal, diblokir, atau hanya memberi indeks, **langsung pindah ke browser tool aktif** (`Claude in Chrome` / `browser-use` / `chrome-devtools`; maks 2–3 halaman cepat: hero, tipografi, palet, ritme scroll) agar 2–3 inspirasi nyata benar-benar tercapai; dilarang berhenti di 1 referensi atau mengarang yang tak terbaca. Item berbayar/terkunci (crown) dilewati.
   - **Human-Assist Escalation (jalur terakhir):** bila `fetch` **dan** browser tool sama-sama mentok (Cloudflare/CAPTCHA, login-wall, tombol "Copy Prompt"/snippet komponen di `21st.dev`, `motionsites.ai`, `dribbble.com` tak bisa diakses otomatis), **dilarang** diam-diam menyerah, menurunkan desain jadi generik, atau menembus CAPTCHA/login.
   - Beri tahu user singkat & spesifik: **URL persisnya**, **yang dibutuhkan** (copy-paste prompt/kode komponen atau 1–2 screenshot referensi), lalu tawarkan lanjut tugas paralel non-blocking selagi menunggu kiriman user.
2. **Multi-Source Synthesis:** **2–3 referensi dari sumber berbeda** (jangan hanya satu item `motionsites.ai`):

   | Sumber | Ambil untuk |
   | :--- | :--- |
   | `motionsites.ai` (gratis/non-crown) | Arsitektur scroll & motion centerpiece |
   | `godly.website` | Komposisi modern, tipografi bold, interaksi unik |
   | `minimal.gallery` / `siteinspire.com` | Disiplin whitespace, grid editorial |
   | `land-book.com` / `curated.design` | Struktur landing bisnis, hierarki konten |
   | `awwwards.com` | Art direction, scroll storytelling, interaksi kelas atas |
   | `dribbble.com` | Komposisi/estetika UI & detail komponen (saring via UX & copy budget) |
   | `21st.dev` | Struktur hero & komponen React/Tailwind gratis (akses publik via browser/fetch, tanpa MCP berbayar) |

3. **Kombinasi orisinal:** ambil kekuatan **berbeda** tiap referensi (mis. ritme layout dari A, mekanik scroll dari B, komposisi kartu dari C) → **satu arah kohesif** sesuai brand. **Dilarang menjiplak 1:1**; jangan salin copy, logo, gambar, kode, aset.
4. **Hemat kuota:** maks 2–3 referensi; baca struktur (hero, tipografi, palet, ritme scroll, motion), bukan menjelajah galeri.
5. Patuhi font Top 3, zero leakage, 60fps. Sebut referensi & yang diambil **di chat saja**.
