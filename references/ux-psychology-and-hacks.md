# Psikologi UX & Engineering Hacks

## Bagian A — 11 Prinsip Psikologi & Ergonomi

1. **Fitts's Law:** CTA utama/submit/aksi tersering paling besar, dekat zona jari/kursor (bawah layar mobile; kanan-bawah dialog); tombol destruktif (Hapus/Reset) jauh dari aksi utama.
2. **Von Restorff:** item yang berbeda paling diingat. **Satu warna aksen** khusus untuk indikator aktif/active tab/fokus utama; jangan dipakai di dekorasi lain.
3. **Object Constancy:** perubahan nilai/posisi/urutan harus *meluncur* (transisi terarah) agar mata melacak, bukan *hard swap*.
4. **Snapping:** picker, wheel, slider, carousel mengunci ke nilai utuh (`scroll-snap-type: x mandatory` + `scroll-snap-align: start`, atau pembulatan step saat drag release).
5. **Motion Blur:** perpindahan angka/ikon sangat cepat (ticker/slot counter) → `filter: blur(1–3px)` hanya di kecepatan puncak, hilang saat settle.
6. **Natural Mapping:** arah kontrol sesuai model mental fisik: picker tanggal/usia (lama ke atas, baru ke bawah, atau sesuai tuas/dial); volume naik ke atas/kanan; swipe kanan menutup ke kanan.
7. **Tabular Figures:** `font-variant-numeric: tabular-nums` (Tailwind `tabular-nums`) pada timer, harga, statistik, tabel finansial, badge counter (cegah *jitter*).
8. **Animate Only the Delta:** `1.249 → 1.250`: `1.2` diam, animasikan hanya digit yang berubah (`49 → 50`).
9. **Inertia:** flick/swipe pada daftar, drawer, dial meneruskan momentum (*decay*/`power3.out`) hingga berhenti di snap terdekat.
10. **Multimodal Feedback:** visual instan + haptic ringan (`navigator.vibrate(10)` di Android yang mendukung, untuk toggle/sukses krusial) atau audio cue opsional yang bisa dimatikan (mute default di web umum).
11. **Visual Cues (affordance):** perubahan tegas saat `:hover` & `:focus-visible` (kontras permukaan, border highlight, kursor `pointer`/`grab`, micro-shift 1–2px) pada semua kontrol interaktif.

## Bagian B — 10 UX & Engineering Hacks (Wajib di Kode)

1. **Disable on submit:** nonaktifkan tombol segera + loading state jelas.
   `<button type="submit" disabled={isSubmitting} aria-busy={isSubmitting}>`
2. **Bigger hit areas:** kontrol kecil (ikon close `16px`, checkbox, edit mini) min **`44x44px`** tanpa mengubah ukuran visual.
   `.icon-btn { position: relative } .icon-btn::after { content: ""; position: absolute; inset: -12px }`
3. **No theme flash (anti-FOUC):** inline blocking `<script>` di `<head>` (sebelum CSS/hydration) membaca `localStorage`/`prefers-color-scheme` lalu memasang class `dark` pada `<html>` (dibungkus `try/catch`).
4. **Image aspect ratios:** kunci rasio gambar/video/embed (CLS = 0).
   `<img width={1200} height={800} className="w-full h-auto aspect-[3/2] object-cover" />`
5. **Enter to submit:** input dalam `<form onSubmit>` + `<button type="submit">`, bukan `onClick` di `<div>`; di `<textarea>` pakai `Cmd/Ctrl + Enter`.
6. **Scroll margin:** header sticky/fixed → `scroll-margin-top` pada heading anchor, target ID, field error.
   `[id], h1, h2, h3, section { scroll-margin-top: 88px }` (tinggi header + 16px).
7. **Validate on blur:** validasi awal saat keluar field (`onBlur`); re-validasi `onChange` **hanya setelah** field touched/error agar pesan hilang begitu diperbaiki. Jangan memarahi di karakter pertama.
8. **Error states:** spesifik, ramah, beri solusi konkret, tepat di bawah field dengan `aria-invalid="true"` + `aria-describedby`. ❌ `"Invalid input."` ✅ `"Nomor WhatsApp minimal 10 digit angka (contoh: 081234567890)."`
9. **Pause toasts on hover:** timer toast berhenti saat `onMouseEnter`/`onFocus`, lanjut sisa waktu saat `onMouseLeave`/`onBlur` (agar sempat membaca/menekan "Undo").
10. **Open Graph images:** tiap halaman publik: title, description, url, canonical, image absolut `1200x630`, Twitter Card.
    Next.js: `metadata.openGraph.images = [{ url, width: 1200, height: 630 }]` + `twitter: { card: "summary_large_image", images: [url] }`.

## Bagian C — Layout Containment & Browser Polish

1. **Full-bleed & zoom-safe:** wrapper & section ber-skala (zoom/SVG/3D) pakai `overflow-x: clip` (bukan `hidden`, agar `sticky` jalan); background `width: 100%` tanpa celah saat resize/zoom 75–150%. `body, .section-scaled { overflow-x: clip; }`
2. **Balanced container:** `max-width` konsisten, terpusat (`margin-inline: auto`); tanpa setengah layar kosong di samping kartu/form desktop.
3. **Controlled `<textarea>`:** `resize: vertical` (atau `none`), `width: 100%`, `max-width: 100%`, `min-height`/`max-height`.
   `textarea { resize: vertical; width: 100%; max-width: 100%; min-height: 6rem; max-height: 20rem; }`
4. **Above-the-fold integrity:** headline, CTA, info utama hero utuh dalam `100svh` di 1280×720 & 1440×900; navbar selaras tema hero; overlay/kartu mengambang *fade out* bersih sebelum fase scroll/zoom utama.
5. **Browser & form polish:** `color-scheme: light dark` + `<meta name="theme-color">` (per skema bila perlu); `autocomplete` tepat (`name`, `email`, `tel`, `street-address`, dst.); `touch-action: manipulation` di kontrol interaktif; `:focus-visible` jelas di semua elemen interaktif.
6. **Light/Dark parity seluruh halaman:** semua section (hero, konten, showcase, pricing/spec, modal, sticky bar, footer) memakai token semantik (`--bg`, `--surface`, `--text`, `--muted`, `--border`) yang berbalik konsisten; tidak ada section nyangkut gelap/terang tak sengaja. *Inverted contrast band* yang disengaja tetap wajib AA (`4.5:1` teks normal, `3:1` teks besar/ikon) + batas rapi dengan section atas/bawah di **kedua mode**. Di `y = 0` headline tidak boleh terpotong navbar (`padding-top` ≥ tinggi navbar).

### C+. Resilient Text, Compact UI & IME
- `text-wrap: balance` hanya progressive enhancement; layout tetap rapi saat teks membungkus di berbagai lebar/zoom/ukuran font.
- Chip/badge: *wrap* rapi atau tombol `+n` klik-able; bila `truncate`, teks penuh tersedia untuk keyboard/pointer/touch; makna badge tidak hanya lewat warna.
- **IME-safe Enter:** shortcut `Enter`/`Cmd+Enter` cek `!e.nativeEvent.isComposing`.
