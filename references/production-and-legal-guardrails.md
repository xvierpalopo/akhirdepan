# Production, Edge-Case & Legal Guardrails (Pre-Release Audit)

Jalankan **sebelum menyatakan selesai/siap rilis**; bila server lokal & browser tool aktif, verifikasi poin UI di browser nyata.

## Bagian A — 17 Edge-Case & Resilience (Risiko → Wajib)

1. **Bad connection:** UI beku/spinner abadi → loading state, `AbortSignal.timeout`, tombol "Coba Lagi", banner offline.
2. **Big text:** meluber/terpotong saat font `20–24px+`/200% → `rem`/`em`, `min-h-[...]` bukan `h-[...]`, teks boleh wrap.
3. **Save is lost:** form panjang hilang saat refresh/tutup tab → autosave draft `localStorage`/`sessionStorage` (non-sensitif) dan/atau `beforeunload` + guard navigasi saat `isDirty`.
4. **Dark mode:** teks gelap di latar gelap, border hilang, SVG hitam, FOUC putih → audit semua permukaan/teks/border/placeholder/grafik/SVG di light & dark, kontras WCAG AA (`4.5:1`), anti-FOUC script. **Full-scroll sweep:** scroll *setiap* section atas→bawah di Light **dan** Dark (bukan hanya `y = 0`): cari section nyangkut gelap/terang, teks redup/hilang, batas kasar, headline terpotong navbar.
5. **Charged twice:** klik bayar dua kali → `disabled` + loading dan **`Idempotency-Key` per sesi checkout** divalidasi server (duplikat = transaksi sama).
6. **Back wipes it:** filter/tab/pagination/multi-step hilang saat Back → sinkron ke **URL search params** (`?tab=&q=&page=`) atau history state.
7. **Long name:** 80+ karakter tanpa spasi memecah flex/grid → `min-w-0`, `truncate`, `line-clamp-2/3`, `break-words` (`overflow-wrap: anywhere`) untuk URL/ID.
8. **Rotate:** modal terpotong, `100vh` tertutup address bar → `100dvh` (`min-h-dvh`), modal/drawer `max-h-[90dvh] overflow-y-auto`, uji `390x844` & `844x390`.
9. **Script in name (XSS):** `<img src=x onerror=alert(1)>`/`<script>` di input → render sebagai teks; **dilarang** `dangerouslySetInnerHTML`/`innerHTML`/`eval` dengan input user; HTML/Markdown kaya via sanitizer ketat (DOMPurify + allowlist) di server & client.
10. **Empty & zero states:** DB kosong/hasil 0/user baru → empty state rapi, jelaskan sebabnya, 1 CTA jelas ("Buat Proyek Pertama", "Reset Filter").
11. **Race conditions:** response lama menimpa data baru → `AbortController`, debounce `250–350ms`, atau `TanStack Query`/`SWR` dengan query key terikat parameter.
12. **Timezone, date & currency:** tanggal geser 1 hari, `Invalid Date` Safari, `19.990000000000002` → simpan UTC ISO-8601, format lokal via `Intl.DateTimeFormat`, hindari parsing non-ISO, uang dalam **integer satuan terkecil**.
13. **iOS Safari & mobile viewport:** auto-zoom input `< 16px`, sticky CTA tertutup keyboard, aksi hanya di `:hover` → `font-size >= 16px` di `<input>`/`<select>`/`<textarea>`, aksi kritis tidak hanya di hover, uji sticky CTA saat keyboard muncul.
14. **Zombie modals & scroll-lock:** tak bisa `Esc`, fokus lepas, `body` tetap `overflow: hidden` → tutup via `Esc` & backdrop, focus trap + kembalikan fokus ke pemicu, bersihkan scroll-lock di cleanup `useEffect`/unmount.
15. **File upload bombs & corrupt media:** file 500MB, `.exe`/`.svg` berbahaya, gambar rusak → validasi ukuran, ekstensi, MIME asli (magic bytes) di **client & server**; `onError` `<img>` → fallback bersih.
16. **Multi-tab & session expiry:** token kedaluwarsa/logout di tab lain, "Simpan" gagal diam-diam atau redirect `/login` membuang form → tangani `401` halus (simpan draft / modal re-auth tanpa buang state), sinkron logout lintas tab (`storage` event / `BroadcastChannel`).
17. **Keyboard nav & reduced motion:** `<div onClick>` tak fokus-able, paralaks memicu mual → elemen semantik (`<button>`, `<a href>`, `<input>`) + `:focus-visible` kontras; `@media (prefers-reduced-motion: reduce)` + `<MotionConfig reducedMotion="user">`.

## Bagian B — 19 Risiko Keamanan, Eksploitasi & Legal (Risiko → Guardrail)

1. **No privacy policy:** langgar UU PDP/GDPR/CCPA → **Privacy Policy** + **Terms** mudah diakses di footer dan sebelum registrasi/pengumpulan data.
2. **API key in the frontend:** secret (OpenAI/Gemini, Stripe secret, Twilio, DB service role) di bundle (`NEXT_PUBLIC_*`, `VITE_*`) → **dilarang**; proxy via backend/API Route/Server Action/Edge Function.
3. **Texts without consent:** SMS/WA blast/email marketing tanpa izin → **opt-in eksplisit** (checkbox tidak tercentang otomatis, catat timestamp & sumber) + unsubscribe yang berfungsi.
4. **No Row Level Security:** anon key publik (Supabase/PostgREST) bisa baca/ubah/hapus semua tabel → **RLS di setiap tabel** sebelum produksi, policy `auth.uid()` ketat, uji lintas user.
5. **Kids' data, no parent OK:** langgar COPPA/GDPR-K/UU PDP → age-gate jelas; blokir pengumpulan data anak tanpa *verifiable parental consent*.
6. **No rate limit (SMS/sensitive endpoints):** SMS pumping/denial of wallet/brute-force → **rate limit** per IP, user ID, nomor/email + anti-bot di OTP, auth, email, endpoint AI berbiaya.
7. **Google Fonts not self-hosted:** hotlink `fonts.googleapis.com` membocorkan IP pengunjung (GDPR) + latensi → selalu **self-host** (`next/font/google` saat build atau `.woff2` lokal).
8. **No spending limit:** loop bug/serangan meledakkan tagihan AI API/serverless/SMS → peringatkan pemilik memasang **hard spending cap & budget alert** sebelum go-live.
9. **Face scans, no consent:** biometrik (BIPA, GDPR Art. 9, UU PDP) → dilarang memproses/menyimpan tanpa *informed consent* terpisah (tujuan, masa simpan, opsi menolak).
10. **Chatbot invents a policy:** bot mengarang promo/refund/garansi → system prompt: jawab hanya dari basis pengetahuan resmi, dilarang mengarang diskon/refund/garansi/kebijakan, eskalasi ke manusia untuk keputusan finansial/hukum.
11. **IDOR:** `/api/invoices/102` → `103` membaca data user lain → tiap endpoint/query verifikasi **kepemilikan** (`WHERE id = $1 AND user_id = $currentUserId` / role / organisasi), bukan sekadar login.
12. **Client-side trust:** payload `price: 100`, `discount: 99%`, `role: "admin"`, `isPro: true` dipercaya → **dilarang** mempercayai harga/diskon/langganan/role dari frontend; hitung ulang dari DB, verifikasi hak akses dari sesi server.
13. **Unverified webhooks:** POST palsu `status: "PAID"` → verifikasi **signature/secret header** resmi (Midtrans, Xendit, Stripe, Auth, dll) sebelum mengubah status.
14. **Public storage buckets:** S3/R2/Supabase Storage `public-read` membocorkan KTP/invoice/bukti transfer → bucket sensitif **private**, layani lewat **signed URL berbatas waktu** setelah cek kepemilikan.
15. **Leaked secrets & `.env`:** `.env` ter-commit, token di `console.log`, `500` membocorkan stack trace/SQL → `.env*` di `.gitignore`, bersihkan log produksi, error generik + correlation ID ke client.
16. **Open redirect & SSRF:** `?redirect=https://evil.com`, fetch URL/avatar menembus `169.254.169.254`/`localhost` → *allowlist* path relatif/domain resmi; blokir IP privat/loopback/link-local; validasi `https:` pada server-side fetch.
17. **Prompt injection & over-privileged AI:** input/dokumen eksternal membajak AI → pisahkan instruksi sistem vs data user, *least privilege* (tanpa SQL bebas/mutasi destruktif tanpa konfirmasi), sanitasi output AI sebelum eksekusi/render.
18. **Slopsquatting:** package fiktif halusinasi AI yang didaftarkan penyerang → sebelum `npm install`/`pip install` verifikasi nama, maintainer resmi, popularitas di registry atau via Context7/Fetch.
19. **Account deletion & data export:** daftar mudah tapi tak bisa hapus akun (langgar UU PDP, GDPR, syarat App Store/Play Store) → alur mandiri **ekspor data** dan **hapus akun permanen** di pengaturan (konfirmasi ulang aman).
