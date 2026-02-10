# LOGBOOK ANALITIK — PREDIKSI PLACEMENT MAHASISWA

---

## Halaman Identitas

| Field | Detail |
|---|---|
| **Nama** | Allfiano Dwiyan Putra |
| **NIM** | 207006516070 |
| **Program Studi** | Sistem Informasi |
| **Dataset** | Campus Recruitment (215 mahasiswa) |
| **Metode** | Klasifikasi Supervised Learning |
| **Model Terbaik** | Logistic Regression |
| **Akurasi Terbaik** | 88.37% |
| **F1-Score Terbaik** | 0.9180 |

---

## Ringkasan Eksekusi

Proyek ini nganalisis faktor-faktor akademik dan employability yang ngaruh ke keberhasilan placement kerja mahasiswa. Dataset Campus Recruitment yang isinya 215 data mahasiswa dengan 15 variabel dimuat, dicek kualitasnya (missing values, inkonsistensi kategori, outlier), dibersihkan (standarisasi gender, drop kolom ga relevan, imputasi), diperkaya dengan fitur baru (Rata-rata Akademik), di-encode, terus dimodelkan pake 3 algoritma klasifikasi (Logistic Regression, Random Forest, Gradient Boosting). Evaluasi pake accuracy, precision, recall, F1-score, dan cross-validation 5-fold. Model terbaik yaitu Logistic Regression dengan F1-Score 0.9180 dan Accuracy 88.37%. Semua proses didokumentasiin di notebook Python dan outputnya reproducible.

---

## Logbook Analitik

---

### Entry 01 — Menelaah Data (Data Understanding)

**Tujuan Entry:** Load dataset, paham struktur, cek dimensi, identifikasi tipe variabel, dan ringkasan statistik awal.

**Checklist Bukti:**
- [x] Dataset berhasil di-load dari CSV
- [x] Tabel ringkasan struktur 15 variabel
- [x] Statistik deskriptif numerik
- [x] Statistik deskriptif kategorikal
- [x] Distribusi target variable

**Tabel Ringkas — Struktur Dataset (215 baris x 15 kolom):**

| No | Kolom | Tipe Data | Non-Null | Null | Deskripsi |
|----|-------|-----------|----------|------|-----------|
| 1 | ID | int64 | 215 | 0 | Identifikasi unik mahasiswa |
| 2 | Jenis Kelamin | object | 214 | 1 | Gender (M/F) |
| 3 | Nilai rata-rata SMP | float64 | 213 | 2 | Performa akademik SMP |
| 4 | Lembaga pendidikan kelas 10 | object | 215 | 0 | Internasional / Negeri / Swasta |
| 5 | Nilai rata-rata SMA | float64 | 214 | 1 | Performa akademik SMA |
| 6 | Lembaga pendidikan kelas 12 | object | 215 | 0 | Internasional / Negeri / Swasta |
| 7 | Jurusan saat SMA | object | 215 | 0 | Commerce / Science / Arts |
| 8 | IPK | float64 | 215 | 0 | Indeks Prestasi Kumulatif |
| 9 | Program studi sarjana | object | 215 | 0 | Sci&Tech / Comm&Mgmt / Others |
| 10 | Pengalaman kerja sebelum lulus | object | 215 | 0 | Yes / No |
| 11 | Nilai tes kemampuan kerja | float64 | 209 | 6 | Skor employability test |
| 12 | Pendidikan pascasarjana | object | 215 | 0 | Mkt&HR / Mkt&Fin |
| 13 | Nilai rata-rata pascasarjana | float64 | 215 | 0 | Performa pascasarjana |
| 14 | status kelulusan (Bekerja/Belum) | object | 215 | 0 | **TARGET** — Placed / Not Placed |
| 15 | Gaji | float64 | 148 | 67 | Gaji yang diterima (conditional) |

**Statistik Deskriptif — Variabel Numerik:**

| Statistik | Nilai SMP | Nilai SMA | IPK | Tes Kemampuan Kerja | Nilai Pascasarjana | Gaji |
|-----------|-----------|-----------|-----|---------------------|--------------------|------|
| count | 213 | 214 | 215 | 209 | 215 | 148 |
| mean | 67.27 | 66.33 | 66.37 | 72.11 | 62.28 | 5,773,108 |
| std | 10.84 | 10.92 | 7.36 | 13.35 | 5.83 | 1,869,149 |
| min | 40.89 | 37.00 | 50.00 | 50.00 | 51.21 | 4,000,000 |
| 25% | 60.40 | 60.85 | 61.00 | 60.00 | 57.94 | 4,800,000 |
| median | 67.00 | 65.00 | 66.00 | 71.00 | 62.00 | 5,300,000 |
| 75% | 75.40 | 73.00 | 72.00 | 84.00 | 66.26 | 6,000,000 |
| max | 89.40 | 97.70 | 91.00 | 98.00 | 77.89 | 18,800,000 |

**Distribusi Target Variable:**

| Status | Jumlah | Persentase |
|--------|--------|------------|
| Placed | 148 | 68.8% |
| Not Placed | 67 | 31.2% |

**Catatan Temuan:** Dataset relatif kecil (215 baris) tapi lengkap secara variabel. Distribusi target ada sedikit imbalance — kelas Placed mendominasi (68.8%). Kolom Gaji cuma keisi buat mahasiswa yang Placed (148 dari 215), ini bukan error tapi emang conditional. Variabel numerik punya range yang bervariasi, perlu dicek outlier lebih lanjut.

---

### Entry 02 — Validasi Data (Quality Assessment)

**Tujuan Entry:** Audit kualitas data — cek missing values, inkonsistensi kategori, dan outlier numerik.

**Checklist Bukti:**
- [x] Tabel missing values per kolom
- [x] Identifikasi inkonsistensi kategorikal
- [x] Tabel deteksi outlier (IQR method)
- [x] Grafik visualisasi missing values
- [x] Grafik boxplot outlier

**Tabel Missing Values:**

| Kolom | Jumlah Missing | Persentase (%) |
|-------|----------------|----------------|
| Gaji | 67 | 31.16 |
| Nilai tes kemampuan kerja | 6 | 2.79 |
| Nilai rata-rata SMP | 2 | 0.93 |
| Jenis Kelamin | 1 | 0.47 |
| Nilai rata-rata SMA | 1 | 0.47 |
| **Total** | **77 / 3225 sel** | **2.39%** |

**Inkonsistensi Kategorikal:**

| Kolom | Nilai Unik | Masalah |
|-------|------------|---------|
| Jenis Kelamin | M, F, Male, Female, NaN | Ada 4 varian + 1 NaN, harusnya cuma 2 |
| Lembaga pendidikan kelas 10 | Internasional, Negeri, Swasta | Bersih |
| Lembaga pendidikan kelas 12 | Internasional, Negeri, Swasta | Bersih |
| Jurusan saat SMA | Commerce, Science, Arts | Bersih |
| Program studi sarjana | Sci&Tech, Comm&Mgmt, Others | Bersih |
| Pengalaman kerja sebelum lulus | No, Yes | Bersih |
| Pendidikan pascasarjana | Mkt&HR, Mkt&Fin | Bersih |

Detail inkonsistensi Jenis Kelamin:

| Nilai | Jumlah |
|-------|--------|
| M | 132 |
| F | 73 |
| Male | 7 |
| Female | 2 |
| NaN | 1 |

**Deteksi Outlier (IQR Method):**

| Kolom | Q1 | Q3 | IQR | Batas Bawah | Batas Atas | Jumlah Outlier |
|-------|----|----|-----|-------------|------------|----------------|
| Nilai rata-rata SMP | 60.40 | 75.40 | 15.00 | 37.90 | 97.90 | 0 |
| Nilai rata-rata SMA | 60.85 | 73.00 | 12.15 | 42.62 | 91.23 | 8 |
| IPK | 61.00 | 72.00 | 11.00 | 44.50 | 88.50 | 1 |
| Nilai tes kemampuan kerja | 60.00 | 84.00 | 24.00 | 24.00 | 120.00 | 0 |
| Nilai rata-rata pascasarjana | 57.95 | 66.25 | 8.31 | 45.48 | 78.72 | 0 |
| Gaji | 4,800,000 | 6,000,000 | 1,200,000 | 3,000,000 | 7,800,000 | 15 |

**Catatan Temuan:** Missing values secara keseluruhan cuma 2.39% — relatif kecil. Yang paling banyak missing itu Gaji (31.16%), tapi ini wajar karena emang cuma ada buat mahasiswa yang Placed. Inkonsistensi utama ada di kolom Jenis Kelamin yang punya 4 varian penulisan (M, F, Male, Female). Outlier ada di Nilai SMA (8), IPK (1), dan Gaji (15), tapi semuanya nilai sah — bukan error input.

---

### Entry 03 — Menentukan Objek Data (Target & Feature Definition)

**Tujuan Entry:** Tentuin target variable, fitur input, dan kolom yang harus di-drop.

**Checklist Bukti:**
- [x] Target variable didefinisiin
- [x] Kolom yang di-drop beserta alasannya
- [x] Daftar fitur input final

**Keputusan:**

| Aspek | Detail |
|-------|--------|
| **Target Variable** | `status kelulusan (Bekerja/Belum)` — binary (Placed / Not Placed) |
| **Kolom yang di-drop** | `ID` (ga prediktif, cuma identifier), `Gaji` (data leakage — cuma ada buat yang Placed) |
| **Fitur input awal** | 12 variabel (6 numerik + 6 kategorikal) |

**Daftar Fitur Input:**

| No | Fitur | Tipe | Peran |
|----|-------|------|-------|
| 1 | Jenis Kelamin | Kategorikal | Demografis |
| 2 | Nilai rata-rata SMP | Numerik | Akademik |
| 3 | Lembaga pendidikan kelas 10 | Kategorikal | Background pendidikan |
| 4 | Nilai rata-rata SMA | Numerik | Akademik |
| 5 | Lembaga pendidikan kelas 12 | Kategorikal | Background pendidikan |
| 6 | Jurusan saat SMA | Kategorikal | Background pendidikan |
| 7 | IPK | Numerik | Akademik |
| 8 | Program studi sarjana | Kategorikal | Background pendidikan |
| 9 | Pengalaman kerja sebelum lulus | Kategorikal | Employability |
| 10 | Nilai tes kemampuan kerja | Numerik | Employability |
| 11 | Pendidikan pascasarjana | Kategorikal | Background pendidikan |
| 12 | Nilai rata-rata pascasarjana | Numerik | Akademik |

**Catatan Temuan:** Kolom Gaji harus di-drop karena bikin data leakage — informasi gaji cuma ada buat mahasiswa yang Placed, jadi kalo dipake sebagai fitur, model bakal "curang" karena udah tau jawabannya. Kolom ID juga di-drop karena ga punya informasi prediktif.

---

### Entry 04 — Membersihkan Data (Data Cleaning)

**Tujuan Entry:** Standarisasi kategori, imputasi missing values, encoding variabel kategorikal.

**Checklist Bukti:**
- [x] Standarisasi Jenis Kelamin (Male → M, Female → F)
- [x] Drop kolom ID dan Gaji
- [x] Imputasi numerik (median)
- [x] Imputasi kategorikal (modus)
- [x] Label encoding semua variabel kategorikal
- [x] Tabel before vs after

**Strategi Cleaning:**

| Masalah | Strategi | Alasan |
|---------|----------|--------|
| Jenis Kelamin inkonsisten | Replace Male → M, Female → F | Standarisasi ke format yang paling banyak |
| Missing numerik (9 sel) | Imputasi pake **median** | Median lebih tahan terhadap outlier dibanding mean |
| Missing kategorikal (1 sel) | Imputasi pake **modus** | Modus = nilai paling sering muncul, paling representatif |
| Kolom ID & Gaji | Drop | ID ga prediktif, Gaji bikin data leakage |
| Variabel kategorikal | Label Encoding | Konversi ke numerik buat input model ML |

**Tabel Before vs After:**

| Aspek | Sebelum Cleaning | Sesudah Cleaning |
|-------|------------------|------------------|
| Jumlah baris | 215 | 215 |
| Jumlah kolom | 15 | 13 |
| Total missing values | 77 | 0 |
| Varian Jenis Kelamin | M, F, Male, Female, NaN | M, F |
| Kolom ID | Ada | Dihapus |
| Kolom Gaji | Ada | Dihapus |

**Catatan Temuan:** Setelah cleaning, dataset jadi 215 baris x 13 kolom tanpa missing values sama sekali. Standarisasi gender ngerubah 7 "Male" jadi "M" dan 2 "Female" jadi "F". Imputasi numerik pake median buat ngurangin pengaruh outlier. Semua variabel kategorikal berhasil di-encode jadi angka.

---

### Entry 05 — Mengkonstruksi Data (Feature Engineering)

**Tujuan Entry:** Bikin fitur baru yang bisa ningkatin performa model dan analisis korelasi antar fitur.

**Checklist Bukti:**
- [x] Fitur baru `Rata_rata_Akademik` dibuat
- [x] Heatmap korelasi
- [x] Tabel korelasi terhadap target
- [x] Distribusi fitur per kelas target

**Fitur Baru:**

| Fitur | Formula | Alasan |
|-------|---------|--------|
| `Rata_rata_Akademik` | Mean(Nilai SMP, Nilai SMA, IPK, Nilai Pascasarjana) | Komposit skor akademik keseluruhan, nangkep performa akademik secara holistik |

**Total fitur setelah engineering: 13** (12 asli + 1 baru)

**Korelasi Fitur terhadap Target (setelah encoding):**

| Fitur | Korelasi | Arah |
|-------|----------|------|
| Nilai rata-rata SMP | 0.6032 | Positif kuat |
| Rata_rata_Akademik | 0.5891 | Positif kuat |
| Nilai rata-rata SMA | 0.4906 | Positif sedang |
| IPK | 0.4799 | Positif sedang |
| Lembaga pendidikan kelas 12 | -0.3187 | Negatif sedang |
| Pengalaman kerja sebelum lulus | 0.2761 | Positif lemah |
| Pendidikan pascasarjana | -0.2507 | Negatif lemah |
| Lembaga pendidikan kelas 10 | -0.2373 | Negatif lemah |
| Nilai tes kemampuan kerja | 0.1259 | Positif lemah |
| Jenis Kelamin | 0.0975 | Positif sangat lemah |
| Nilai rata-rata pascasarjana | 0.0769 | Positif sangat lemah |
| Jurusan saat SMA | 0.0334 | Positif sangat lemah |
| Program studi sarjana | -0.0204 | Negatif sangat lemah |

**Catatan Temuan:** Variabel akademik mendominasi korelasi tertinggi — Nilai SMP (0.60), Rata-rata Akademik (0.59), Nilai SMA (0.49), IPK (0.48). Fitur baru `Rata_rata_Akademik` langsung masuk top-2 korelasi, konfirmasi kalo fitur ini useful. Pengalaman kerja punya korelasi positif (0.28), sementara Jenis Kelamin dan Program Studi hampir ga berkorelasi.

---

### Entry 06 — Membangun Skenario Model (Model Planning)

**Tujuan Entry:** Tentuin algoritma, strategi split data, dan metrik evaluasi.

**Checklist Bukti:**
- [x] 3 algoritma dipilih beserta alasannya
- [x] Strategi train-test split
- [x] Metrik evaluasi yang dipake
- [x] Cross-validation strategy

**Algoritma yang Dipilih:**

| No | Algoritma | Alasan Pemilihan |
|----|-----------|------------------|
| 1 | **Logistic Regression** | Model linear baseline, interpretable, cocok buat klasifikasi biner |
| 2 | **Random Forest Classifier** | Ensemble of decision trees, bisa tangkep interaksi non-linear, robust terhadap outlier |
| 3 | **Gradient Boosting Classifier** | Sequential boosting, biasanya kasih performa tinggi di dataset tabular |

**Strategi Evaluasi:**

| Aspek | Detail |
|-------|--------|
| Train-Test Split | 80% training (172 data), 20% testing (43 data) |
| Stratified | Ya — proporsi target dijaga di train dan test |
| Random State | 42 (buat reproducibility) |
| Cross-Validation | 5-fold StratifiedKFold, shuffle=True |
| Metrik Utama | **F1-Score** — seimbang antara precision dan recall |
| Metrik Pendukung | Accuracy, Precision, Recall, Confusion Matrix |

**Catatan Temuan:** F1-Score dipilih sebagai metrik utama karena dataset agak imbalanced (68.8% vs 31.2%). Accuracy aja bisa misleading di dataset yang ga seimbang. Pake 3 model berbeda buat bandingin pendekatan linear vs ensemble.

---

### Entry 07 — Membangun Model (Model Training)

**Tujuan Entry:** Training 3 model, catat performa di test set dan cross-validation.

**Checklist Bukti:**
- [x] 3 model berhasil di-training
- [x] Tabel perbandingan performa test set
- [x] Tabel cross-validation scores
- [x] Confusion matrix tiap model
- [x] Grafik perbandingan metrik

**Hasil Evaluasi — Test Set (43 data):**

| Metrik | Logistic Regression | Random Forest | Gradient Boosting |
|--------|--------------------:|-----:|-----:|
| **Accuracy** | **0.8837** | 0.8140 | **0.8837** |
| **Precision** | **0.9032** | 0.8235 | **0.9032** |
| **Recall** | **0.9333** | 0.9333 | **0.9333** |
| **F1-Score** | **0.9180** | 0.8750 | **0.9180** |

**Confusion Matrix:**

| Model | TN | FP | FN | TP |
|-------|----|----|----|----|
| Logistic Regression | 10 | 3 | 2 | 28 |
| Random Forest | 7 | 6 | 2 | 28 |
| Gradient Boosting | 10 | 3 | 2 | 28 |

**Cross-Validation 5-Fold (F1-Score di Training Set):**

| Model | Fold-1 | Fold-2 | Fold-3 | Fold-4 | Fold-5 | Mean | Std |
|-------|--------|--------|--------|--------|--------|------|-----|
| Logistic Regression | 0.9412 | 0.9362 | 0.9130 | 0.8444 | 0.9583 | **0.9186** | 0.0398 |
| Random Forest | 0.8889 | 0.8846 | 0.8936 | 0.7727 | 0.9583 | 0.8796 | 0.0599 |
| Gradient Boosting | 0.9057 | 0.9200 | 0.8636 | 0.7442 | 0.9388 | 0.8745 | 0.0697 |

**Keputusan: Logistic Regression = MODEL TERBAIK**

Alasannya:
- F1-Score test set tertinggi (0.9180, sama kayak GB)
- CV F1 Mean tertinggi (0.9186)
- CV Std terkecil (0.0398) — paling stabil di semua fold
- Model paling interpretable — bisa liat langsung pengaruh tiap fitur dari koefisien

**Catatan Temuan:** Menariknya, model linear sederhana (Logistic Regression) perform sama baiknya atau bahkan lebih baik dari ensemble methods. Ini nunjukin kalo relasi antara fitur dan target di dataset ini emang bersifat linear. LR juga punya cross-validation paling stabil (std paling kecil), berarti ga cuma perform bagus di satu split aja tapi konsisten.

---

### Entry 08 — Evaluasi Hasil Pemodelan (Model Evaluation)

**Tujuan Entry:** Deep dive ke confusion matrix, classification report, dan analisis error model terbaik.

**Checklist Bukti:**
- [x] Classification report lengkap model terbaik
- [x] Analisis per-kelas (Placed vs Not Placed)
- [x] Grafik confusion matrix (heatmap)
- [x] Grafik perbandingan metrik antar model

**Classification Report — Logistic Regression (Model Terbaik):**

| Kelas | Precision | Recall | F1-Score | Support |
|-------|-----------|--------|----------|---------|
| Not Placed | 0.8333 | 0.7692 | 0.8000 | 13 |
| Placed | 0.9032 | 0.9333 | 0.9180 | 30 |
| **Macro Avg** | **0.8683** | **0.8513** | **0.8590** | **43** |
| **Weighted Avg** | **0.8821** | **0.8837** | **0.8823** | **43** |

**Analisis Error:**
- **False Positive (FP = 3):** 3 mahasiswa Not Placed tapi diprediksi Placed — model terlalu optimis buat 3 kasus ini
- **False Negative (FN = 2):** 2 mahasiswa Placed tapi diprediksi Not Placed — model missed 2 mahasiswa yang seharusnya placed
- **Total error rate:** 5 dari 43 = 11.63%

**Catatan Temuan:** Model lebih bagus di kelas Placed (F1: 0.92) dibanding Not Placed (F1: 0.80). Ini wajar karena data training lebih banyak di kelas Placed. Secara keseluruhan, performa model solid dengan error rate cuma 11.63%.

---

### Entry 09 — Review & Interpretasi Hasil

**Tujuan Entry:** Analisis fitur paling berpengaruh, interpretasi koefisien, dan rumuskan rekomendasi kebijakan.

**Checklist Bukti:**
- [x] Koefisien Logistic Regression
- [x] Feature importance Random Forest
- [x] Top 5 fitur terpenting
- [x] Visualisasi boxplot fitur penting per kelas
- [x] 4 rekomendasi kebijakan

**Koefisien Logistic Regression (Model Terbaik):**

| Fitur | Koefisien | Interpretasi |
|-------|-----------|-------------|
| Pengalaman kerja sebelum lulus | +1.6527 | Pengaruh positif terkuat — punya pengalaman kerja ningkatin peluang placement |
| Lembaga pendidikan kelas 12 | -1.2812 | Pengaruh negatif kuat — jenis lembaga ngaruh signifikan |
| Jenis Kelamin | +1.0439 | Pengaruh positif — ada perbedaan gender |
| Jurusan saat SMA | -0.6092 | Pengaruh negatif sedang |
| Program studi sarjana | -0.5492 | Pengaruh negatif sedang |
| Pendidikan pascasarjana | -0.2459 | Pengaruh negatif kecil |
| Lembaga pendidikan kelas 10 | +0.2399 | Pengaruh positif kecil |
| Nilai rata-rata pascasarjana | -0.2267 | Pengaruh negatif kecil |
| Nilai rata-rata SMP | +0.2068 | Pengaruh positif kecil |
| IPK | +0.1778 | Pengaruh positif kecil |
| Rata_rata_Akademik | +0.0496 | Pengaruh positif sangat kecil |
| Nilai rata-rata SMA | +0.0404 | Pengaruh positif sangat kecil |
| Nilai tes kemampuan kerja | -0.0186 | Hampir ga berpengaruh |

**Feature Importance — Random Forest:**

| Rank | Fitur | Importance |
|------|-------|------------|
| 1 | Nilai rata-rata SMP | 0.2223 |
| 2 | IPK | 0.1778 |
| 3 | Rata_rata_Akademik | 0.1774 |
| 4 | Nilai rata-rata SMA | 0.1104 |
| 5 | Nilai rata-rata pascasarjana | 0.0994 |
| 6 | Nilai tes kemampuan kerja | 0.0577 |
| 7 | Lembaga pendidikan kelas 12 | 0.0354 |
| 8 | Pengalaman kerja sebelum lulus | 0.0281 |
| 9 | Lembaga pendidikan kelas 10 | 0.0245 |
| 10 | Pendidikan pascasarjana | 0.0182 |
| 11 | Jenis Kelamin | 0.0176 |
| 12 | Program studi sarjana | 0.0164 |
| 13 | Jurusan saat SMA | 0.0148 |

**Rangkuman Top 5 Fitur (gabungan kedua model):**

| Rank | Fitur | Bukti LR (Koefisien) | Bukti RF (Importance) |
|------|-------|-------|------|
| 1 | Nilai rata-rata SMP | +0.2068 | 0.2223 (rank #1) |
| 2 | IPK | +0.1778 | 0.1778 (rank #2) |
| 3 | Rata_rata_Akademik | +0.0496 | 0.1774 (rank #3) |
| 4 | Pengalaman kerja sebelum lulus | +1.6527 (rank #1 LR) | 0.0281 |
| 5 | Nilai rata-rata SMA | +0.0404 | 0.1104 (rank #4) |

---

## Rekomendasi Strategis Berbasis Data

### Rekomendasi 1: Peningkatan Standar Akademik

**Dasar data:** Variabel akademik mendominasi top features di kedua model. Nilai SMP (korelasi 0.60 dengan target) dan IPK (korelasi 0.48) jadi prediktor utama placement.

**Rekomendasi:** Institusi perlu fokus ningkatin kualitas pengajaran, terutama di jenjang awal (SMP-SMA). Program remedial dan tutoring buat mahasiswa dengan performa akademik di bawah median (67.00 buat SMP, 65.00 buat SMA) bisa ningkatin peluang placement secara signifikan.

### Rekomendasi 2: Program Kesiapan Kerja & Employability

**Dasar data:** Pengalaman kerja sebelum lulus punya koefisien LR tertinggi (+1.6527), nunjukin pengaruh paling kuat di model linear. Nilai tes kemampuan kerja juga ada di top features RF.

**Rekomendasi:** Kembangkan program pelatihan employability, soft skills, dan simulasi tes kerja yang terintegrasi di kurikulum. Wajibkan minimal 1 pengalaman kerja/magang sebelum lulus — ini efek terbesarnya menurut model.

### Rekomendasi 3: Perluasan Program Magang

**Dasar data:** Pengalaman kerja (korelasi 0.28 dengan target) kasih kontribusi positif yang konsisten di kedua model. Mahasiswa yang punya pengalaman kerja sebelum lulus punya peluang placement lebih tinggi.

**Rekomendasi:** Perluas kerjasama industri buat program magang. Targetin mahasiswa yang belum punya pengalaman kerja dari semester awal, bukan nunggu semester akhir.

### Rekomendasi 4: Early Warning System

**Dasar data:** Model Logistic Regression dengan akurasi 88.37% dan F1-Score 0.9180 udah cukup robust buat dipake sebagai alat deteksi dini.

**Rekomendasi:** Implementasiin model ini sebagai early warning system buat identifikasi mahasiswa yang berisiko ga dapet placement. Intervensi bisa dilakuin lebih awal — misalnya kasih program tambahan buat mahasiswa yang diprediksi "Not Placed" berdasarkan profil akademiknya.

---

## Kesimpulan Akhir

Pipeline analisis Data Science berhasil dibangun dan menghasilkan model klasifikasi yang valid. Seluruh proses mengikuti 9 tahapan Data Science — dari data understanding sampai review & interpretasi. Dataset 215 mahasiswa dengan 15 variabel diproses, dibersihkan, dan dimodelkan menggunakan 3 algoritma klasifikasi. Logistic Regression terpilih sebagai model terbaik dengan F1-Score 0.9180, Accuracy 88.37%, dan performa cross-validation paling stabil (CV F1 Mean: 0.9186, Std: 0.0398). Faktor utama keberhasilan placement adalah performa akademik (Nilai SMP, IPK, Rata-rata Akademik) dan pengalaman kerja sebelum lulus. Rekomendasi utama: tingkatkan standar akademik, perluas program magang, dan implementasikan early warning system berbasis model ini.

---

## Limitasi

1. **Dataset kecil** — 215 sampel, bisa ngaruh ke generalisasi model. Idealnya perlu 500+ data.
2. **Cross-sectional** — Data ga nangkep perubahan temporal (misalnya tren placement per tahun).
3. **Variabel terbatas** — Ga semua faktor yang ngaruh ke placement ada di dataset (misal: kemampuan komunikasi, networking, kondisi pasar kerja, lokasi geografis).
4. **Imbalanced** — Rasio 68.8:31.2 bisa bikin model lebih "bagus" di kelas mayoritas (Placed).

---

## Lampiran: Tools & Library

| Tool / Library | Versi | Kegunaan |
|----------------|-------|----------|
| Python | 3.7.9 | Bahasa pemrograman utama |
| pandas | 1.3.5 | Manipulasi dan analisis data |
| numpy | 1.21.6 | Komputasi numerik |
| matplotlib | 3.5.3 | Visualisasi dasar |
| seaborn | 0.12.2 | Visualisasi statistik |
| scikit-learn | 1.0.2 | Machine learning pipeline |

---

**Dibuat oleh:** Allfiano Dwiyan Putra
**NIM:** 207006516070
