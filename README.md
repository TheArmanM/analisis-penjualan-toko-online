# Analisis Penjualan Toko Online — Desember 2026

Proyek portofolio data analyst oleh **Zakaria Dwi Arman Maulana**.

Analisis ini menjawab pertanyaan pemilik toko online: produk, kota, dan kategori apa yang paling menopang pendapatan, kapan pendapatan memuncak, dan keputusan stok apa yang sebaiknya diambil bulan berikutnya.

## Ringkasan temuan

- Data pesanan 1–12 Desember 2026 dibersihkan dari **52 baris menjadi 48 baris valid**.
- Total pendapatan **Rp20,1 juta** dari **156 unit** terjual.
- **Earbuds** adalah produk terbesar: **Rp8,75 juta**, sekitar **44%** dari total pendapatan.
- Kategori **Elektronik** menyumbang **Rp10,67 juta** atau sekitar **53%** pendapatan.
- **Jakarta** adalah kota terbesar dengan pendapatan **Rp5,38 juta**, diikuti Surabaya Rp5,14 juta, Bandung Rp4,83 juta, dan Medan Rp4,75 juta.
- Pendapatan harian tertinggi terjadi pada **7 Desember**, sekitar **Rp3,19 juta**. Dugaan penyebabnya adalah promosi atau cuci gudang pada tanggal tersebut; dugaan ini masih perlu dibuktikan dengan data promosi.

## Rekomendasi

Perkuat stok dan variasi produk elektronik, terutama Earbuds dan Charger, karena kategori ini menyumbang lebih dari separuh pendapatan. Pantau juga apakah puncak 7 Desember berulang saat ada promosi, supaya keputusan diskon berikutnya berdasarkan bukti, bukan dugaan.

## Metode

1. **Pembersihan data** — menyeragamkan penulisan nama, menghapus duplikat persis, dan mengeluarkan baris dengan jumlah kosong. Data asli tidak diubah; pembersihan dilakukan pada salinan kerja.
2. **Analisis spreadsheet** — PivotTable untuk pendapatan per produk, kota, kategori, dan tanggal, lalu grafik batang per produk dan grafik garis per tanggal dengan judul berupa kesimpulan.
3. **Verifikasi SQL** — pertanyaan yang sama dijalankan ulang sebagai query SQL (agregasi dengan `GROUP BY` dan `ORDER BY`) pada tabel pesanan bersih. Hasilnya konsisten dengan PivotTable: total Rp20,1 juta, 156 unit, Earbuds teratas, Jakarta kota terbesar, Elektronik kategori terbesar, dan 7 Desember tanggal tertinggi.

Memeriksa angka yang sama dengan dua alat yang berbeda adalah bagian penting proyek ini: temuan tidak diterima sebelum terbukti konsisten.

## Alat dan keterampilan

- Spreadsheet (Excel): pembersihan data, PivotTable, grafik, dashboard satu halaman
- SQL: `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `JOIN`, `ORDER BY`, agregasi pendapatan
- Python (pandas): filter, `groupby`, `merge`, pengurutan dan ringkasan data

## Isi repositori

- `laporan-analisis-penjualan.pdf` — laporan utama berisi angka kunci, grafik, temuan, rekomendasi, dan lampiran pembuktian SQL
- `data-proyek-portofolio.xlsx` — berkas kerja spreadsheet berisi data dan PivotTable

## Tentang penulis

Lulusan S1 Teknik Informatika Universitas Muhammadiyah Purwokerto (Februari 2026) dengan Sertifikat Kompetensi BNSP sebagai Database Administrator bidang Data Management System. Mencari kesempatan pertama sebagai data analyst di Jawa.

- LinkedIn: https://www.linkedin.com/in/zakaria-dwi-arman-maulana-5229a82ba/
- GitHub: https://github.com/TheArmanM


## Dashboard Power BI

Dashboard yang sama juga dibuat di Power BI dari data bersih 48 baris, dengan angka yang cocok dengan laporan: total pendapatan Rp20,1 juta, 156 unit, Earbuds teratas, puncak 7 Desember.

![Dashboard Power BI](dashboard-powerbi.png)
