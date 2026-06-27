# Brain Tumor Classification using Random Forest

Proyek ini bertujuan untuk mengklasifikasikan citra MRI otak ke dalam dua kategori: **Tumor** dan **Non-Tumor**. Klasifikasi dilakukan menggunakan algoritma **Random Forest** berdasarkan fitur tekstur dan statistik yang diekstraksi dari citra.

## 📌 Gambaran Umum
Kanker otak merupakan penyakit yang krusial untuk dideteksi sedini mungkin. Proyek ini mendemonstrasikan alur kerja *machine learning* mulai dari pemrosesan data, standarisasi, pelatihan model, hingga evaluasi mendalam menggunakan metrik klasifikasi medis.

## 📊 Dataset link: https://drive.google.com/drive/folders/1VtZDBv0PDHLIkpaQGVgT7w6jLxk3924f?usp=sharing
Dataset yang digunakan berisi fitur-fitur yang diekstraksi dari citra MRI otak, meliputi:
- **Fitur Statistik**: Mean, Variance, Standard Deviation, Skewness, Kurtosis.
- **Fitur Tekstur (GLCM)**: Entropy, Contrast, Energy (ASM), Homogeneity, Dissimilarity, Correlation, Coarseness.
- **Target**: `Class` (0: Sehat, 1: Tumor).

## 🛠️ Teknologi yang Digunakan
- **Bahasa**: Python
- **Library Utama**:
  - `Scikit-Learn`: Untuk pemodelan Random Forest dan evaluasi.
  - `Pandas` & `Numpy`: Manipulasi data.
  - `Matplotlib` & `Seaborn`: Visualisasi data dan Confusion Matrix.
  - `StandardScaler`: Preprocessing data.

## 🚀 Alur Kerja Proyek
1. **Data Loading**: Mengimpor dataset dari Google Drive/lokal.
2. **Exploratory Data Analysis (EDA)**: Mengecek distribusi kelas dan statistik deskriptif.
3. **Data Preprocessing**: Melakukan fitur scaling menggunakan `StandardScaler` agar semua fitur tekstur memiliki skala yang seragam.
4. **Splitting Data**: Membagi data menjadi 80% Training dan 20% Testing dengan teknik *stratified sampling*.
5. **Modeling**: Melatih algoritma `RandomForestClassifier` dengan 100 decision trees.
6. **Evaluation**: Mengukur performa menggunakan Accuracy, Precision, Recall, dan Confusion Matrix.
7. **Feature Importance**: Menganalisis fitur mana yang paling berpengaruh dalam deteksi tumor.

## 📈 Hasil Evaluasi
Model mencapai performa yang sangat impresif pada data uji:
- **Accuracy**: Tinggi (>95%)
- **Precision (Kelas Tumor)**: Sangat baik, meminimalkan kesalahan diagnosis positif.
- **Recall (Kelas Tumor)**: Sangat tinggi, memastikan deteksi pasien sakit tetap maksimal.

### Confusion Matrix
Model berhasil membedakan kelas dengan kesalahan minimal, di mana fitur **Energy** dan **Entropy** menjadi indikator paling kuat dalam menentukan keberadaan tumor.

## 📂 Struktur Repositori
- `2318072MuhamadFiqriFirmansyahKlasifikasiCitraTumorMetodeRandomForest.ipynb`: File Jupyter Notebook/Colab dengan kode lengkap.
- `Brain Tumor.csv`: Dataset (atau tautan ke dataset).
- `README.md`: Penjelasan proyek.

## 📧 Kontak
Dibuat oleh Muhamad Fiqri Firmansyah - https://www.linkedin.com/in/muhamad-fiqri-firmansyah-3509612a6/
