# 📊 P8: Real-Time Fraud Analytics Pipeline
**Mata Kuliah:** Teknologi Big Data  
**Dosen Pengampu:** Muhayat, M.IT  
**Mahasiswa:** Mahdalina (230104040127)

---

## 📝 Deskripsi Proyek
Proyek ini mengimplementasikan pipeline pemrosesan data besar secara real-time untuk analisis transaksi perbankan. Sistem ini dirancang untuk mensimulasikan aliran data transaksi, memprosesnya menggunakan framework streaming, dan memvisualisasikannya ke dalam dashboard interaktif.

## 🏗️ Arsitektur Sistem
Sistem ini menggunakan arsitektur modern Big Data yang terdiri dari:
1. **Data Source (Producer)**: Python script yang mensimulasikan transaksi real-time.
2. **Message Broker**: **Apache Kafka** untuk menangani antrian pesan data.
3. **Stream Processing**: **Apache Spark Streaming** untuk memproses dan menyimpan data ke format Parquet.
4. **Data Storage**: Local storage dengan skema penyimpanan terstruktur.
5. **Visualization**: **Streamlit Dashboard** untuk monitoring metrik transaksi secara live.



## 🚀 Teknologi yang Digunakan
* **Language:** Python 3.x
* **Big Data Framework:** Apache Spark 3.x (PySpark)
* **Message Broker:** Apache Kafka
* **Library Utama:** Pandas, Matplotlib, Streamlit, Findspark
* **Data Format:** Parquet (Snappy Compressed)

## 📂 Struktur Folder
```text
bigdata-project/
├── scripts/
│   ├── kafka_producer_bank.py       # Pengirim data ke Kafka
│   ├── spark_streaming_fraud_v2.py  # Pemroses data streaming
│   └── visualization_layer.py       # Logika dashboard & grafik
├── data/
│   ├── clean/parquet/              # Hasil olahan Spark
│   └── checkpoints/                # Metadata streaming
├── reports/
│   └── category_revenue.png         # Export grafik statis
└── README.md
