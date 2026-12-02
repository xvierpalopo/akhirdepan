# Copywriting, Human Voice & Whitespace (v2.2)

Baca di **Tahap 2**, sebelum menulis copy atau menyusun layout. Angka di bawah adalah batas keras, bukan saran.

---

## 1. Hard Copy Budget (jangan dilampaui)

| Elemen | Batas |
| :-- | :-- |
| Eyebrow / kicker | 2–4 kata |
| Hero headline | 5–9 kata, maksimal 2–3 baris |
| Hero subcopy | 1–2 kalimat pendek, maksimal 18–24 kata |
| Section heading | 3–6 kata |
| Subheading section | Opsional, 1 kalimat, 12–16 kata |
| Deskripsi layanan / fitur / kartu | 1 kalimat (10–16 kata) **atau** maksimal 3 poin, masing-masing ≤ 8 kata |
| Tombol CTA | 2–3 kata, diawali kata kerja konkret |
| Helper text form | 1 baris singkat, hanya bila benar-benar membantu |

- Lebih dari batas? Potong, jangan perkecil font. Detail tambahan pindah ke elemen sekunder (akordeon, baris kecil, halaman lain).
- Jangan menjelaskan hal yang sudah jelas dari label atau placeholder.

## 2. Human-First Language

- Tulis dengan bahasa sehari-hari yang hangat dan langsung. Fokus pada **hasil nyata bagi pengguna**, bukan cara kerja alat.
- Headline dan deskripsi utama tidak boleh memamerkan jargon alat/proses yang tidak dibutuhkan orang awam (nama alat ukur, parameter, istilah internal developer atau industri).
- Detail teknis yang memang menambah kredibilitas boleh tampil, tapi sebagai **detail sekunder** yang ringkas, bukan dinding teks.
- Hindari kata kosong ("mudah", "cepat", "terbaik", "revolusioner", "terpercaya") tanpa bukti. Ganti dengan fakta pendek yang spesifik dan benar.

| Hindari | Pilih |
| :-- | :-- |
| "Kalibrasi kolimator optik dengan dial gauge" | "Fokus kamera Anda kembali tajam." |
| "Solusi cepat dan terbaik" | "Selesai dalam 1 hari kerja." |

## 3. Whitespace & Breathing Room

- Sisakan **35–45% ruang kosong** di setiap layar. Ruang kosong adalah bagian aktif desain, bukan celah untuk ditambal teks atau badge.
- Panjang baris (*measure*) dikunci di `45ch–60ch`.
- **Proximity:** jarak antar-section `clamp(72px, 10vw, 128px)`; jarak antar-grup harus jelas lebih besar daripada jarak elemen di dalam satu grup.
- **Satu fokus utama per layar.** Jangan menjejalkan banyak blok informasi dalam satu viewport.

## 4. Tipografi Halus & Format

- Tanda kutip dan apostrof tipografis (“ ” ‘ ’), elipsis `…` (bukan `...`), spasi tak-pecah (`&nbsp;`) antara angka dan satuannya.
- Angka, mata uang, dan tanggal diformat dengan `Intl.NumberFormat` / `Intl.DateTimeFormat` memakai locale yang sesuai, tidak disusun manual.
  ```ts
  new Intl.NumberFormat("id-ID", { style: "currency", currency: "IDR", maximumFractionDigits: 0 }).format(250000);
  ```

## 5. Checklist Cepat

- [ ] Setiap elemen teks berada di dalam budget di atas.
- [ ] Headline dimengerti orang awam tanpa istilah teknis.
- [ ] Tidak ada klaim kosong tanpa fakta.
- [ ] 35–45% ruang kosong, satu fokus per layar, measure 45–60ch.
- [ ] Kutip/elipsis tipografis, angka dan tanggal lewat `Intl`.
