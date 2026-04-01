# Praktikum 4 - Streaming Processing + Real-Time Dashboard

**Nama:** Helma Afifah
**NIM:** 230104040215
**Mata Kuliah:** Big Data Technology
**Dosen:** Muhayat, M.IT
**Tahun:** 2026

## Deskripsi
Implementasi Streaming Processing menggunakan Spark Structured Streaming
dan Real-Time Dashboard menggunakan Streamlit.

## Pipeline
Transaction Generator → stream_data/ → Spark Streaming → Parquet → Streamlit Dashboard

## Cara Menjalankan

### Terminal 1 - Spark Streaming
```bash
spark-submit scripts/streaming_layer.py
```

### Terminal 2 - Transaction Generator
```bash
python3 scripts/transaction_generator.py
```

### Terminal 3 - Dashboard
```bash
python -m streamlit run dashboard/dashboard_streamlit.py
```

## Teknologi
- Apache Spark (PySpark) - Stream Processing
- Parquet - Data Lake Storage
- Streamlit - Real-Time Dashboard
