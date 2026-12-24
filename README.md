# Analysis of Optimal Solutions to Transportation Problems in Broiler Chicken Meat Distribution at PT. Griya Mitra Poultry Using the NWC, VAM, and MODI Methods

Repositori dibuat untuk memenuhi tugas **Ujian Akhir Semester (UAS) Mata Kuliah Teknik Optimasi** — Program Studi Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya.

## Anggota Kelompok 5
| No | Nama | NIM |
|---|---|---|
| 1 | Alin Tifana Safitri | 23031554019 |
| 2 | Firly Farah Aulia | 23031554047 |
| 3 | Shazrin Fhariza Amerta | 23031554150 |
| 4 | Jesika Trisyanda | 23031554228 |

## Deskripsi Proyek
Proyek ini merupakan kajian (*mini journal review*) sekaligus implementasi komputasional terhadap permasalahan optimasi transportasi pada distribusi daging ayam broiler di **PT. Griya Mitra Poultry**. Permasalahan dimodelkan sebagai *balanced transportation problem* berukuran 4 × 4 (total pasokan dan permintaan sama-sama sebesar **7.800 ton/unit per periode**), yang mencakup 4 sumber pasokan (`Pembeli 1`, `Pembeli 2`, `Pembeli 3`, `Pembeli 4`) dan 4 wilayah tujuan (`Surabaya`, `Gresik`, `Sidoarjo`, dan `Jombang`).

Tujuan utama proyek ini adalah meminimalkan total biaya distribusi dengan membandingkan dan memverifikasi beberapa metode:
* **North West Corner (NWC):** Menentukan solusi awal berdasarkan urutan posisi sel dari kiri atas tanpa mempertimbangkan biaya.
* **Vogel's Approximation Method (VAM):** Menentukan solusi awal dengan mempertimbangkan selisih (penalti) dua biaya terkecil pada setiap baris dan kolom.
* **Modified Distribution Method (MODI):** Menguji optimalitas dari solusi awal yang dihasilkan oleh VAM.
* **Pemrograman Linear (Python `scipy.optimize.linprog`):** Memverifikasi kembali solusi optimal menggunakan komputasi Python dengan metode `highs`.

Hasil menunjukkan bahwa **VAM** menghasilkan biaya lebih rendah dibandingkan NWC (penghematan sebesar **6,12%**), dan uji **MODI** serta verifikasi Python maupun spreadsheet manual memastikan solusi tersebut sudah optimal.

## Deskripsi File
Berikut adalah daftar file yang terdapat di dalam repositori ini:
* **`UAS_TO_Kelompok_05.pdf`** — Laporan lengkap *Mini Journal Review* Teknik Optimasi yang berisi pendahuluan, formulasi model matematis, penjelasan metode (NWC, VAM, MODI), hasil dan pembahasan, evaluasi keterbatasan artikel, implementasi komputasional, serta kesimpulan.
* **`Kode_UAS_TO_Kelompok_05.ipynb`** — File notebook Python (Google Colab / Jupyter Notebook) yang berisi implementasi kode menggunakan library `NumPy`, `Pandas`, dan `SciPy` (`linprog`) untuk mencari total biaya minimum, menampilkan tabel alokasi distribusi optimal, dan memverifikasi hasilnya terhadap artikel.
* **`Perhitungan_Manual_NWC_VAM_UAS _TO_Kel_05.xlsx`** — File spreadsheet Excel yang berisi langkah-langkah perhitungan manual metode NWC, VAM, serta perbandingan total biaya distribusi sebagai pembanding hasil komputasi Python dan artikel.

## Ringkasan Hasil Optimasi
| Metode | Total Biaya Distribusi (Skala Tabel Artikel) |
|---|---|
| NWC | Rp3.105.000 |
| VAM | Rp2.915.000 |
| VAM + Uji MODI (Optimal) | Rp2.915.000 |
| Implementasi Python (`linprog` HiGHS) | Rp2.915.000 |
| Perhitungan Manual (Spreadsheet) | Rp2.915.000 |

> **Catatan:** VAM menghemat biaya sebesar **Rp190.000 (6,12%)** dibandingkan NWC pada skala angka tabel artikel (atau **Rp190.000.000** apabila satuan pasokan adalah ton dan biaya dalam Rp/kg, dengan biaya optimal menjadi **Rp2.915.000.000**).

## Jurnal Artikel yang Digunakan
* **Judul:** *Analysis of Optimal Solutions to Transportation Problems in Broiler Chicken Meat Distribution at PT. Griya Mitra Poultry Using the NWC, VAM, and MODI Methods*
* **Penulis:** Yulis Dwi Riyana, Alfina Nur Fazhira, Hesti Widyawati, Rakhmat Dermawan, Lisnani, dan Sumarni (2026)
* **Jurnal:** *Jurnal Edukasi dan Sains Matematika (JES-MAT)*, Vol. 12, No. 1, hlm. 29–38, September 2026
* **DOI:** `10.25134/jes-mat.v12i1.53`
* **Tautan Artikel:** [https://jesmat.uniku.ac.id/pub/en/article/view/53](https://jesmat.uniku.ac.id/pub/en/article/view/53)
