# Psikologi UX & Engineering Hacks Wajib

Panduan ini memastikan antarmuka tidak hanya rapi secara visual, tetapi terasa responsif, intuitif secara kognitif, dan bebas dari friksi micro-UX yang sering terlewat.

---

## Bagian A — 11 Prinsip Psikologi & Ergonomi Interaksi

1. **Fitts's Law**
   - **Aturan:** Waktu untuk menjangkau target berbanding lurus dengan jarak dan berbanding terbalik dengan ukuran target.
   - **Implementasi:** Buat CTA utama, tombol submit, dan aksi yang paling sering dipakai berukuran paling besar dan ditempatkan dekat zona alami jari/kursor (misal bagian bawah layar di mobile atau pojok kanan-bawah pada dialog konfirmasi). Jauhkan tombol destruktif (Hapus/Reset) dari aksi utama.

2. **Von Restorff Effect**
   - **Aturan:** Item yang secara visual berbeda di antara item seragam akan paling mudah diingat dan langsung menarik perhatian.
   - **Implementasi:** Gunakan **hanya satu warna aksen** khusus untuk indikator aktif, jarum pengukur, active tab marker, atau status fokus utama. Jangan menaruh warna aksen yang sama di dekorasi lain.

3. **Object Constancy**
   - **Aturan:** Perubahan nilai atau state tidak boleh membuat mata kehilangan konteks spasial.
   - **Implementasi:** Saat angka, posisi item, atau urutan berubah, buat nilainya meluncur (*slide* / transisi terarah) agar mata dapat melacak perpindahannya—bukan berkedip hilang lalu langsung berganti (*hard swap*).

4. **Snapping**
   - **Aturan:** Kontrol bertahap harus memberi kepastian posisi akhir, tidak mengambang di nilai tanggung.
   - **Implementasi:** Kontrol picker, wheel, range slider, atau carousel horizontal wajib mengunci rapi (*snap*) ke nilai bulat/satuan utuh (`scroll-snap-type: x mandatory` + `scroll-snap-align: start`, atau pembulatan step pada drag release).

5. **Motion Blur**
   - **Aturan:** Pergerakan sangat cepat pada mata manusia menghasilkan blur arah gerak secara alami.
   - **Implementasi:** Pada perpindahan angka berkecepatan tinggi (ticker/slot counter) atau transisi ikon cepat, tambahkan blur tipis searah/halus (`filter: blur(1px–3px)`) hanya selama fase kecepatan puncak, lalu hilangkan saat settle.

6. **Natural Mapping**
   - **Aturan:** Arah interaksi kontrol harus sesuai model mental fisik pengguna.
   - **Implementasi:** Pada scroll/picker tanggal atau usia, nilai yang lebih tua/masa lalu bergerak ke atas dan yang lebih baru/muda ke bawah (atau sesuai konvensi fisik tuas/dial); slider volume naik ke atas/kanan; swipe ke kanan menutup ke kanan.

7. **Tabular Figures**
   - **Aturan:** Angka yang terus berubah atau berbaris dalam kolom tidak boleh membuat teks di sebelahnya bergeser ke kiri-kanan (*jitter*).
   - **Implementasi:** Wajib terapkan `font-variant-numeric: tabular-nums;` (Tailwind: `tabular-nums`) pada timer, penghitung harga, statistik dashboard, tabel finansial, dan badge counter.

8. **Animate Only the Delta**
   - **Aturan:** Mengulang animasi seluruh blok angka saat hanya 1 digit berubah terasa berisik dan melelahkan.
   - **Implementasi:** Saat angka berubah dari `1.249` ke `1.250`, tahan `1.2` tetap diam dan animasikan **hanya digit `49 -> 50`** yang berubah.

9. **Inertia**
   - **Aturan:** Benda di dunia nyata memiliki momentum setelah didorong, bukan berhenti mendadak saat jari dilepas.
   - **Implementasi:** Gesture flick/swipe pada daftar, drawer, atau dial harus meneruskan momentum dengan perlambatan alami (*decay* / `power3.out` atau `momentum` physics) hingga berhenti halus di titik snap terdekat.

10. **Multimodal Feedback**
    - **Aturan:** Konfirmasi aksi krusial lebih meyakinkan bila menggabungkan sinyal visual dengan sinyal sensorik lain bila konteks perangkat mendukung.
    - **Implementasi:** Kombinasikan perubahan visual instan dengan haptic ringan (`navigator.vibrate(10)` pada perangkat mobile Android yang mendukung untuk aksi toggle/sukses krusial) atau audio cue opsional yang bisa dimatikan (mute default pada web umum, aktif pada aplikasi produktivitas/game/instrumen).

11. **Visual Cues**
    - **Aturan:** Pengguna harus tahu sebuah elemen bisa diklik, di-drag, atau diedit sebelum mereka menyentuhnya (*affordance*).
    - **Implementasi:** Berikan perubahan visual tegas saat `:hover` dan `:focus-visible` (perubahan kontras permukaan, border highlight, kursor `pointer` / `grab`, atau micro-shift 1–2px) pada seluruh kontrol interaktif.

---

## Bagian B — 10 Niche UX & Engineering Hacks (Wajib Diterapkan di Kode)

Setelah 10 hack ini, terapkan juga Bagian C (layout containment & browser polish).

1. **Disable on submit**
   Nonaktifkan tombol submit segera setelah form dikirim untuk mencegah klik ganda dan tampilkan loading state yang jelas.
   ```tsx
   <button type="submit" disabled={isSubmitting} aria-busy={isSubmitting}>
     {isSubmitting ? "Menyimpan..." : "Simpan Perubahan"}
   </button>
   ```

2. **Bigger hit areas**
   Semua kontrol interaktif kecil (ikon close `16px`, checkbox, tombol edit mini) wajib memiliki area klik/sentuh minimal **`44x44px`** tanpa merusak ukuran visual ikonnya.
   ```css
   .icon-btn {
     position: relative;
     /* ukuran visual ikon boleh 20x20px */
   }
   .icon-btn::after {
     content: "";
     position: absolute;
     inset: -12px; /* memperluas hit area minimal 44x44px */
   }
   ```

3. **No theme flash (Anti-FOUC)**
   Pasang inline blocking `<script>` tepat di dalam `<head>` (sebelum CSS/React hydration berjalan) untuk membaca preferensi tema dari `localStorage` atau `prefers-color-scheme` dan langsung memasang class `dark` pada `<html>`.
   ```html
   <script>
     (function () {
       try {
         var t = localStorage.getItem("theme");
         var dark = t === "dark" || (!t && window.matchMedia("(prefers-color-scheme: dark)").matches);
         if (dark) document.documentElement.classList.add("dark");
       } catch (e) {}
     })();
   </script>
   ```

4. **Image aspect ratios**
   Selalu kunci rasio dimensi pada gambar, video, dan embed agar browser menyisakan ruang sebelum media selesai diunduh (mencegah Cumulative Layout Shift / CLS = 0).
   ```tsx
   <img
     src="/foto-produk.webp"
     alt="Produk asli di meja kerja"
     width={1200}
     height={800}
     className="w-full h-auto aspect-[3/2] object-cover"
   />
   ```

5. **Enter to submit**
   Selalu bungkus input dalam elemen `<form onSubmit={...}>` semantik dengan `<button type="submit">`. Jangan hanya mengandalkan `onClick` pada `<div>` atau `<button type="button">` sehingga menekan `Enter` di dalam input tetap memicu submit secara natural (kecuali di `<textarea>`, gunakan `Cmd/Ctrl + Enter` bila relevan).

6. **Scroll margin**
   Jika halaman memiliki sticky/fixed header, wajib tambahkan `scroll-margin-top` pada seluruh heading anchor dan target ID agar judul tidak terpotong di balik navbar saat user mengklik link `#section` atau melompat ke error field.
   ```css
   [id], h1, h2, h3, section {
     scroll-margin-top: 88px; /* sesuaikan tinggi sticky header + 16px buffer */
   }
   ```

7. **Validate on blur**
   Jangan langsung memarahi pengguna dengan teks error merah pada karakter pertama yang baru diketik! Jalankan validasi awal saat user keluar dari field (`onBlur`), dan lakukan re-validasi `onChange` **hanya setelah** field tersebut sudah berstatus touched/error agar pesan error langsung hilang begitu diperbaiki.

8. **Error states**
   Pesan error harus memenuhi 4 syarat: (1) spesifik menyebut penyebabnya, (2) bernada ramah, (3) memberi solusi konkret, dan (4) muncul tepat di bawah field terkait dengan atribut aksesibilitas `aria-invalid="true"` serta `aria-describedby`.
   - *Buruk:* `"Invalid input."`
   - *Benar:* `"Nomor WhatsApp minimal 10 digit angka (contoh: 081234567890)."`

9. **Pause toasts on hover**
   Setiap toast/notifikasi otomatis yang memiliki countdown timer **wajib** menghentikan sementara timer-nya saat pointer berada di atas toast (`onMouseEnter` / `onFocus`) dan melanjutkan sisa waktunya saat pointer keluar (`onMouseLeave` / `onBlur`), agar pengguna sempat membaca pesan panjang atau menekan tombol "Undo".

10. **Open Graph images**
    Setiap halaman publik wajib memiliki metadata Open Graph dan Twitter Card yang lengkap (title, description, url, canonical, image `1200x630px` absolut) agar tautan yang dibagikan ke WhatsApp, X, Slack, atau LinkedIn tampil rapi dan kredibel.
    ```tsx
    // Contoh Next.js Metadata API
    export const metadata = {
      title: "Nama Halaman — Produk",
      description: "Penjelasan singkat konkret fungsi halaman.",
      openGraph: {
        title: "Nama Halaman — Produk",
        description: "Penjelasan singkat konkret fungsi halaman.",
        url: "https://domain.com/halaman",
        type: "website",
        images: [{ url: "https://domain.com/og-cover.png", width: 1200, height: 630 }],
      },
      twitter: {
        card: "summary_large_image",
        images: ["https://domain.com/og-cover.png"],
      },
    };
    ```

---

## Bagian C — Layout Containment & Browser Polish (Wajib)

1. **Full-bleed & zoom-safe overflow**
   Wrapper halaman dan section beranimasi skala (zoom/SVG/3D) memakai `overflow-x: clip`, bukan `hidden`, agar `position: sticky` tetap bekerja. Background section wajib `width: 100%` tanpa celah di kanan saat window di-resize atau browser di-zoom 75%–150%.
   ```css
   body, .section-scaled { overflow-x: clip; }
   ```

2. **Balanced container alignment**
   Semua container isi memakai skala `max-width` yang konsisten dan terpusat simetris (`margin-inline: auto`). Jangan sisakan setengah layar kosong di samping kartu atau form pada desktop.

3. **Controlled `<textarea>`**
   Semua `<textarea>` memakai `resize: vertical` (atau `none`), `width: 100%`, `max-width: 100%`, serta `min-height` dan `max-height` agar kotak tidak bisa ditarik keluar layout.
   ```css
   textarea { resize: vertical; width: 100%; max-width: 100%; min-height: 6rem; max-height: 20rem; }
   ```

4. **Above-the-fold integrity & clean scroll handoff**
   Headline, CTA, dan info utama hero tampil utuh dalam `100svh` di laptop umum (1280×720 dan 1440×900), tidak terpotong di bawah. Navbar selaras dengan tema hero. Overlay atau kartu mengambang di hero harus *fade out* bersih sebelum transisi scroll/zoom masuk fase utama.

5. **Browser & form polish**
   - `color-scheme: light dark` plus `<meta name="theme-color">` (satu per skema bila perlu).
   - Atribut `autocomplete` yang tepat pada input (`name`, `email`, `tel`, `street-address`, dan sebagainya).
   - `touch-action: manipulation` pada kontrol interaktif.
   - `:focus-visible` yang jelas pada semua elemen interaktif.

### C+. Resilient Text, Compact UI & IME
- **Heading wrapping:** `text-wrap: balance` hanya progressive enhancement; layout tetap rapi saat teks membungkus alami di berbagai lebar layar, zoom, dan ukuran font.
- **Chip/badge & truncation:** kumpulan tag membungkus rapi (*wrap*) atau memakai tombol `+n` yang bisa diklik. Bila teks terpaksa `truncate`, sediakan akses ke teks penuh untuk keyboard, pointer, dan touch. Makna badge tidak boleh bergantung pada warna saja.
- **IME-safe Enter:** shortcut `Enter` / `Cmd+Enter` pada form wajib mengecek `!e.nativeEvent.isComposing` agar tidak submit paksa saat user mengetik dengan IME.
