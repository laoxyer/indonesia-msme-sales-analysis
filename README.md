# Indonesia MSME Sales Analysis

Analisis kinerja penjualan UMKM di Indonesia untuk memahami sumber pendapatan, faktor yang memengaruhinya, dan peluang tindakan bisnis. Proyek ini menggunakan dataset pesanan selama 90 hari, dari 19 Juli hingga 16 Oktober 2026.

## Ringkasan

- 1.500 pesanan menghasilkan total pendapatan **IDR 605,25 juta**.
- **Home & Living** menyumbang 35,7% pendapatan.
- DKI Jakarta dan Jawa Barat menyumbang 53,9% pendapatan.
- 20% pesanan dengan nilai tertinggi menghasilkan 50,5% pendapatan.
- COD menyumbang 26,8% pendapatan.

Analisis mencakup tren harian dan mingguan, kategori produk, kanal penjualan, provinsi, metode pembayaran, nilai pesanan, rating pelanggan, serta uji statistik. Laporan dan rekomendasi lengkap tersedia di `msme_final_report.md` dan `msme_recommendations.md`.

## Isi proyek

- `indonesia_msme_sales_dataset.csv` - dataset sumber.
- `indonesia_msme_sales_enriched.csv` - dataset dengan kolom waktu dan kelompok nilai pesanan.
- `msme_sales_analysis_complete.ipynb` - notebook analisis lengkap.
- `msme_sales_analysis_brief.md` - tujuan, pertanyaan bisnis, metodologi, dan kriteria analisis.
- `msme_final_report.md` - temuan dan laporan akhir.
- `msme_recommendations.md` - rekomendasi beserta bukti dan KPI.
- `msme_deep_dive.md`, file CSV ringkasan, dan file PNG - analisis pendukung, hasil agregasi, serta visualisasi.

## Catatan dan batasan

Data mencakup 90 hari dan tidak cukup untuk menyimpulkan pola musiman atau tren tahunan. Data biaya, diskon, dan belanja iklan tidak tersedia sehingga analisis tidak menyimpulkan profitabilitas. Tidak tersedia ID pelanggan untuk analisis retensi. Pastikan asal-usul dataset—apakah data transaksi aktual atau data sampel/sintetis—sebelum menggunakan temuan untuk keputusan bisnis.
