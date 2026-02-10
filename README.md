# Analisis Rekrutmen Kampus — Prediksi Penempatan Kerja Mahasiswa

**Dibuat oleh:** Allfiano Dwiyan Putra  
**NIM:** 207006516070

---

## Tentang Proyek

Proyek Data Science end-to-end yang analisis faktor-faktor akademik dan employability yang ngaruh ke status penempatan kerja (placement) mahasiswa. Pake machine learning klasifikasi buat bangun model prediktif yang bisa identifikasi mahasiswa berpotensi dapet placement setelah lulus.

## Dataset

- **Sumber:** Campus Recruitment Dataset
- **Jumlah Data:** 215 mahasiswa
- **Jumlah Variabel:** 15 kolom (13 fitur + 1 target + 1 ID)
- **Target Variable:** Status kelulusan (Placed / Not Placed)

Variabelnya mencakup data demografis (jenis kelamin), akademik (nilai SMP, SMA, IPK, nilai pascasarjana), latar belakang pendidikan (jenis lembaga, jurusan, program studi), dan employability (pengalaman kerja, nilai tes kemampuan kerja).

## Metodologi

Analisis ngikutin 9 tahapan Data Science:

1. **Menelaah Data** — Eksplorasi struktur dan karakteristik dataset
2. **Validasi Data** — Cek missing values, inkonsistensi kategori, outlier
3. **Menentukan Objek Data** — Definisi target dan fitur input
4. **Membersihkan Data** — Imputasi, standarisasi kategori, encoding
5. **Mengkonstruksi Data** — Feature engineering dan seleksi fitur
6. **Membangun Skenario Model** — Pemilihan algoritma dan strategi evaluasi
7. **Membangun Model** — Implementasi 3 model klasifikasi
8. **Evaluasi Hasil** — Confusion matrix, accuracy, precision, recall, F1-score
9. **Review & Interpretasi** — Feature importance dan implikasi kebijakan

### Model yang Dipake

| No | Model | Deskripsi |
|----|-------|-----------|
| 1 | Logistic Regression | Model linear interpretable buat klasifikasi biner |
| 2 | Random Forest | Ensemble method dari decision tree |
| 3 | Gradient Boosting | Ensemble method pake sequential boosting |

## Hasil

- Model klasifikasi berhasil dibangun dengan performa yang oke
- **Faktor utama:** IPK, Nilai SMA, Nilai Tes Kemampuan Kerja, dan Nilai Pascasarjana jadi prediktor terkuat
- Pengalaman kerja sebelum lulus juga kasih kontribusi positif
- Model bisa dipake sebagai early warning system buat identifikasi mahasiswa berisiko ga dapet placement

## Struktur Folder

```
├── dataset/
│   └── Campus Recruitment.csv          # Dataset utama
├── catatan/
│   └── analisis_rekrutmen_kampus.ipynb  # Notebook analisis lengkap
├── laporan/
│   └── laporan_analisis.md             # Laporan tertulis
├── Campus Recruitment.csv              # Dataset (copy di root)
└── README.md                           # Dokumentasi proyek
```

## Cara Jalanin

### Prasyarat
- Python 3.7+
- Jupyter Notebook / JupyterLab / VS Code + ekstensi Jupyter

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Jalanin Analisis

1. Clone repo ini
2. Buka terminal, arahkan ke direktori proyek
3. Jalanin Jupyter Notebook:
   ```bash
   jupyter notebook catatan/analisis_rekrutmen_kampus.ipynb
   ```
4. Atau buka langsung di VS Code

## Teknologi

- Python 3.7+
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

---

**Allfiano Dwiyan Putra** | NIM: 207006516070
