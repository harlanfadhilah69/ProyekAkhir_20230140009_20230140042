# Sistem Deteksi Penipuan Transaksi Kartu Kredit (*Credit Card Fraud Detection*) Berbasis Apache Hadoop & PySpark


---

## 1. Deskripsi Proyek
Proyek ini membangun *pipeline* pemrosesan Big Data secara *end-to-end* (*Batch Processing*) untuk mendeteksi transaksi penipuan kartu kredit (*credit card fraud*) pada **500.000 rekaman transaksi**. Arsitektur sistem mengintegrasikan **Apache Hadoop HDFS** sebagai penyimpanan terdistribusi, **Apache Spark (PySpark MLlib)** untuk pembersihan data, rekayasa fitur (*feature engineering*), kalibrasi bobot kelas (*class weighting*), dan pelatihan dua model klasifikasi (**Random Forest** dan **Logistic Regression**), serta **Tableau Public** (dilengkapi versi web SVG mandiri) untuk visualisasi analitik.

### Anggota Kelompok
1. **Harlan Fadhilah** (`20230140009`)
2. **Muhammad Dean Dwi Bekti** (`20230140042`)

### Sumber Dataset
- **Nama Dataset:** Credit Card Fraud Detection Dataset (500K Records)
- **Penyedia:** Kaggle ([Credit Card Fraud Detection 500K Transactions](https://www.kaggle.com/datasets/kuldeepjangra/credit-card-fraud-detection-500k-transactions))
- **Karakteristik:** 500.000 baris, 25 kolom, format CSV (`~84,0 MB`), dengan distribusi kelas sangat tidak seimbang (*imbalanced data*: **97,67%** transaksi normal dan **2,33%** transaksi *fraud*).

### Ringkasan Hasil Evaluasi Model
| Model Klasifikasi | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Random Forest** | **0,93340 (93,34%)** | 0,95594 (95,59%) | **0,93340 (93,34%)** | **0,94434** |
| **Logistic Regression** | 0,88921 (88,92%) | **0,95662 (95,66%)** | 0,88921 (88,92%) | 0,92068 |

---

## 2. Kebutuhan & Dependensi
- **Penyimpanan Terdistribusi:** Ubuntu (WSL2) dengan **Apache Hadoop 3.x (HDFS)**
- **Lingkungan Pemrosesan:** Google Colab / Python 3.10+ dengan Java JDK 11/17
- **Library Python Utama:** `pyspark` (v4.0.5), `pandas`
- **Visualisasi Dashboard:**
  - **Tableau Public:** [Lihat Dashboard Interaktif](https://public.tableau.com/views/CreditCardFraudDetection_20230140009_20230140042/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
  - **Dashboard Web Lokal:** `https://drive.google.com/file/d/1UIkIPyXM9pTp00XZTqBnl1i-a9S29xdX/view?usp=drive_link` (dapat dibuka langsung di peramban/browser tanpa koneksi internet)

---

## 3. Langkah Menjalankan Proyek

### Tahap 1: Menjalankan Layanan Hadoop HDFS & Menyimpan Dataset Mentah
Buka terminal **Ubuntu WSL2**, jalankan layanan HDFS, buat direktori kerja, dan unggah dataset mentah (`credit_card_fraud_detection_500k.csv`) ke HDFS (atau jalankan `bash code/hdfs_pipeline.sh`):
```bash
# 1. Aktifkan klaster HDFS dan cek daemon aktif
start-dfs.sh
jps

# 2. Buat direktori input & output di HDFS
hdfs dfs -mkdir -p /user/fraud_project/input
hdfs dfs -mkdir -p /user/fraud_project/output

# 3. Unggah dataset mentah ke HDFS input
hdfs dfs -put -f credit_card_fraud_detection_500k.csv /user/fraud_project/input/
hdfs dfs -ls -h /user/fraud_project/input/
```

### Tahap 2: Pemrosesan & Pemodelan di Google Colab (PySpark MLlib)
1. Buka berkas `code/20230140009_20230140042_FraudDetection_2Models.ipynb` di **Google Colab**.
2. Jalankan **Sel 1** untuk menginstal `pyspark` dan mengunggah dataset CSV (dapat menggunakan dataset penuh 500K dari Kaggle atau `data/sample_credit_card_fraud_1000.csv` untuk pengujian cepat).
3. Jalankan **Sel 2** untuk melakukan pembersihan data, ekstraksi fitur waktu (`tx_hour`), transformasi fitur (`StringIndexer`, `OneHotEncoder`, `VectorAssembler`, `StandardScaler`), kalibrasi `classWeight`, serta pelatihan dan evaluasi model **Random Forest** dan **Logistic Regression**.
4. Jalankan **Sel 3** untuk menghasilkan keluaran CSV (`hasil_evaluasi_2model.csv`, `tren_jam_fraud.csv`, `data_visualisasi_fraud.csv`) serta merender dan mengunduh `dashboard_fraud.html`.

### Tahap 3: Menyimpan Hasil Akhir ke HDFS & Membuka Visualisasi
1. Unggah kembali ketiga berkas CSV hasil keluaran PySpark ke direktori output HDFS:
   ```bash
   hdfs dfs -put -f hasil_evaluasi_2model.csv /user/fraud_project/output/
   hdfs dfs -put -f tren_jam_fraud.csv /user/fraud_project/output/
   hdfs dfs -put -f data_visualisasi_fraud.csv /user/fraud_project/output/
   hdfs dfs -ls -h /user/fraud_project/output/
   ```
2. Buka dashboard interaktif melalui tautan **Tableau Public** pada bagian *Kebutuhan & Dependensi* di atas, atau buka berkas `docs/dashboard_fraud.html` secara langsung menggunakan peramban web.
