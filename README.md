# 📊 Dashboard Analitik E-Commerce Olist (Power BI)

<p align="center">
  Data Warehouse & Business Intelligence Project — Universitas Padjadjaran · Teknik Informatika · 2025/2026
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="SQL Server"/>
  <img src="https://img.shields.io/badge/Status-Selesai-brightgreen?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Dataset-Olist%20Brazilian%20E--Commerce-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Lisensi-MIT-orange?style=for-the-badge"/>
</p>

<p align="center">
  <em>Laporan intelijen bisnis komprehensif berbasis dataset publik Olist yaitu platform e-commerce terkemuka di Brasil.</em>
</p>

## 👥 Tim Pengembang
| Nama | NIM | Peran |
|------|-----|-------|
| Siti Aisyah Nurdyanti | 140810230015 | BI & Data Engineer |
| Clarisya Adeline | 140810230017 | Data Modeler & ETL Developer |
| Nazwa Nashatasya | 140810230019 | Dashboard Designer |

---

## 📋 Daftar Isi

- [Tentang Proyek](#-tentang-proyek)
- [Arsitektur Data Warehouse & Proses ETL](#-arsitektur-data-warehouse--proses-etl)
- [Ringkasan Eksekutif](#-ringkasan-eksekutif)
- [Pratinjau Dashboard](#-pratinjau-dashboard)
- [Struktur Halaman](#-struktur-halaman)
- [Laboratorium Uji Coba OLAP (Halaman 6: OLAP Lab)](#-laboratorium-uji-coba-olap-halaman-6-olap-lab)
- [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
- [Cara Menggunakan](#-cara-menggunakan)
- [Sumber Data](#-sumber-data)
- [Temuan & Wawasan Utama](#-temuan--wawasan-utama)
- [Lisensi](#-lisensi)
- [Ucapan Terima Kasih](#-ucapan-terima-kasih)

---

## 🔍 Tentang Proyek

Proyek ini merupakan implementasi **Business Intelligence (BI)** menggunakan **Microsoft Power BI** terhadap dataset publik milik Olist — marketplace terkemuka di Brasil. Dashboard ini dirancang untuk memberikan pandangan menyeluruh kepada para pemangku kepentingan mengenai kinerja penjualan, perilaku pelanggan, efisiensi logistik, kepuasan pelanggan, serta analisis pembayaran secara multidimensional.

Dashboard ini terdiri atas **6 halaman analitik interaktif** yang saling terintegrasi, dilengkapi dengan slicer dinamis berbasis dimensi waktu dan geografi.

---

## 🏗️ Arsitektur Data Warehouse & Proses ETL

Sebelum divisualisasikan ke dalam Power BI Desktop, seluruh data mentah dari Olist E-Commerce melalui proses pengolahan data warehouse berskala enterprise secara lokal menggunakan **Microsoft SQL Server** dan **SQL Server Management Studio (SSMS)**. 

### Alur Kerja Rekayasa Data:
1. **Extract (Ekstraksi):** File CSV mentah diimpor ke dalam basis data penampung (*Staging Database*) di SQL Server.
2. **Transform (Transformasi):** Dilakukan proses *data cleansing*, penanganan nilai kosong (*null values*), pemformatan tipe data kronologis, penggabungan tabel, serta pembentukan skema terjemahan bahasa menggunakan kueri SQL tingkat lanjut (T-SQL).
3. **Load (Pemuatan):** Hasil data yang telah bersih ditata ulang menggunakan kueri penayangan untuk membentuk struktur **Star Schema** yang dioptimalkan untuk kebutuhan OLAP Cube, yang kemudian dimuat secara efisien ke dalam tabel fakta pusat (`Fact_Sales`) dan tabel-tabel dimensi pendukung.

```text
┌──────────────┐      ┌──────────────┐      ┌────────────────────────┐      ┌──────────────┐
│ Raw CSV Data ├─────►│  SQL Server  ├─────►│   T-SQL ETL Scripts    ├─────►│   Power BI   │
│ (Olist Repo) │      │ (Staging DB) │      │ (Cleansing & Modeling) │      │ (OLAP & Vis) │
└──────────────┘      └──────────────┘      └────────────────────────┘      └──────────────┘
```

---

## 📈 Ringkasan Eksekutif

| Metrik Utama | Nilai |
|---|---|
| 💰 **Total Pendapatan** | Rp 15,42 Juta |
| 📦 **Total Pesanan** | 96.000 |
| 👥 **Total Pelanggan** | 96.000 |
| 🏪 **Total Penjual** | 3.000 |
| 🎯 **Revenue vs Target (%)** | 1.541,9% |
| ⭐ **Rata-rata Skor Ulasan** | 4,16 / 5 |
| ✅ **Persentase Ulasan Positif** | 78,94% |
| 🚚 **Total Biaya Pengiriman** | Rp 2,20 Juta |
| 💳 **Persentase Pembayaran Kartu Kredit** | 75,48% |

---

## 🖼️ Pratinjau Dashboard

*Seluruh gambar tangkapan layar di bawah ini disimpan secara terstruktur dan dapat diakses secara lokal dalam direktori proyek komputer Anda pada folder:* `screenshots/`

### Arsitektur Hubungan Model Data (Star Schema)
> Struktur relasi data logis yang mendasari kubus data analitik laporan ini.
![Model View](screenshots/model_view.png)

### 1. Analisis Penjualan Eksekutif
> Halaman utama yang menyajikan tren pendapatan bulanan dan distribusi metode pembayaran.
![Sales Dashboard](screenshots/page1_sales.png)

### 2. Analisis Produk & Kategori
> Performa kategori produk berdasarkan total penjualan dan korelasi dengan skor ulasan pelanggan.
![Products Dashboard](screenshots/page2_products.png)

### 3. Analisis Logistik & Geografi
> Peta geospasial distribusi pesanan, volume pengiriman, dan biaya logistik per negara bagian.
![Logistics Dashboard](screenshots/page3_logistics.png)

### 4. Analisis Kepuasan & Ulasan Pelanggan
> Distribusi skor ulasan, persentase ulasan positif, dan performa per penjual.
![Reviews Dashboard](screenshots/page4_reviews.png)

### 5. Analisis Pembayaran & Time Intelligence
> Perbandingan Revenue YTD vs. Tahun Sebelumnya serta rata-rata cicilan per metode pembayaran.
![Payments Dashboard](screenshots/page5_payments.png)

### 6. OLAP Cube — Analisis Multidimensional
> Tabel pivot interaktif dengan hierarki waktu, kategori produk, metode pembayaran, dan skor ulasan.
![OLAP Cube Dashboard](screenshots/page6_olap.png)

---

## 📂 Struktur Halaman

```
📁 Dashboard Power BI — Olist
│
├── 📄 Halaman 1 — Executive Sales Analysis
│   ├── KPI Cards  : Total Revenue, Total Orders, Total Sellers, Total Customers, Revenue vs Goal %
│   ├── Bar Chart  : Revenue Trend Analysis & Fluctuation Across Time Hierarchy (2016–2018)
│   └── Donut Chart: Total Payment Value by Payment Type
│
├── 📄 Halaman 2 — Products & Category Analysis
│   ├── KPI Cards    : Total Items, Total Product Sales, Product Rank by Revenue
│   ├── Scatter Plot : Product Category Performance Analysis (Sales vs Avg Review Score)
│   ├── Bar Chart    : Top 10 Kategori Produk by Total Sales
│   └── Tabel Detail : Revenue, Total Items & Rank per Kategori
│
├── 📄 Halaman 3 — Logistics & Geography Analysis
│   ├── KPI Cards  : Total Freight, Avg Freight per Order, Freight Ratio %
│   ├── Map Visual : Geospatial Analysis of Revenue, Order Volume, and Logistics Costs
│   └── Bar Chart  : Total Freight per Customer State (Top 11 Negara Bagian)
│
├── 📄 Halaman 4 — Customer Satisfaction & Reviews Analysis
│   ├── KPI Cards  : Total Reviews, Positive Review %
│   ├── Bar Chart  : Distribusi Total Reviews by Review Score (1–5)
│   ├── Gauge      : Customer Review Score (Avg 4,16)
│   └── Tabel      : Revenue, Avg Review Score & Positive Review % per Seller ID
│
├── 📄 Halaman 5 — Payments & Time Intelligence Analysis
│   ├── KPI Cards    : Total Payment Value, Credit Card %, Avg Payment Installments
│   ├── Area Chart   : Revenue YTD vs. Revenue Previous Year (2016–2018)
│   └── Bar Chart    : Average Payment Installments by Transaction Method
│
└── 📄 Halaman 6 — OLAP Cube
    ├── Tabel Pivot  : Multi-dimensional table (Year → Quarter → Month)
    ├── Bar Chart    : Multi-Dimensional Performance Trends Across Time Hierarchy
    └── Slicer       : Year/Quarter/Month, State/City, Kategori Produk, Payment Type, Review Score
```

---

## 🔬 Laboratorium Uji Coba OLAP (Halaman 6: OLAP Lab)

Halaman 6 dikonfigurasi sebagai **Cockpit Pengujian Operasi Multidimensi**. Halaman ini memuat **11 Slicers Kontrol** serta satu visual utama: *`Multi-Dimensional Performance Trends Across Time Hierarchy`* (Bar Chart berhierarki waktu).

Berikut adalah panduan simulasi operasional pengujian fitur OLAP (*Online Analytical Processing*) untuk ditunjukkan langsung saat sesi demo laporan di hadapan dosen penguji:

### 🟩 1. Skenario SLICE (Memotong Satu Dimensi)
* **Tujuan:** Memperlihatkan kemampuan memotong kubus data berdasarkan satu nilai spesifik dari dimensi tunggal.
* **Langkah Kerja:**
  1. Pastikan semua *slicer* berada pada kondisi bersih (*unfiltered*).
  2. Pada panel Slicer Waktu (`Year`), klik atau pilih Tahun = **2017**.
  3. Amati bahwa seluruh komponen grafik langsung menghitung ulang data secara instan hanya untuk memproses transaksi tahun 2017.
* **Dialog Narasi Sidang:** *"Ini adalah demonstrasi operasi **SLICE**. Saya memotong data Cube berdasarkan satu dimensi tunggal, yaitu Dimensi Waktu pada koordinat tahun 2017. Seluruh visual saat ini otomatis menyempit membatasi data hanya untuk transaksi tahun 2017."*

### 🟨 2. Skenario DICE (Mengiris Banyak Dimensi)
* **Tujuan:** Menampilkan sub-cube data yang lebih spesifik dengan mengombinasikan irisan dari dua atau lebih dimensi secara bersamaan.
* **Langkah Kerja:**
  1. Lanjutkan dari kondisi Skenario 1 (Tahun = 2017 tetap aktif).
  2. Navigasi ke Slicer Geografi (`customer_state`), pilih **SP** (São Paulo).
  3. Navigasi ke Slicer Metode Pembayaran (`payment_type`), pilih **credit_card**.
  4. Amati perubahan letak data dan fluktuasi grafik yang bergeser drastis merespons irisan tiga dimensi tersebut.
* **Dialog Narasi Sidang:** *"Selanjutnya adalah operasi **DICE**. Saya mengiris data Cube dari kombinasi tiga dimensi sekaligus: Waktu (2017), Geografi Lokasi (SP), dan Mekanisme Pembayaran (Credit Card). Grafik langsung menyesuaikan secara dinamis memperlihatkan perilaku belanja spesifik sub-cube tersebut."*

### 🟦 3. Skenario DRILL-DOWN & ROLL-UP (Mengubah Tingkat Granularitas)
* **Tujuan:** Menjelajah tingkat kerincian data dari ringkasan tingkat makro (agregasi tinggi) ke detail tingkat mikro (granularitas rendah) atau sebaliknya langsung pada satu visual chart.
* **Langkah Kerja:**
  1. Reset seluruh *slicer* ke kondisi semula (gunakan tombol penghapus filter di atas slicer).
  2. Fokus pada chart utama `Multi-Dimensional Performance Trends Across Time Hierarchy`. Kondisi awal grafik menampilkan 3 batang horizontal tingkat tinggi, yaitu tahun **2016, 2017, dan 2018**.
  3. **Operasi Drill-Down:** Klik aktifkan tombol ikon cabang/garpu (**`⑂`** - *Drill Mode ON*) di pojok kanan atas grafik, lalu **klik** pada batang tahun **2017**. Grafik otomatis membelah memunculkan detail kuartal (**Q1 - Q4 2017**). Klik salah satu kuartal untuk turun lebih dalam ke tingkat **Month** (Nama Bulan).
  4. **Operasi Roll-Up:** Klik ikon anak panah ke atas (**`↑`** - *Go up one level*) untuk meringkas kembali data dari level bulanan naik ke level kuartal, hingga kembali ke tingkat tahunan semula.
* **Dialog Narasi Sidang:** *"Grafik ini mendukung navigasi temporal yang fleksibel. Ketika saya mengaktifkan Drill Mode dan mengklik tahun 2017, sistem melakukan operasi **Drill-Down** untuk memperbesar granularitas data dari tingkat tahunan ke kuartal dan bulanan secara mikro. Dan sebaliknya, ketika saya menekan ikon panah atas, sistem melakukan operasi **Roll-Up** untuk merangkum kembali detail mikro menjadi laporan makro historis."*

---

## 🛠️ Teknologi yang Digunakan

| Komponen | Keterangan |
|---|---|
| **Microsoft SQL Server** | Mesin basis data utama penyimpan data mentah dan staging area |
| **SQL Server Management Studio (SSMS)** | Lingkungan penulisan skrip T-SQL, ETL, dan pengolahan data warehouse |
| **Microsoft Power BI Desktop** | Platform utama pembuatan laporan, pemodelan star schema, dan visualisasi |
| **DAX (Data Analysis Expressions)** | Kalkulasi metrik kustom (YTD, MoM, Freight Ratio, dll.) |
| **Power Query (M Language)** | Sinkronisasi akhir transformasi dan pembersihan data laporan |
| **OLAP Cube / Matrix Visual** | Analisis multidimensional hierarkis dinamis |
| **Bing Maps / TomTom** | Visualisasi geospasial logistik spasial |
| **Dataset: Olist Brazilian E-Commerce** | Sumber data publik via Kaggle |

---

## 🚀 Cara Menggunakan

### Prasyarat

- Microsoft Power BI Desktop (versi terbaru direkomendasikan)
- Sistem operasi Windows 10/11

### Langkah Instalasi

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/username/olist-powerbi-dashboard.git
   cd olist-powerbi-dashboard
   ```

2. **Buka file Power BI:**
   ```
   Klik dua kali pada file: DashboardOlist.pbix
   ```

3. **Perbarui sumber data & Import Tema (opsional):**
   - Navigasi ke `Home → Transform Data → Data Source Settings`
   - Sesuaikan jalur direktori dataset Olist jika diperlukan
   - Jika skema warna tidak termuat otomatis, pergi ke tab menu View -> Klik galeri Themes -> Pilih Browse for themes -> Impor file OlistLightTheme.json yang ada di repositori ini

4. **Eksplorasi Dashboard:**
   - Gunakan **slicer tanggal** di bagian atas setiap halaman untuk memfilter berdasarkan periode waktu
   - Gunakan **slicer lokasi** untuk memfilter berdasarkan negara bagian dan kota pelanggan
   - Klik elemen visualisasi untuk melakukan **cross-filtering** antar-visual

---

## 📊 Sumber Data

Dataset yang digunakan merupakan dataset publik **Brazilian E-Commerce Public Dataset by Olist** yang tersedia di platform Kaggle.

| File Dataset | Keterangan |
|---|---|
| `olist_orders_dataset.csv` | Data pesanan utama |
| `olist_order_items_dataset.csv` | Detail item per pesanan |
| `olist_products_dataset.csv` | Informasi produk |
| `olist_sellers_dataset.csv` | Data penjual |
| `olist_customers_dataset.csv` | Data pelanggan |
| `olist_order_payments_dataset.csv` | Detail transaksi pembayaran |
| `olist_order_reviews_dataset.csv` | Ulasan dan penilaian pelanggan |
| `olist_geolocation_dataset.csv` | Data geolokasi (CEP Brasil) |
| `product_category_name_translation.csv` | Terjemahan kategori produk (PT → EN) |

> 🔗 Sumber: [Kaggle — Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

---

## 💡 Temuan & Wawasan Utama

**Penjualan & Pertumbuhan**
- Pendapatan tumbuh signifikan dari hampir nol pada 2016 menjadi Rp 6,92 Juta pada 2017 dan Rp 8,50 Juta (YTD) pada 2018, mencerminkan pertumbuhan bisnis yang eksponensial.
- Puncak pendapatan bulanan terjadi pada November 2017 sebesar Rp 1,15 Juta, kemungkinan besar dipicu oleh momen promosi akhir tahun.

**Produk**
- Kategori *health_beauty* mendominasi penjualan dengan total Rp 1,23 Juta, diikuti oleh *watches_gifts* (Rp 1,17 Juta) dan *bed_bath_table* (Rp 1,02 Juta).
- Sebagian besar kategori produk memperoleh skor ulasan rata-rata di atas 4 dari 5.

**Logistik**
- Negara bagian São Paulo (SP) mendominasi biaya pengiriman dengan total Rp 0,70 Juta, jauh melampaui Rio de Janeiro (RJ) di posisi kedua dengan Rp 0,30 Juta.
- Rasio biaya pengiriman terhadap pendapatan sebesar 14,26% menunjukkan ruang optimasi logistik yang signifikan.

**Pelanggan & Ulasan**
- Mayoritas pelanggan memberikan ulasan bintang 5 (57.000 ulasan), dengan skor rata-rata 4,16 yang menunjukkan tingkat kepuasan pelanggan yang tinggi.

**Pembayaran**
- Kartu kredit mendominasi sebagai metode pembayaran (75,48%) dengan rata-rata 3,5 kali cicilan per transaksi — jauh lebih tinggi dibandingkan metode lainnya yang rata-rata hanya 1 kali.

---

## 📄 Lisensi

**Proyek Kode & Dashboard:** Berkas repositori ini dilisensikan di bawah aturan **MIT License**. Silakan merujuk pada berkas [`LICENSE`](./LICENSE) untuk keterangan lebih lanjut.

**Microsoft SQL Server & SSMS:** Mengikuti ketentuan lisensi komersial/pengembang resmi dari **Microsoft Software License Terms**.

**Dataset Olist:** Hak cipta sepenuhnya milik © Olist dan didistribusikan di bawah ketentuan lisensi internasional resmi [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

---

## 🙏 Ucapan Terima Kasih

- [Olist](https://olist.com/) — atas ketersediaan dataset publik yang kaya dan terstruktur dengan baik.
- [Kaggle](https://www.kaggle.com/) — atas platform berbagi data komunitas.
- [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/) & [Power BI Teams](https://powerbi.microsoft.com/) — atas penyediaan ekosistem arsitektur pengolahan dan visualisasi data warehouse yang andal.

---

<p align="center">
  Dibuat menggunakan <strong>Microsoft Power BI</strong> &amp; dataset publik <strong>Olist</strong>
</p>