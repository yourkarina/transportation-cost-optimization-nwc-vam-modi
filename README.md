# UAS-TEKNIK-OPTIMASI-KEL-05
UAS Teknik Optimasi Kelompok 5 - Optimasi Distribusi Daging Ayam Broiler PT. Griya Mitra Poultry
# Analysis of Optimal Solutions to Transportation Problems in Broiler Chicken Meat Distribution at PT. Griya Mitra Poultry Using the NWC, VAM, and MODI Methods

Repositori ini berisi dokumentasi, laporan mini journal review, perhitungan manual, dan implementasi komputasional menggunakan Python untuk **Ujian Akhir Semester (UAS) Mata Kuliah Teknik Optimasi**.

## Anggota Kelompok 5
**Program Studi Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya**

| No | Nama | NIM |
|---|---|---|
| 1 | Alin Tifana Safitri | 23031554019 |
| 2 | Firly Farah Aulia | 23031554047 |
| 3 | Shazrin Fhariza Amerta | 23031554150 |
| 4 | Jesika Trisyanda | 23031554228 |

## Deskripsi Permasalahan
Permasalahan yang dikaji adalah optimasi distribusi daging ayam broiler di **PT. Griya Mitra Poultry** dari **4 sumber pasokan** (`Buyer 1`–`Buyer 4`) menuju **4 wilayah tujuan** (`Surabaya`, `Gresik`, `Sidoarjo`, dan `Jombang`) dengan total pasokan dan permintaan seimbang (*balanced transportation problem*) sebesar **7.800 unit/ton per periode**.

Penelitian ini mengkaji dan membandingkan metode:
* **North West Corner (NWC)** – Solusi awal berdasarkan posisi sel.
* **Vogel's Approximation Method (VAM)** – Solusi awal berbasis penalti biaya.
* **Modified Distribution Method (MODI)** – Uji optimalitas solusi.
* **Linear Programming (`scipy.optimize.linprog`)** – Verifikasi komputasional dengan Python.

## Isi Repositori
* `UAS_TO_Kelompok_05.pdf` — Laporan lengkap *Mini Journal Review* Teknik Optimasi.
* `*.ipynb` — Notebook Python (Google Colab/Jupyter) berisi implementasi model transportasi menggunakan NumPy, Pandas, dan SciPy.
* `Perhitungan_Manual_NWC_VAM_UAS _TO_Kel_05.xlsx` — Spreadsheet perhitungan manual metode NWC, VAM, dan perbandingan hasil.

## Ringkasan Hasil Optimasi

### Perbandingan Total Biaya Distribusi
| Metode | Total Biaya Distribusi (Skala Tabel Artikel) |
|---|---|
| NWC | Rp3.105.000 |
| VAM | Rp2.915.000 |
| VAM + Uji MODI (Optimal) | Rp2.915.000 |
| Implementasi Python (`linprog` HiGHS) | Rp2.915.000 |
| Perhitungan Manual (Spreadsheet) | Rp2.915.000 |

> **Catatan Penghematan:** VAM menghasilkan biaya distribusi **Rp190.000 lebih rendah (hemat 6,12%)** dibandingkan NWC. *(Apabila satuan pasokan adalah ton dan biaya dalam Rp/kg, maka total biaya optimal setelah konversi adalah **Rp2.915.000.000** berbanding **Rp3.105.000.000** untuk NWC).*

### Rute Distribusi Optimal
| Sumber | Tujuan | Alokasi (Ton/Unit) | Biaya per kg | Total Biaya (Setelah Konversi) |
|---|---|---|---|---|
| Pembeli 1 | Sidoarjo | 800 | Rp300 | Rp240.000.000 |
| Pembeli 2 | Surabaya | 2.000 | Rp350 | Rp700.000.000 |
| Pembeli 3 | Surabaya | 500 | Rp600 | Rp300.000.000 |
| Pembeli 3 | Gresik | 1.500 | Rp350 | Rp525.000.000 |
| Pembeli 3 | Sidoarjo | 1.000 | Rp450 | Rp450.000.000 |
| Pembeli 3 | Jombang | 1.000 | Rp400 | Rp400.000.000 |
| Pembeli 4 | Jombang | 1.000 | Rp300 | Rp300.000.000 |
| **Total** | | **7.800** | | **Rp2.915.000.000** |

## Cara Menjalankan Kode Python
1. Buka file notebook `.ipynb` menggunakan **Google Colab** atau **Jupyter Notebook**.
2. Pastikan library berikut sudah terinstal (di Google Colab biasanya sudah tersedia otomatis):
   ```bash
   pip install numpy pandas scipy
