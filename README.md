# 📦 E-Commerce Logistics SLA Data Warehouse & OLAP Analytics

## Nama Kelompok (Kelompok 12)
1. **Guntoro Satriaji** (24031554103)
2. **Faiz Azmin Ahmad** (24031554175)
3. **Hopipah Indah Parawansa** (24031554067)

---

## Latar Belakang

Membahas ekosistem e-commerce, efisiensi rantai pasok yang diukur melalui kepatuhan Service Level Agreement (SLA), baik dari proses pengemasan penjual maupun waktu pengiriman kurir, sangat menentukan kepuasan pelanggan. Keterlambatan pengiriman menjadi isu krusial yang mendesak untuk segera diatasi karena berdampak langsung pada keluhan konsumen, reputasi platform, hingga potensi penalti. 

Sangat mendesak bagi pihak manajemen untuk memiliki visibilitas data terpusat guna melacak akar masalah (root cause) dari bottleneck tersebut secara presisi; apakah pelanggaran SLA murni diakibatkan oleh penjual yang lambat memproses pesanan, atau disebabkan oleh faktor eksternal kurir di lapangan (seperti cuaca buruk atau kendala transit).

Melalui proyek ini, data transaksi operasional *e-commerce* akan diolah menggunakan alur *Extract, Transform, Load* (ETL), dengan mengintegrasikan data dinamis dari API Kalender Nasional untuk mengakomodasi aturan bisnis yang kompleks (seperti pengecualian hari libur pada target SLA H+2). Data ini kemudian diarsipkan ke dalam arsitektur *Data Warehouse* berbasis *Star Schema* untuk memfasilitasi *Online Analytical Processing* (OLAP).

---

## Tujuan Proyek

Tujuan utama dari pengembangan arsitektur Data Warehouse ini adalah:
1. Melakukan ekstraksi data gabungan dari *flat file* (dataset operasional logistik) dan *Public API* (data Libur Nasional Nager.Date).
2. Melakukan proses transformasi dan pembersihan data (*cleansing*), termasuk penerapan *Business Logic* untuk kalkulasi batas waktu pengemasan H+2 yang mengkompensasi hari Minggu dan libur nasional.
3. Memuat (*load*) data ke dalam RDBMS PostgreSQL menggunakan mekanisme *Table Partitioning* untuk optimalisasi performa.
4. Merancang pemodelan dimensi (*Star Schema*) yang terdiri dari tabel fakta SLA dan tabel-tabel dimensi pendukung (Waktu, Geografi, Kurir, dan Alasan Keterlambatan).
5. Membangun model *CUBE query* OLAP interaktif menggunakan pustaka Atoti.
6. Menyajikan *insight* intelijen bisnis melalui *dashboard* multidimensi agar manajemen dapat melakukan *drill-down* dalam analisis akar masalah (*Root Cause Analysis*) keterlambatan.

---

## Dataset

Sumber dataset:

[https://www.kaggle.com/datasets/bakitacos/indonesia-e-commerce-sales-and-shipping-20232025] & Nager.Date API (https://date.nager.at/)
Dataset ini memiliki granularitas per-pesanan (order-level) yang mencakup riwayat transaksi operasional logistik e-commerce. Setiap baris data merepresentasikan satu kejadian pesanan pada waktu tertentu. Beberapa atribut utama dalam dataset meliputi ID pesanan, waktu pesanan dibuat, status pesanan, metrik berat paket, atribut geografis pembeli (provinsi dan kota), serta opsi layanan pengiriman. Selain itu, proyek ini juga memadukan data sekunder dari public API berupa daftar tanggal libur nasional Indonesia untuk mendukung akurasi kalkulasi hari kerja pada aturan SLA.
