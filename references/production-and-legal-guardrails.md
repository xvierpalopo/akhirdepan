# Production, Edge-Case & Legal Guardrails (Pre-Release Audit)

Jalankan seluruh audit di bawah ini **sebelum menyatakan task selesai atau siap rilis produksi**. Jika local dev server berjalan dan browser tool aktif (**Claude in Chrome**, `chrome-devtools`, atau `browser-use`) tersedia, verifikasi poin UI/browser secara langsung di browser nyata.

---

## Bagian A — 17 Cara Aplikasi Vibe-Coded Sering Rusak (Edge-Case & Resilience)

### 1. Bad connection
- **Risiko:** UI membeku selamanya, spinner tak berhenti, atau crash tanpa pesan saat jaringan lambat/terputus.
- **Wajib Tangani:** Pasang loading state eksplisit, request timeout (`AbortSignal.timeout`), tombol "Coba Lagi" (*retry*), dan banner/status offline yang jelas.

### 2. Big text
- **Risiko:** Teks meluber, terpotong `overflow-hidden`, atau tombol bertumpuk saat pengguna memperbesar ukuran font browser/OS (`20px–24px+` / 200%).
- **Wajib Tangani:** Gunakan unit relatif (`rem`/`em`) untuk tipografi dan kontainer fleksibel (`min-h-[...]` alih-alih fixed `h-[...]`), serta izinkan teks membungkus (*wrap*) pada kartu dan tombol.

### 3. Save is lost
- **Risiko:** Pengguna mengetik form panjang lalu tidak sengaja me-refresh, menutup tab, atau berpindah halaman dan seluruh isiannya hilang.
- **Wajib Tangani:** Terapkan autosave draft ke `localStorage`/`sessionStorage` (untuk data non-sensitif) dan/atau pasang konfirmasi `beforeunload` + guard navigasi internal saat form berstatus `isDirty`.

### 4. Dark mode
- **Risiko:** Teks hitam di atas latar gelap, border hilang, shadow terlalu pekat, ikon SVG tetap hitam pekat, atau FOUC flash putih saat reload.
- **Wajib Tangani:** Audit seluruh permukaan, teks, border, placeholder input, grafik, dan SVG di light mode dan dark mode; pastikan kontras minimal WCAG AA (`4.5:1` teks normal) serta pasang anti-FOUC inline script.

### 5. Charged twice
- **Risiko:** Pengguna menekan tombol bayar/checkout dua kali saat jaringan lambat sehingga saldo terpotong dua kali atau order ganda terbuat.
- **Wajib Tangani:** Kunci tombol segera saat submit (`disabled` + loading), serta kirim **`Idempotency-Key` unik per sesi checkout** dan validasi di sisi server agar request duplikat mengembalikan transaksi yang sama.

### 6. Back wipes it
- **Risiko:** Pengguna memfilter daftar, memilih tab, berpindah halaman pagination, atau mengisi multi-step form, lalu mengklik detail dan menekan tombol Back browser—semua state kembali ke awal.
- **Wajib Tangani:** Sinkronkan state filter, tab, sort, pencarian, dan langkah/pagination ke **URL search params** (`?tab=...&q=...&page=...`) atau history state.

### 7. Long name
- **Risiko:** Nama pengguna, judul produk, atau alamat email sepanjang 80+ karakter tanpa spasi memecahkan layout flexbox/grid atau mendorong tombol aksi keluar layar.
- **Wajib Tangani:** Terapkan `min-w-0` pada flex/grid children, gunakan `truncate` (`text-ellipsis overflow-hidden whitespace-nowrap`) untuk single-line, `line-clamp-2`/`3` untuk kartu, dan `break-words` (`overflow-wrap: anywhere`) untuk URL/ID panjang.

### 8. Rotate
- **Risiko:** Layout tampak aman di portrait, tetapi modal terpotong, header menutupi seluruh layar, atau `100vh` tertutup address bar di mobile landscape.
- **Wajib Tangani:** Gunakan `100dvh` (`min-h-dvh`) alih-alih `100vh`, pastikan modal/drawer memiliki `max-h-[90dvh] overflow-y-auto`, dan uji viewport portrait (`390x844`) maupun landscape (`844x390`).

### 9. Script in name (XSS)
- **Risiko:** Pengguna memasukkan `<img src=x onerror=alert(1)>` atau `<script>` ke kolom nama/komentar/bio dan tereksekusi di browser pengguna lain.
- **Wajib Tangani:** Selalu escape/render sebagai teks biasa; **dilarang keras** memasukkan input user ke `dangerouslySetInnerHTML`, `innerHTML`, atau `eval`. Jika wajib merender Markdown/HTML kaya, wajib lewat sanitizer ketat (seperti DOMPurify dengan allowlist) di server dan client.

### 10. Empty & zero states
- **Risiko:** Saat database kosong, hasil pencarian 0, atau user baru pertama kali masuk, tampilan hanya berupa layar putih kosong, tabel rusak, atau error `undefined`.
- **Wajib Tangani:** Desain tampilan *empty state* yang rapi, informatif, menjelaskan mengapa data kosong, dan menyediakan 1 CTA jelas (misal "Buat Proyek Pertama" atau "Reset Filter").

### 11. Race conditions & stale requests
- **Risiko:** Saat user mengetik cepat di search bar atau berpindah tab cepat, response API dari request lama datang lebih lambat dan menimpa data terbaru di layar.
- **Wajib Tangani:** Gunakan `AbortController` untuk membatalkan request sebelumnya, terapkan debounce (`250–350ms`) pada live search, atau kelola via query library (`TanStack Query` / `SWR`) dengan query key terikat parameter.

### 12. Timezone, date & currency precision
- **Risiko:** Tanggal tampil bergeser 1 hari karena beda UTC vs lokal, Safari memunculkan `Invalid Date` dari format string non-ISO, atau kalkulasi harga menghasilkan angka aneh seperti `19.990000000000002`.
- **Wajib Tangani:** Simpan timestamp dalam UTC ISO-8601 dan format ke zona waktu lokal saat render (`Intl.DateTimeFormat`); hindari parsing string non-ISO (`"2026-12-02 10:00"` -> gunakan `"2026-12-02T10:00:00Z"`); hitung seluruh nominal uang dalam **integer satuan terkecil** (rupiah utuh atau sen), bukan floating-point mentah.

### 13. iOS Safari & mobile viewport quirks
- **Risiko:** iOS Safari otomatis melakukan zoom-in paksa saat user tap input ber-font `< 16px`, sticky bottom button tertutup virtual keyboard, atau fitur penting tersembunyi di balik `:hover`.
- **Wajib Tangani:** Setel `font-size >= 16px` (`text-base`) pada semua `<input>`, `<select>`, dan `<textarea>` di mobile; jangan menaruh aksi kritis hanya di `:hover` (gunakan tap/toggle); uji posisi sticky CTA saat keyboard virtual muncul.

### 14. Zombie modals & scroll-lock leaks
- **Risiko:** Modal/drawer tidak bisa ditutup dengan tombol `Esc`, fokus keyboard lepas ke belakang layar, atau setelah navigasi dari modal, `document.body` masih terkunci `overflow: hidden` sehingga halaman tidak bisa di-scroll.
- **Wajib Tangani:** Pastikan modal menutup via `Esc` dan klik backdrop, menerapkan focus trap + mengembalikan fokus ke tombol pemicu saat tutup, dan selalu membersihkan scroll-lock di cleanup `useEffect` / unmount.

### 15. File upload bombs & corrupt media
- **Risiko:** User mengunggah file 500MB yang menjatuhkan server, mengunggah file `.exe`/`.svg` berbahaya yang disamarkan jadi gambar, atau gambar gagal dimuat meninggalkan ikon broken image jelek.
- **Wajib Tangani:** Validasi batas ukuran file, ekstensi, dan MIME type asli (magic bytes jika perlu) di **client dan server**; pasang handler `onError` pada `<img>` agar beralih ke fallback avatar/inisial atau placeholder bersih.

### 16. Multi-tab & session expiry drift
- **Risiko:** Token login kedaluwarsa atau user logout di tab lain; saat user menekan "Simpan" di tab pertama, request gagal diam-diam atau redirect paksa ke `/login` yang membuang seluruh form yang sudah diketik.
- **Wajib Tangani:** Tangani response `401 Unauthorized` secara halus: simpan draft sementara atau tampilkan modal re-auth tanpa membuang state form, dan sinkronkan status logout lintas tab (`storage` event / `BroadcastChannel`).

### 17. Keyboard navigation & reduced motion
- **Risiko:** User keyboard/screen reader tidak bisa menekan `<div onClick>` karena tidak fokus-able, atau user sensitif vestibuler mual karena animasi paralaks/zoom paksa.
- **Wajib Tangani:** Selalu pakai elemen semantik (`<button>`, `<a href>`, `<input>`) dengan indikator `:focus-visible` yang kontras; patuhi `@media (prefers-reduced-motion: reduce)` dan `<MotionConfig reducedMotion="user">`.

---

## Bagian B — 19 Cara Aplikasi Bisa Dituntut atau Dieksploitasi (Keamanan, Eksploitasi & Legal)

### 1. No privacy policy
- **Risiko:** Pelanggaran regulasi perlindungan data (UU PDP Indonesia, GDPR, CCPA) jika aplikasi mengumpulkan email, nama, analitik, atau cookie tanpa transparansi.
- **Guardrail Wajib:** Sediakan halaman dan link **Privacy Policy** (serta Terms of Service) yang mudah diakses di footer dan sebelum proses registrasi/pengumpulan data.

### 2. API key in the frontend
- **Risiko:** Kebocoran secret API key (OpenAI/Gemini, Stripe secret, Twilio, database service role) yang tertanam di bundle JS client (`NEXT_PUBLIC_*`, `VITE_*`, atau file JS publik) sehingga dikuras pihak lain dalam hitungan menit.
- **Guardrail Wajib:** Dilarang keras menaruh secret key di kode frontend. Seluruh panggilan API ber-secret wajib diproxy lewat backend, API Route, Server Action, atau Edge Function.

### 3. Texts without consent
- **Risiko:** Tuntutan hukum anti-spam/privasi karena mengirim SMS, WhatsApp blast, atau email marketing tanpa persetujuan eksplisit pengguna.
- **Guardrail Wajib:** Wajib gunakan mekanisme **opt-in eksplisit** (checkbox tidak tercentang otomatis, mencatat timestamp & sumber persetujuan) dan sediakan tombol unsubscribe/opt-out yang berfungsi.

### 4. No Row Level Security (RLS)
- **Risiko:** Siapa pun yang memiliki anon key publik (seperti pada Supabase/PostgREST) bisa membaca, mengubah, atau menghapus seluruh tabel database user lain lewat curl.
- **Guardrail Wajib:** Aktifkan **Row Level Security (RLS)** pada **setiap tabel** sebelum produksi, tulis policy ketat berbasis `auth.uid()`, dan uji akses lintas user.

### 5. Kids' data, no parent OK
- **Risiko:** Pelanggaran berat regulasi perlindungan anak (COPPA, GDPR-K, UU PDP pasal data anak) bila aplikasi diakses anak di bawah umur tanpa verifikasi persetujuan orang tua/wali.
- **Guardrail Wajib:** Terapkan age-gate atau larangan usia minimum yang jelas di alur registrasi, dan blokir pengumpulan/pelacakan data anak di bawah umur kecuali tersedia alur *verifiable parental consent*.

### 6. No rate limit on SMS / sensitive endpoints
- **Risiko:** Penyerang membombardir endpoint kirim OTP SMS, reset password, email, atau endpoint AI hingga tagihan membengkak (*SMS pumping / denial of wallet*) dan brute-force akun.
- **Guardrail Wajib:** Wajib pasang **rate limiting** (per IP, per user ID, dan per nomor telepon/email) plus proteksi anti-bot yang sesuai pada seluruh endpoint OTP, auth, email, dan AI berbiaya.

### 7. Google Fonts not self-hosted
- **Risiko:** Hotlinking langsung ke CDN `fonts.googleapis.com` mengirim IP address pengunjung ke pihak ketiga (permasalahan kepatuhan GDPR di beberapa yurisdiksi) serta menambah latensi DNS/TLS eksternal.
- **Guardrail Wajib:** Selalu **self-host** seluruh file font (misal via `next/font/google` yang mengunduh saat build, atau file `.woff2` lokal di direktori aset proyek).

### 8. No spending limit
- **Risiko:** Bug infinite loop di kode atau lonjakan trafik/serangan API membuat tagihan AI API, cloud serverless, atau SMS gateway meledak hingga jutaan rupiah dalam semalam.
- **Guardrail Wajib:** Berikan peringatan eksplisit kepada developer/pemilik proyek untuk memasang **hard spending limit / billing cap & budget alert** di dashboard penyedia AI API, cloud, dan gateway berbayar sebelum go-live.

### 9. Face scans, no consent
- **Risiko:** Pelanggaran hukum data biometrik ketat (BIPA, GDPR Art. 9, UU PDP data spesifik) jika aplikasi memindai, mengekstrak, atau menyimpan wajah/sidik jari/suara tanpa izin tertulis yang spesifik.
- **Guardrail Wajib:** Dilarang memproses atau menyimpan data biometrik tanpa alur *informed consent* terpisah yang jelas tujuan, masa simpan, dan opsi penolakannya.

### 10. Chatbot invents a policy
- **Risiko:** AI chatbot customer service mengarang promo fiktif, menjanjikan refund penuh, atau membuat garansi ilegal yang bisa menjadi bukti gugatan konsumen terhadap perusahaan.
- **Guardrail Wajib:** Tanamkan guardrail tegas di system prompt AI agar chatbot hanya menjawab berdasarkan basis pengetahuan resmi, dilarang keras mengarang diskon/refund/garansi/kebijakan, dan wajib melakukan eskalasi ke manusia untuk keputusan finansial/hukum.

### 11. IDOR (Insecure Direct Object Reference)
- **Risiko:** User A mengganti parameter URL `/api/invoices/102` menjadi `/api/invoices/103` dan berhasil membaca atau menghapus data milik User B.
- **Guardrail Wajib:** Di setiap endpoint backend/API dan query database, jangan hanya mengecek apakah user sudah login—selalu verifikasi kepemilikan (`WHERE id = $1 AND user_id = $currentUserId` atau cek role/organisasi).

### 12. Client-side trust (Price / Role tampering)
- **Risiko:** Penyerang memodifikasi payload request dari browser (`price: 100`, `discount: 99%`, `role: "admin"`, `isPro: true`) dan server langsung mempercayainya.
- **Guardrail Wajib:** Dilarang keras mempercayai harga, subtotal, diskon, status langganan, atau role dari frontend. Selalu hitung ulang harga dari database di server dan verifikasi hak akses dari sesi server-side.

### 13. Unverified webhooks
- **Risiko:** Penyerang mengirim POST palsu ke `/api/webhooks/payment` dengan payload `status: "PAID"` untuk mendapatkan produk gratis tanpa membayar.
- **Guardrail Wajib:** Setiap endpoint webhook (Midtrans, Xendit, Stripe, Auth, dll) wajib memverifikasi **cryptographic signature / secret header** resmi penyedia sebelum memproses perubahan status apa pun.

### 14. Public storage buckets
- **Risiko:** Bucket S3, Cloudflare R2, atau Supabase Storage disetel `public-read`, sehingga file sensitif pengguna (KTP, invoice, bukti transfer, dokumen privat) bisa diindeks atau ditebak URL-nya oleh siapa saja.
- **Guardrail Wajib:** Setel seluruh bucket dokumen sensitif sebagai **private**, dan layani unduhan/preview hanya melalui **signed URL berbatas waktu singkat** setelah lolos verifikasi kepemilikan.

### 15. Leaked secrets & `.env` hygiene
- **Risiko:** File `.env` ikut ter-commit ke Git, token rahasia tercetak di `console.log` server, atau pesan error `500` membocorkan stack trace dan query SQL ke browser pengguna.
- **Guardrail Wajib:** Pastikan `.env*` tercantum di `.gitignore`, bersihkan seluruh kredensial dari log produksi, dan kembalikan pesan error generik + correlation ID ke client saat terjadi error internal.

### 16. Open redirect & SSRF
- **Risiko:** Parameter `?redirect=https://evil.com` dimanfaatkan untuk phishing berkedok domain resmi, atau fitur preview URL/avatar fetch dipaksa server mengakses metadata cloud internal (`169.254.169.254` / `localhost`).
- **Guardrail Wajib:** Validasi seluruh target redirect terhadap *allowlist* path relatif/domain resmi, dan blokir IP privat/loopback/link-local serta validasi protokol `https:` pada fitur server-side fetch.

### 17. Prompt injection & over-privileged AI
- **Risiko:** Input pengguna atau dokumen eksternal menyisipkan instruksi berbahaya yang membajak AI untuk membocorkan system prompt, memanggil tool sensitif, atau menjalankan aksi destruktif.
- **Guardrail Wajib:** Pisahkan instruksi sistem dan data user secara struktural, terapkan prinsip *least privilege* (AI tidak boleh memiliki akses query SQL bebas atau mutasi destruktif tanpa konfirmasi eksplisit), dan sanitasi output AI sebelum dieksekusi/dirender.

### 18. Slopsquatting / hallucinated packages
- **Risiko:** Memasang nama package fiktif hasil tebakan/halusinasi AI yang sudah didaftarkan penyerang di npm/PyPI berisi malware pencuri kredensial.
- **Guardrail Wajib:** Sebelum menjalankan `npm install` atau `pip install`, wajib verifikasi keabsahan nama package, maintainer resmi, dan popularitasnya di registry resmi atau dokumentasi Context7/Fetch.

### 19. Account deletion & data export
- **Risiko:** Aplikasi mengizinkan pendaftaran akun dengan mudah tetapi tidak menyediakan cara menghapus akun/data pribadi secara permanen—melanggar UU PDP, GDPR, serta syarat wajib App Store/Play Store.
- **Guardrail Wajib:** Sediakan alur mandiri yang jelas di pengaturan akun untuk mengekspor data pengguna dan menghapus akun beserta data pribadinya secara permanen (dengan konfirmasi ulang yang aman).
