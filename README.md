# data-analysis
# 🛒 Retail Store Sales Analysis

> **Proyek Analisis Data End-to-End** | Junior Data Analyst Portfolio Project

[![Dataset](https://img.shields.io/badge/Dataset-Retail%20Store%20Sales-gold)](./data/)
[![Tool](https://img.shields.io/badge/Tool-Excel%20%7C%20Python-blue)](./notebooks/)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)]()

---

## 📌 Project Overview

Proyek ini merupakan analisis bisnis berbasis data transaksi penjualan retail dengan tujuan memahami performa penjualan dan profitabilitas di 4 wilayah operasional. Hasil analisis digunakan sebagai dasar pengambilan keputusan strategis manajemen.

**Pertanyaan bisnis yang dijawab:**
- Wilayah mana yang memberikan kontribusi sales & profit terbesar?
- Kategori produk apa yang paling menguntungkan?
- Apakah kebijakan diskon berdampak negatif terhadap profit?
- Sub-kategori mana yang paling laris dan potensial dikembangkan?

---

## 📂 Repository Structure

```
retail-store-analysis/
│
├── data/
│   └── retail_store_sales.xlsx        # Dataset utama
│
├── notebooks/
│   └── retail_analysis.xlsx           # File analisis & dashboard Excel
│
├── dashboard/
│   └── dashboard_preview.png          # Screenshot dashboard
│
├── images/
│   ├── sales_by_region.png
│   ├── profit_by_category.png
│   ├── discount_vs_profit.png
│   └── top_subcategory.png
│
├── presentation/
│   └── Retail_Sales_Analysis.pptx     # Slide presentasi
│
└── README.md
```

---

## 📊 Dataset Description

| Attribute         | Detail                                      |
|-------------------|---------------------------------------------|
| **Sumber**        | Retail Store Sales (Internal Dataset)       |
| **Jumlah Baris**  | 12.575 transaksi                            |
| **Jumlah Kolom**  | 14 variabel                                 |
| **Period**        | Data historis penjualan retail              |
| **Missing Value** | 0 (tidak ada)                               |
| **Duplicates**    | 0 (tidak ada)                               |

### Variabel Utama

| Kolom               | Tipe    | Deskripsi                              |
|---------------------|---------|----------------------------------------|
| `Transaction ID`    | String  | ID unik tiap transaksi                 |
| `Customer ID`       | String  | ID pelanggan                           |
| `Category`          | String  | Kategori produk (8 kategori)           |
| `Sub Category`      | String  | Sub-kategori produk                    |
| `Item`              | String  | Nama produk                            |
| `Price Per Unit`    | Float   | Harga satuan produk                    |
| `Quantity`          | Integer | Jumlah unit yang dibeli                |
| `Total Spent`       | Float   | Total nilai transaksi (Sales)          |
| `Profit`            | Float   | Keuntungan per transaksi               |
| `Discount Applied`  | Boolean | Apakah transaksi menggunakan diskon    |
| `Region`            | String  | Wilayah penjualan (North/South/East/West) |
| `Payment Method`    | String  | Metode pembayaran                      |
| `Location`          | String  | Lokasi toko                            |
| `Transaction Date`  | String  | Tanggal transaksi                      |

---

## 🔧 Tools Used

| Tool              | Kegunaan                            |
|-------------------|-------------------------------------|
| **Python (pandas)** | Data loading & cleaning           |
| **Microsoft Excel** | Dashboard & visualisasi           |
| **PptxGenJS**     | Pembuatan presentasi otomatis       |
| **openpyxl**      | Excel styling & charting            |

---

## 🔍 Data Cleaning Summary

| Langkah               | Hasil                                 |
|-----------------------|---------------------------------------|
| Cek missing values    | ✅ 0 missing values ditemukan         |
| Cek duplikasi         | ✅ 0 duplikat ditemukan               |
| Validasi tipe data    | ✅ Semua kolom bertipe data sesuai    |
| Validasi nilai numerik| ✅ Tidak ada nilai negatif pada Sales |
| Cek konsistensi Region| ✅ 4 region konsisten (N/S/E/W)       |

Data dalam kondisi **bersih dan siap dianalisis** tanpa perlu transformasi besar.

---

## 📈 Key Insights

### 1. 🌍 Sales by Region
| Region | Total Sales   | Total Profit | Profit Margin |
|--------|--------------|--------------|---------------|
| East   | Rp 412.716   | Rp 72.354    | 17.53%        |
| South  | Rp 409.227   | Rp 71.338    | 17.43%        |
| North  | Rp 409.072   | Rp 70.779    | 17.30%        |
| West   | Rp 405.182   | Rp 70.780    | 17.47%        |

> **Insight:** Region East memimpin sales, namun selisih antar region < 2%. Bisnis sangat stabil secara geografis.

---

### 2. 💰 Profit by Category
| Category                        | Total Profit | Margin  |
|---------------------------------|-------------|---------|
| Electric Household Essentials   | Rp 37.894   | 17.76%  |
| Butchers                        | Rp 37.241   | 17.13%  |
| Food                            | Rp 36.890   | 17.94%  |
| Computers And Electric Acc.     | Rp 35.614   | 17.60%  |
| Beverages                       | Rp 35.314   | 17.09%  |
| Furniture                       | Rp 35.171   | 17.13%  |
| Patisserie                      | Rp 34.195   | 17.58%  |
| Milk Products                   | Rp 32.932   | 17.25%  |

> **Insight:** Electric Household Essentials adalah kategori paling profitable. Semua kategori memiliki margin ~17% yang sangat konsisten.

---

### 3. 🏷️ Discount vs Profit
| Kondisi        | Jumlah Transaksi | Avg Profit |
|----------------|-----------------|------------|
| Tanpa Diskon   | 4.157 (33.1%)   | Rp 23.00   |
| Dengan Diskon  | 8.418 (66.9%)   | Rp 22.53   |

> **Insight:** Diskon menurunkan avg profit sebesar Rp 0.47 (~2%). Dengan volume 8.418 transaksi berdiskon, dampak kumulatifnya signifikan.

---

### 4. 🏆 Top Sub-Category by Sales
| Sub Category | Total Sales    | Share  |
|-------------|---------------|--------|
| General     | Rp 1.288.344  | 78.7%  |
| Office      | Rp 103.472    | 6.3%   |
| Home        | Rp 101.852    | 6.2%   |
| Snack       | Rp 74.475     | 4.6%   |
| Beverage    | Rp 68.053     | 4.2%   |

> **Insight:** Sub-kategori General mendominasi hampir 79% total sales. Office & Home memiliki potensi pengembangan yang signifikan.

---

## ✅ Business Recommendation

1. **Evaluasi Kebijakan Diskon** — Tetapkan minimum profit floor per transaksi. Batasi penggunaan diskon agar tidak menggerus margin secara kumulatif.

2. **Prioritaskan Electric HH & Butchers** — Dua kategori dengan profit tertinggi ini layak mendapat alokasi stok dan promosi lebih besar.

3. **Ekspansi Merata di Semua Region** — Karena performa seluruh region hampir seimbang (selisih <2%), strategi ekspansi bisa dijalankan serentak di semua wilayah.

4. **Kembangkan Sub-Kategori Office & Home** — Keduanya memiliki volume penjualan yang stabil dan potensial menjadi growth driver berikutnya setelah General.

---

## 📊 Dashboard Preview

> *Lihat file `notebooks/retail_analysis.xlsx` untuk dashboard interaktif lengkap dengan 4 visualisasi dan storytelling.*

---

## 👤 Author

**Junior Data Analyst**  
📧 [your-email@email.com]  
🔗 [LinkedIn Profile]  
📁 [Portfolio Link]

---

*Project ini dibuat sebagai bagian dari portfolio Data Analyst. Dataset bersifat internal/simulasi untuk keperluan pembelajaran.*
