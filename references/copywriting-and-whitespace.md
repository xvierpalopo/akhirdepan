# Copywriting, Human Voice & Whitespace

Baca di **Tahap 2** sebelum menulis copy/menyusun layout. Angka = batas keras.

## 1. Hard Copy Budget

| Elemen | Batas |
| :-- | :-- |
| Eyebrow / kicker | 2–4 kata |
| Hero headline | 5–9 kata, maks 2–3 baris |
| Hero subcopy | 1–2 kalimat pendek, 18–24 kata |
| Section heading | 3–6 kata |
| Subheading section | Opsional, 1 kalimat, 12–16 kata |
| Deskripsi layanan/fitur/kartu | 1 kalimat (10–16 kata) **atau** maks 3 poin ≤ 8 kata |
| Tombol CTA | 2–3 kata, diawali kata kerja konkret |
| Helper text form | 1 baris, hanya bila membantu |

Lebih dari batas → potong (bukan perkecil font); detail pindah ke akordeon/baris kecil/halaman lain. Jangan menjelaskan yang sudah jelas dari label.

## 2. Human-First Language

- Bahasa sehari-hari hangat dan langsung; fokus **hasil bagi pengguna**, bukan cara kerja alat; jargon alat/proses hanya sebagai detail sekunder ringkas.
- Kata kosong/klise AI ("mudah", "cepat", "terbaik", "revolusioner", "terpercaya") ditangani skill **`manusiakan`** bila aktif; bila tidak, ganti dengan fakta pendek spesifik dan benar.
- ❌ "Kalibrasi kolimator optik dengan dial gauge" → ✅ "Fokus kamera Anda kembali tajam."

## 3. Whitespace

- **35–45% ruang kosong** per layar (bagian aktif desain, bukan celah untuk ditambal).
- *Measure* `45ch–60ch`.
- Jarak antar-section `clamp(72px, 10vw, 128px)`; antar-grup jelas > dalam grup (Proximity).
- **Satu fokus utama per layar.**

## 4. Tipografi Halus & Format

- Kutip/apostrof tipografis (“ ” ‘ ’), elipsis `…`, `&nbsp;` antara angka dan satuan. Ini disengaja: `manusiakan` **tidak boleh** menormalkannya ke ASCII pada teks UI.
- Angka, mata uang, tanggal via `Intl.NumberFormat` / `Intl.DateTimeFormat` + locale yang sesuai:
  ```ts
  new Intl.NumberFormat("id-ID", { style: "currency", currency: "IDR", maximumFractionDigits: 0 }).format(250000);
  ```

## 5. Checklist

- [ ] Semua teks dalam budget; headline dimengerti orang awam.
- [ ] Tanpa klaim kosong.
- [ ] 35–45% ruang kosong, satu fokus per layar, measure 45–60ch.
- [ ] Kutip/elipsis tipografis; angka & tanggal via `Intl`.
- [ ] Teks UI sudah lewat `manusiakan` (bila aktif) tanpa merusak budget dan tipografi.
