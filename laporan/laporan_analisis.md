# Laporan Analisis Data Science
# Analisis Rekrutmen Kampus: Prediksi Penempatan Kerja Mahasiswa

**Dibuat oleh:** Allfiano Dwiyan Putra  
**NIM:** 207006516070

---

## 1. Pendahuluan

### 1.1 Latar Belakang
Penempatan kerja (placement) itu salah satu indikator utama keberhasilan institusi pendidikan tinggi dalam nyiapin lulusannya buat dunia kerja. Paham faktor-faktor yang ngaruh ke keberhasilan placement jadi kunci buat bikin kebijakan akademik yang lebih efektif. Studi ini nganalisis dataset Campus Recruitment yang isinya data akademik, demografis, dan employability mahasiswa buat bangun model prediktif yang bisa identifikasi mahasiswa berpotensi dapet placement.

### 1.2 Tujuan Bisnis
1. Ningkatin tingkat keberhasilan placement mahasiswa
2. Identifikasi variabel akademik dan kesiapan kerja yang paling signifikan
3. Kasih dasar data-driven buat ningkatin kualitas lulusan

### 1.3 Tujuan Teknis
1. Bangun model klasifikasi buat prediksi status placement (Placed / Not Placed)
2. Ukur kontribusi tiap variabel terhadap prediksi
3. Evaluasi performa model secara kuantitatif dan objektif

---

## 2. Deskripsi Dataset

Dataset terdiri dari **215 data mahasiswa** dengan **15 variabel**:

| No | Variabel | Tipe | Deskripsi |
|----|----------|------|-----------|
| 1 | ID | Numerik | Identifikasi unik mahasiswa |
| 2 | Jenis Kelamin | Kategorikal | M / F |
| 3 | Nilai rata-rata SMP | Numerik | Performa akademik SMP |
| 4 | Lembaga pendidikan kelas 10 | Kategorikal | Negeri / Swasta / Internasional |
| 5 | Nilai rata-rata SMA | Numerik | Performa akademik SMA |
| 6 | Lembaga pendidikan kelas 12 | Kategorikal | Jenis lembaga pendidikan kelas 12 |
| 7 | Jurusan saat SMA | Kategorikal | Commerce / Science / Arts |
| 8 | IPK | Numerik | Indeks Prestasi Kumulatif sarjana |
| 9 | Program studi sarjana | Kategorikal | Bidang studi (Sci&Tech, Comm&Mgmt, Others) |
| 10 | Pengalaman kerja sebelum lulus | Kategorikal | Yes / No |
| 11 | Nilai tes kemampuan kerja | Numerik | Skor employability test |
| 12 | Pendidikan pascasarjana | Kategorikal | Mkt&HR / Mkt&Fin |
| 13 | Nilai rata-rata pascasarjana | Numerik | Performa pascasarjana |
| 14 | Status kelulusan | Kategorikal | **Target** — Placed / Not Placed |
| 15 | Gaji | Numerik | Gaji yang diterima (cuma buat Placed) |

---

## 3. Metodologi

### 3.1 Tahapan Analisis
Analisis dilakuin ngikutin 9 tahapan Data Science:

1. **Menelaah Data** — Paham struktur, dimensi, dan karakteristik dataset
2. **Validasi Data** — Cek missing values, inkonsistensi kategori, dan outlier
3. **Menentukan Objek Data** — Definisiin target variable dan fitur input
4. **Membersihkan Data** — Handle missing values, standarisasi, dan encoding
5. **Mengkonstruksi Data** — Feature engineering dan seleksi fitur
6. **Membangun Skenario Model** — Pemilihan algoritma dan strategi evaluasi
7. **Membangun Model** — Implementasi model klasifikasi
8. **Evaluasi Hasil Pemodelan** — Ukur performa model
9. **Review & Interpretasi** — Analisis variabel penting dan implikasi kebijakan

### 3.2 Data Cleaning
- **Standarisasi Kategori:** Kolom `Jenis Kelamin` disamain dari "Male"/"Female" jadi "M"/"F"
- **Drop Kolom:** `ID` (ga prediktif) dan `Gaji` (bikin data leakage)
- **Imputasi Numerik:** Missing values diisi pake **median** (lebih tahan outlier)
- **Imputasi Kategorikal:** Missing values diisi pake **modus**
- **Label Encoding:** Variabel kategorikal di-encode jadi numerik

### 3.3 Feature Engineering
- Dibuat fitur baru `Rata_rata_Akademik` = rata-rata dari Nilai SMP, SMA, IPK, dan Nilai Pascasarjana
- Total 13 fitur input dipake buat pemodelan

### 3.4 Model yang Dipake
Tiga algoritma klasifikasi dipake buat bandingan:

1. **Logistic Regression** — Model linear yang interpretable, cocok buat klasifikasi biner
2. **Random Forest Classifier** — Ensemble method dari decision tree, bisa tangkap interaksi non-linear
3. **Gradient Boosting Classifier** — Ensemble method pake boosting, sequential learning

### 3.5 Strategi Evaluasi
- Train-test split: 80% training, 20% testing (stratified)
- Cross-validation 5-fold di data training
- Metrik: Accuracy, Precision, Recall, F1-Score, Confusion Matrix

---

## 4. Hasil dan Pembahasan

### 4.1 Eksplorasi Data
- Dataset punya 215 baris dengan campuran variabel numerik dan kategorikal
- Distribusi target relatif seimbang, ada sedikit dominasi kelas Placed
- Ketemu inkonsistensi di kolom Jenis Kelamin (M/Male/F/Female)
- Missing values ketemu di beberapa kolom numerik dan kategorikal
- Kolom Gaji cuma keisi buat mahasiswa yang Placed (bukan error, emang conditional)

### 4.2 Performa Model
Ketiga model dievaluasi dan dibandingin. Evaluasi nunjukin kalo ensemble methods (Random Forest dan Gradient Boosting) kasih performa yang kompetitif. Pemilihan model terbaik pake F1-Score sebagai metrik yang seimbang antara precision dan recall.

### 4.3 Variabel Paling Berpengaruh
Dari analisis feature importance dan koefisien Logistic Regression, variabel-variabel berikut jadi prediktor utama:

1. **Variabel Akademik** — IPK, Nilai SMA, Nilai Pascasarjana, dan Rata-rata Akademik konsisten di posisi atas
2. **Nilai Tes Kemampuan Kerja** — Nunjukin pengaruh signifikan, konfirmasi pentingnya kesiapan kerja praktis
3. **Pengalaman Kerja** — Kasih kontribusi positif ke placement
4. **Latar Belakang Pendidikan** — Jenis lembaga pendidikan juga berpengaruh

---

## 5. Implikasi Kebijakan Akademik

### 5.1 Peningkatan Standar Akademik
Performa akademik jadi prediktor terkuat. Institusi perlu fokus ningkatin kualitas pengajaran buat dorong capaian akademik mahasiswa yang lebih tinggi.

### 5.2 Program Kesiapan Kerja
Nilai tes kemampuan kerja berpengaruh signifikan. Perlu dikembangin program pelatihan employability, soft skills, dan simulasi tes kerja yang terintegrasi di kurikulum.

### 5.3 Program Magang dan Pengalaman Kerja
Pengalaman kerja sebelum lulus kasih kontribusi positif. Kerjasama industri buat program magang perlu diperluas.

### 5.4 Early Warning System
Model klasifikasi ini bisa diimplementasiin sebagai sistem deteksi dini buat identifikasi mahasiswa yang berisiko ga dapet placement, jadi intervensi bisa dilakuin lebih awal.

### 5.5 Pemerataan Kualitas Pendidikan
Pengaruh jenis lembaga pendidikan (Negeri/Swasta/Internasional) nunjukin adanya disparitas yang perlu diperhatiin.

---

## 6. Kesimpulan

1. Model klasifikasi berhasil dibangun buat prediksi status placement mahasiswa dengan performa yang oke
2. Faktor akademik (IPK, Nilai SMA, Nilai Pascasarjana) jadi prediktor terkuat
3. Kesiapan kerja (Nilai Tes Kemampuan Kerja) dan pengalaman kerja juga penting
4. Model ini bisa dipake sebagai dasar pengambilan keputusan berbasis data buat kebijakan akademik

---

## 7. Limitasi

1. Dataset relatif kecil (215 sampel), bisa ngaruh ke generalisasi model
2. Data bersifat cross-sectional, ga nangkap perubahan temporal
3. Ga semua faktor yang ngaruh ke placement ada di dataset (misal: kemampuan komunikasi, networking, kondisi pasar kerja)

---

**Dibuat oleh:** Allfiano Dwiyan Putra  
**NIM:** 207006516070
