# Koreografi Motion & Efek Web (60fps Craft)

Baca dokumen ini setiap kali menambahkan transisi, micro-interaction, gesture, atau efek visual bergerak. Sebelum menulis kode library animasi (`motion/react`, GSAP, Three.js, atau CSS modern), cek syntax terbarunya via **Context7 MCP** (atau **Fetch MCP** jika Context7 tidak aktif).

---

## Bagian A — 20 Aturan Timing, Easing & Fisika UI

Gunakan nilai-nilai berikut sebagai baseline default:

1. **Ease-out for entrances**
   Elemen yang masuk ke layar harus cepat di awal dan melambat mulus saat tiba.
   - CSS: `cubic-bezier(0.22, 1, 0.36, 1)` | Motion: `ease: [0.22, 1, 0.36, 1]`.

2. **Dropdowns at 150–250ms**
   Menu dropdown, select list, dan context menu harus responsif: buka dalam `150ms–250ms` (optimal `180ms`). Lebih dari `300ms` terasa lambat.

3. **Stagger list rows by 30ms**
   Berikan jeda berurutan `30ms` (`0.03s`) antar baris daftar saat muncul, dan batasi total durasi stagger maksimal `250ms–300ms` agar baris ke-15 tidak menunggu terlalu lama.
   - Motion: `staggerChildren: 0.03`.

4. **Scale to 0.97 on press**
   Seluruh tombol, kartu interaktif, dan item klik wajib memberi respons taktil saat ditekan.
   - CSS: `active:scale-[0.97] transition-transform duration-100` | Motion: `whileTap={{ scale: 0.97 }}`.

5. **Stretch moving knobs 12%**
   Saat knob toggle, thumb slider, atau indikator pill bergerak cepat antar posisi, beri sedikit efek squash & stretch maks `12%` searah gerak (`scaleX: 1.12, scaleY: 0.92`) lalu kembali ke `1` saat berhenti.

6. **Stagger as details settle**
   Ketika kontainer utama (misal kartu atau modal) selesai bergerak ke posisi akhir, beri jeda bertahap `30ms–50ms` untuk elemen detail di dalamnya (judul -> subjudul -> tombol aksi) agar hierarki terbaca natural.

7. **Arcs for object movement**
   Objek yang berpindah jarak jauh di kanvas (misal item terbang ke keranjang belanja atau kartu berpindah kuadran) sebaiknya mengikuti lintasan melengkung (*arc*) menggunakan `offset-path` CSS atau kurva easing berbeda antara sumbu X dan Y, bukan garis lurus kaku.

8. **Pulse to confirm success**
   Saat aksi penting berhasil (pembayaran, simpan data, salin link), tampilkan denyut halus satu kali (`scale: [1, 1.04, 1]` atau ring pulse `300ms–450ms`) pada ikon/badge status. Jangan berdenyut terus-menerus.

9. **Ease-in-out for moves**
   Elemen yang sudah ada di layar dan berpindah tempat (reordering list, pergeseran tab indicator, sidebar collapse) wajib menggunakan `ease-in-out` (`cubic-bezier(0.4, 0, 0.2, 1)`).

10. **Start popovers at 0.95**
    Popover, tooltip, dan dialog tidak boleh membesar dari `scale: 0` (terlalu kartunis). Mulai dari `scale: 0.95` + `opacity: 0` menuju `scale: 1` + `opacity: 1`.

11. **Enter from the trigger**
    Setel `transform-origin` dan offset awal (`4px–8px`) mengarah dari posisi elemen pemicu (tombol yang diklik) sehingga jelas relasi sebab-akibatnya.

12. **Exit to the trigger**
    Saat ditutup, animasikan kembali menyusut (`0.95`) dan bergeser tipis menuju posisi pemicunya agar memori spasial pengguna tetap utuh.

13. **No bounce on everyday UI**
    Dilarang memakai spring memantul (`bounce > 0` / overshoot besar) pada tombol, menu, modal, atau form kontrol harian. Gunakan *critically damped spring* (`type: "spring", stiffness: 420, damping: 36, mass: 0.8`) atau `ease-out`.

14. **Don't tween while held**
    Saat elemen sedang ditekan atau di-drag (`pointerdown` / `whileDrag`), elemen wajib mengikuti pointer **1:1 tanpa delay tween/transition**. Baru aktifkan spring/easing setelah pointer dilepas (`pointerup`).

15. **Make exits 20% shorter**
    Animasi keluar tidak butuh perhatian penuh seperti animasi masuk. Jika durasi masuk `200ms`, buat durasi keluar `160ms` (20% lebih cepat) dengan easing cepat keluar.

16. **Overlap old & new states**
    Saat mengganti konten tab, langkah wizard, atau ikon status, buat state lama keluar sambil state baru masuk secara tumpang tindih (*crossfade / `AnimatePresence mode="popLayout"`*), hindari jeda kosong di tengah.

17. **Masks for reveals & colour**
    Gunakan `clip-path` (`inset(...)` / `circle(...)`) atau CSS `mask-image` untuk reveal teks, gambar, atau transisi perubahan warna tema/tombol yang tajam dan bersih tanpa merusak layout di sekitarnya.

18. **Crossfade icons + blur**
    Pergantian dua ikon dalam satu tombol (misal ikon Copy -> Check, Menu -> Close, Sun -> Moon) lebih mulus jika menggabungkan `opacity`, `scale` tipis (`0.85 -> 1`), dan `filter: blur(2px–4px)` selama `150ms–180ms`.

19. **Rubber band past bounds**
    Saat pengguna men-drag atau scroll melewati batas tepi kontainer, berikan tahanan elastis progresif (`dragElastic={0.15}`–`0.2`) lalu kembalikan ke batas dengan mulus saat dilepas.

20. **Reuse the same `layoutId`**
    Untuk indikator tab aktif, highlight pill, atau kartu yang melebar menjadi tampilan detail, gunakan `layoutId` yang sama di Motion (atau View Transitions API `view-transition-name` yang sama) agar transisi konteks terasa menyatu.

---

## Bagian B — 20 Katalog Efek Motion Dasar

Pilih hanya efek yang mendukung kejelasan informasi dan hierarki UI:

| # | Nama Efek | Kapan Dipakai | Teknik Ringkas (CSS / Motion) | Batas Disiplin |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Zoom through** | Navigasi masuk ke level hierarki lebih dalam (folder/canvas) | Scale `1 -> 1.08` + fade out pada layer lama; `0.94 -> 1` pada layer baru | Hindari scale > `1.15` agar tidak pusing |
| 2 | **Pop-in** | Munculnya badge notifikasi, toast, atau quick-action | Scale `0.92 -> 1` + opacity `0 -> 1` (`180ms` ease-out) | Jangan pakai bounce agresif |
| 3 | **Liquid transition** | Perpindahan blob indikator atau SVG filter gooey antar kontrol aktif | `layoutId` spring atau SVG `feGaussianBlur` + `feColorMatrix` | Pakai sangat selektif pada 1 kontrol fokus |
| 4 | **Count-up** | Menampilkan perubahan metrik angka nyata pada dashboard | Interpolasi angka + `tabular-nums` + animasi delta digit | Hanya saat angka memang berubah atau masuk viewport 1x |
| 5 | **Particles** | Konfirmasi pencapaian milestone besar (checkout selesai, level up) | Canvas 2D / burst DOM ringan maksimal 18–30 partikel cepat | Dilarang loop terus-menerus di background |
| 6 | **Mask transition** | Mengungkap foto produk, section baru, atau state split-view | `clip-path: inset(0 0 100% 0)` ke `inset(0 0 0% 0)` | Selalu GPU-composited (`clip-path`) |
| 7 | **Kinetic typography** | Menggarisbawahi kata kunci utama di hero editorial | Reveal kata/baris via overflow hidden + `translateY(100% -> 0)` + stagger `30ms` | Maksimal pada 1 headline utama, jangan seluruh paragraf |
| 8 | **Shape morph** | Ikon play/pause, menu/close, atau tombol menjadi loading pill | SVG path interpolation (`d` morph) atau animasi `border-radius` + ukuran | Jaga jumlah vertex SVG sama bila morph path |
| 9 | **Parallax** | Memberi kedalaman halus antara layer visual latar dan konten utama | CSS Scroll-Driven `animation-timeline: view()` atau `useScroll` + `useTransform` | Shift maksimal `15–40px` agar tidak mengganggu bacaan |
| 10 | **Glitch** | Aksen mikro untuk tema cyber/developer/error state spesifik | Offset slice `clip-path` singkat `80–150ms` pada hover/trigger | Terlarang untuk situs korporat/medis/keuangan |
| 11 | **Burst** | Feedback klik tombol like/bookmark/favorit | Ring SVG `scale(0.6 -> 1.4)` + opacity `1 -> 0` dalam `260ms` | Gunakan hanya pada aksi afektif positif |
| 12 | **Shape transition** | Kartu berubah bentuk menjadi bar atau panel detail | Shared `layoutId` dengan transisi `borderRadius` & dimensi | Pastikan teks di dalam tidak gepeng (`layout="position"`) |
| 13 | **Typewriter** | Demo prompt AI, terminal CLI, atau simulator kode interaktif | Reveal karakter bertahap dengan kursor kedip terukur | Jangan pernah dipakai untuk body copy atau heading statis penting |
| 14 | **Motion trail** | Menunjukkan kecepatan perpindahan elemen kanvas/pointer | Ghost frame 2–3 lapis dengan opacity menurun cepat (`0.25 -> 0`) | Matikan di perangkat low-power / reduced-motion |
| 15 | **Flip** | Kartu dua sisi (depan-belakang: ringkasan vs detail/kode) | `transform-style: preserve-3d`, `rotateY(180deg)`, `backface-visibility: hidden` | Pastikan kedua sisi terbaca jelas & fokus keyboard aman |
| 16 | **Liquid motion** | Gelombang atau elastisitas lembut saat drag/pull-to-refresh | Kurva Bezier SVG dinamis mengikuti posisi pointer drag | Kembalikan ke garis lurus saat idle |
| 17 | **Line draw** | Diagram alur, tanda tangan, atau ilustrasi teknis garis | Animasi `stroke-dashoffset` dari `pathLength` ke `0` (atau Motion `pathLength`) | Cocok untuk alur proses 3–5 langkah |
| 18 | **Overshoot** | Elemen maskot/stempel atau notifikasi perayaan khusus | Cubic-bezier `(0.34, 1.56, 0.64, 1)` ringan (`1 -> 1.03 -> 1`) | Terlarang di kontrol UI harian (Aturan A.13) |
| 19 | **Light sweep** | Kilau halus melewati tombol/kartu premium saat hover atau skeleton loading | Pseudo-element gradient miring bergerak `translateX(-100% -> 200%)` | Jalankan saat hover/loading, jangan loop konstan di CTA statis |
| 20 | **Impact shake** | Validasi input gagal atau PIN/password salah | `translateX([0, -6, 6, -4, 4, 0])` dalam `280ms` | Selalu pasangkan dengan pesan error teks yang jelas |

---

## Bagian C — 10 Signature Website Effects (Anti-AI Slop)

Efek berkarakter tinggi untuk membedakan produk dari template AI generik.

> [!IMPORTANT]
> **Aturan Ketat Penggunaan Signature Effects:**
> 1. Pilih **maksimal 1–2 efek signature** per situs/aplikasi yang benar-benar selaras dengan identitas brand dan narasi produk.
> 2. Wajib berjalan stabil di **60fps** (prioritaskan properti GPU-composited `transform`, `opacity`, `clip-path`; jalankan animasi berat hanya saat terlihat di viewport via `IntersectionObserver` / `whileInView`).
> 3. Wajib menghormati **`prefers-reduced-motion: reduce`** (sediakan fallback statis/crossfade sederhana lewat CSS media query dan `<MotionConfig reducedMotion="user">`).

1. **Liquid cursor reveal** — Lapisan visual alternatif atau detail tersembunyi terungkap mengikuti posisi kursor melalui radial mask / blob SVG yang terinterpolasi mulus (*lerp*). Nonaktifkan otomatis pada perangkat sentuh (`(hover: hover) and (pointer: fine)`).
2. **3D page flythrough** — Transisi scroll atau perpindahan section menembus sumbu Z (`perspective` + `translateZ`) untuk menampilkan lapisan produk secara kronologis.
3. **Object click momentum** — Objek fisik di hero/showcase berputar atau meluncur dengan fisika momentum dan redaman nyata sesuai arah dan kecepatan klik/tarik pengguna.
4. **Particle disintegration** — Elemen gambar atau state lama terurai menjadi partikel presisi saat dihapus/ditutup atau bertransisi (Canvas/WebGL ringan, sekali jalan, non-blocking).
5. **Genie scroll** — Elemen preview atau modal mengecil/memanjang secara terdistorsi halus menuju/dari dock atau tombol pemicu saat scroll atau minimize.
6. **3D product flip** — Showcase produk interaktif yang memutar objek/kartu dalam ruang 3D (`rotateX`/`rotateY` berbasis pointer atau tombol sudut pandang) untuk memeriksa sisi produk.
7. **Hyperspace tunnel** — Efek kedalaman fokus radial singkat saat melompat antar mode/dunia atau fase loading transisi berat; durasi singkat agar tidak memicu motion sickness.
8. **Clip-path reveal** — Koreografi pengungkapan editorial berbasis `clip-path` geometris sinkron dengan scroll progress (`useScroll` / `animation-timeline: scroll()`).
9. **Cylinder carousel** — Galeri item tersusun di permukaan silinder 3D (`rotateY` + `translateZ`) dengan snapping tegas ke item tengah dan kontrol keyboard/panah yang aksesibel.
10. **Agentic build** — Visualisasi terstruktur yang memperlihatkan antarmuka/kode/komponen tersusun langkah demi langkah secara sinkron dan deterministik (cocok untuk produk AI/developer tools), tanpa teks acak membingungkan.

---

## Bagian D — Section-by-Section Motion Rhythm (Wajib Hidup tapi Terkontrol)

- **Library:** paket resmi **`motion`** (`motion/react`, penerus resmi `framer-motion`). Cek API terbarunya lewat **Context7 MCP**; jangan memakai repo contoh pihak ketiga yang usang.
- **Tiap section utama** (Hero, Fitur/Layanan, Showcase/Interaktif, Bukti/Detail, Form/CTA) punya **minimal 1 animasi bermakna**, bukan halaman statis:
  - **Hero:** 1 centerpiece motion (scroll-linked atau entrance halus) + stagger teks `30ms`.
  - **Section konten/list:** scroll-triggered reveal (`whileInView`, `viewport={{ once: true, amount: 0.2 }}`) dengan `transform` & `opacity` saja, `ease-out`; dilarang bounce berlebihan.
  - **Komponen interaktif (tab, dropdown, toggle, kartu):** micro-interaction presisi (`layoutId`, scale `0.97` saat press, `150–250ms`).
- **Cancellable & accessible:** interaksi cepat yang memotong animasi sebelumnya tidak boleh merusak state akhir atau fokus; wajib hormati `prefers-reduced-motion: reduce` (render state akhir tanpa gerak).
