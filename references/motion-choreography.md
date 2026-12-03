# Koreografi Motion & Efek Web (60fps)

Baca setiap menambah transisi/micro-interaction/gesture/efek gerak. Cek syntax terbaru library (`motion/react`, GSAP, Three.js) via **Context7** (fallback **Fetch**).

## Bagian A — 20 Aturan Timing, Easing & Fisika UI

1. **Ease-out entrance:** cepat di awal, melambat saat tiba. `cubic-bezier(0.22, 1, 0.36, 1)` | Motion `ease: [0.22, 1, 0.36, 1]`.
2. **Dropdown 150–250ms** (optimal `180ms`); > `300ms` lambat.
3. **Stagger baris 30ms** (`staggerChildren: 0.03`), total stagger maks `250–300ms`.
4. **Scale `0.97` saat press** pada semua tombol/kartu interaktif: `active:scale-[0.97] transition-transform duration-100` | `whileTap={{ scale: 0.97 }}`.
5. **Stretch knob 12%:** thumb/toggle/pill yang bergerak cepat: squash-stretch maks `12%` searah gerak (`scaleX: 1.12, scaleY: 0.92`), kembali `1` saat berhenti.
6. **Stagger saat detail settle:** setelah kontainer (kartu/modal) tiba, detail (judul → subjudul → aksi) muncul bertahap `30–50ms`.
7. **Arc untuk perpindahan jauh** (item ke keranjang): lintasan melengkung (`offset-path` atau easing X/Y berbeda), bukan garis lurus.
8. **Pulse konfirmasi sukses** (bayar, simpan, salin): sekali, `scale: [1, 1.04, 1]` atau ring `300–450ms`; tidak berdenyut terus.
9. **Ease-in-out untuk move** elemen yang sudah di layar (reorder, tab indicator, sidebar collapse): `cubic-bezier(0.4, 0, 0.2, 1)`.
10. **Popover mulai `0.95`:** `scale: 0.95` + `opacity: 0` → `1`/`1`; bukan dari `scale: 0`.
11. **Enter from trigger:** `transform-origin` & offset awal `4–8px` dari arah pemicu.
12. **Exit to trigger:** tutup menyusut (`0.95`) & bergeser tipis ke pemicu.
13. **No bounce di UI harian** (tombol, menu, modal, form): pakai spring *critically damped* (`type: "spring", stiffness: 420, damping: 36, mass: 0.8`) atau `ease-out`.
14. **Don't tween while held:** saat `pointerdown`/`whileDrag` ikuti pointer **1:1 tanpa tween**; spring/easing setelah `pointerup`.
15. **Exit 20% lebih pendek** (masuk `200ms` → keluar `160ms`), easing cepat keluar.
16. **Overlap old & new:** state lama keluar sambil baru masuk (crossfade / `AnimatePresence mode="popLayout"`), tanpa jeda kosong.
17. **Masks untuk reveal & warna:** `clip-path` (`inset()`/`circle()`) atau `mask-image`, tanpa merusak layout.
18. **Crossfade ikon + blur** (Copy→Check, Menu→Close, Sun→Moon): `opacity` + `scale 0.85→1` + `blur(2–4px)` selama `150–180ms`.
19. **Rubber band** melewati batas drag/scroll: `dragElastic` `0.15–0.2`, kembali mulus saat lepas.
20. **`layoutId` yang sama** untuk indikator tab, highlight pill, kartu→detail (atau `view-transition-name` yang sama).

## Bagian B — 20 Efek Dasar (pilih yang menambah kejelasan)

| # | Efek | Kapan → Teknik | Batas |
| :-- | :-- | :-- | :-- |
| 1 | Zoom through | Masuk level lebih dalam → layer lama `1→1.08`+fade, baru `0.94→1` | Scale ≤ `1.15` |
| 2 | Pop-in | Badge, toast, quick-action → `0.92→1`+opacity, `180ms` | Tanpa bounce |
| 3 | Liquid transition | Indikator gooey antar kontrol → `layoutId` spring / `feGaussianBlur`+`feColorMatrix` | 1 kontrol fokus |
| 4 | Count-up | Metrik nyata → interpolasi + `tabular-nums` + delta digit | Saat berubah / masuk viewport 1x |
| 5 | Particles | Milestone besar → burst Canvas/DOM 18–30 partikel | Tanpa loop background |
| 6 | Mask transition | Foto produk, section baru → `clip-path: inset(0 0 100% 0)→inset(0)` | GPU-composited |
| 7 | Kinetic typography | Kata kunci hero → overflow hidden + `translateY(100%→0)` + stagger `30ms` | 1 headline utama |
| 8 | Shape morph | Play/pause, menu/close → interpolasi `d` SVG / `border-radius` | Vertex SVG sama |
| 9 | Parallax | Kedalaman latar vs konten → `animation-timeline: view()` / `useScroll`+`useTransform` | Shift `15–40px` |
| 10 | Glitch | Tema cyber/dev/error → slice `clip-path` `80–150ms` | Terlarang korporat/medis/keuangan |
| 11 | Burst | Like/bookmark → ring SVG `0.6→1.4`+opacity `1→0`, `260ms` | Aksi afektif positif |
| 12 | Shape transition | Kartu→bar/panel → shared `layoutId` + `borderRadius` | `layout="position"` |
| 13 | Typewriter | Demo prompt AI/terminal → reveal karakter + kursor kedip | Bukan body/heading statis |
| 14 | Motion trail | Kecepatan elemen → ghost 2–3 lapis, opacity `0.25→0` | Mati di low-power/reduced-motion |
| 15 | Flip | Kartu dua sisi → `preserve-3d`, `rotateY(180deg)`, `backface-visibility: hidden` | Kedua sisi terbaca, keyboard aman |
| 16 | Liquid motion | Drag/pull-to-refresh → Bezier SVG mengikuti pointer | Lurus saat idle |
| 17 | Line draw | Diagram alur, tanda tangan → `stroke-dashoffset` / `pathLength` | Proses 3–5 langkah |
| 18 | Overshoot | Maskot/stempel/perayaan → `cubic-bezier(0.34, 1.56, 0.64, 1)`, `1→1.03→1` | Terlarang di kontrol harian (A.13) |
| 19 | Light sweep | Kilau tombol/kartu premium → gradient miring `translateX(-100%→200%)` | Hover/loading saja |
| 20 | Impact shake | Validasi gagal/PIN salah → `translateX([0,-6,6,-4,4,0])` `280ms` | Selalu + pesan error teks |

## Bagian C — 10 Signature Website Effects

> **Aturan:** maks **1–2 efek** per situs; **60fps** (`transform`, `opacity`, `clip-path`; animasi berat hanya di viewport via `IntersectionObserver`/`whileInView`); hormati **`prefers-reduced-motion`** (fallback statis/crossfade + `<MotionConfig reducedMotion="user">`).

1. **Liquid cursor reveal:** layer alternatif terungkap mengikuti kursor (radial mask/blob SVG, *lerp*); nonaktif di sentuh (`(hover: hover) and (pointer: fine)`).
2. **3D page flythrough:** scroll/section menembus sumbu Z (`perspective` + `translateZ`).
3. **Object click momentum:** objek hero berputar/meluncur dengan momentum & redaman sesuai klik/tarik.
4. **Particle disintegration:** gambar/state lama terurai jadi partikel (Canvas/WebGL ringan, sekali jalan).
5. **Genie scroll:** preview/modal mengecil/memanjang halus ke/dari dock atau pemicu.
6. **3D product flip:** putar objek/kartu di ruang 3D (`rotateX`/`rotateY` via pointer/tombol sudut pandang).
7. **Hyperspace tunnel:** fokus radial singkat saat lompat mode/loading berat (hindari motion sickness).
8. **Clip-path reveal:** pengungkapan editorial `clip-path` sinkron scroll progress (`useScroll` / `animation-timeline: scroll()`).
9. **Cylinder carousel:** galeri silinder 3D (`rotateY` + `translateZ`), snap ke item tengah, keyboard/panah aksesibel.
10. **Agentic build:** UI/kode/komponen tersusun langkah demi langkah, deterministik (produk AI/dev tools), tanpa teks acak.

## Bagian D — Motion Rhythm per Section

- **Library:** `motion/react` (penerus `framer-motion`); cek API via Context7.
- **Tiap section utama ≥ 1 animasi bermakna:**
  - **Hero:** 1 centerpiece motion (scroll-linked/entrance halus) + stagger teks `30ms`.
  - **Konten/list:** `whileInView`, `viewport={{ once: true, amount: 0.2 }}`, `transform`+`opacity` saja, `ease-out`.
  - **Interaktif (tab, dropdown, toggle, kartu):** `layoutId`, scale `0.97` saat press, `150–250ms`.
- **Cancellable & accessible:** interupsi tak merusak state akhir/fokus; `prefers-reduced-motion: reduce` → state akhir tanpa gerak.

## Bagian E — Living & Reactive Motion

Dipakai bila user memilih **Intensitas Motion = Hidup** (Tahap 0) atau **Mode B**. Halaman tidak boleh terasa "mati" setelah entrance selesai. Semua pola: **60fps** (`transform`/`opacity` saja, `will-change` hanya pada elemen aktif), mati/statis di `prefers-reduced-motion`, pointer-effect hanya di `(hover: hover) and (pointer: fine)`.

1. **Scroll-linked depth:** `useScroll({ target, offset })` + `useTransform` pada hero centerpiece/objek 3D: parallax (`y` `15–40px`), scale (`1→1.08`) atau rotate (`≤ 8°`); `useSpring` ringan agar tidak patah.
2. **Pointer-reactive:**
   - **3D tilt** kartu/objek utama: `rotateX`/`rotateY` kecil (`≤ 6–8°`) dari posisi pointer (`useMotionValue` + `useSpring`, `perspective: 800–1200px`); kembali netral saat pointer keluar.
   - **Magnetic button** ringan: tarik `≤ 6–8px` ke arah kursor dalam radius dekat; hit area tidak bergeser.
   - **Sorotan cahaya halus** mengikuti kursor (radial-gradient dengan `--x/--y` di kartu/hero, opasitas rendah). **Tanpa debug HUD/koordinat** di layar.
3. **Subtle ambient idle:** objek 3D/hero mengambang/bernapas super pelan: siklus `6–10s`, `ease-in-out`, `repeat: Infinity, repeatType: "mirror"`, amplitudo kecil (`translateY ±6–10px`, `rotate ±1–2°`, `scale 1→1.02`). Jeda di luar viewport/tab tersembunyi; maks 1–2 elemen ambient per layar.
4. **Batas:** pointer-effect berhenti saat drag (A.14); tilt/ambient tidak menutupi teks/CTA; ambient untuk **satu centerpiece**, bukan dekorasi tiap kartu (Anti-Slop #5).

## Bagian F — True 3D & Kedalaman Nyata (`4A`/`4B`)

Dilarang "3D" palsu: SVG/gambar 2D datar yang hanya digeser kiri-kanan.

1. **`4A` `.glb`:** lazy-load viewer (`React.lazy`/`import()`, mount saat masuk viewport): `<model-viewer>` atau R3F `<Canvas>` + `drei` (`useGLTF`, `Environment`, `ContactShadows`). `rotation.y` ← `scrollYProgress` (spring) + drag berinersia; tilt pointer `≤ 8°`; `dpr ≤ 2`; `frameloop="demand"` saat idle/di luar viewport; `prefers-reduced-motion` → pose statis tanpa auto-rotate; poster ringan sebelum model siap.
2. **Fallback prosedural (`.glb` belum ada):** geometri 3D asli (`Lathe`/`Cylinder`/`Torus`/`RoundedBox`) + `MeshPhysicalMaterial` + lampu key/rim + environment & bayangan lembut, bergerak seperti `.glb`. Dilarang SVG/CSS 2D gepeng sebagai pengganti.
3. **`4B` `.webp`:** `perspective: 800–1200px` + `rotateX/Y ≤ 8°` dari pointer/scroll; bayangan kontak bergeser berlawanan; lapisan specular/kilau (gradient + `mix-blend-mode: screen`) bergerak lebih cepat dari objek; parallax 2–3 lapis (objek, bayangan, latar). Atau *turntable* 24–48 frame yang di-scrub scroll (preload bertahap, `<canvas>`).
