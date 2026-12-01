# Klasifikasi Penyakit Tanaman Cabai Berbasis Ekstraksi Fitur Warna, Bentuk, dan Tekstur dengan Algoritma Machine Learning

Repositori ini berisi kode eksperimen, metadata dataset, dan hasil evaluasi proyek **Ujian Akhir Semester (UAS) Pengolahan Citra Digital — Kelompok 02**, Program Studi Teknologi Informasi, Fakultas Teknik, Universitas Teuku Umar.

## Anggota Kelompok 02
1. **Siti Zuraida** (Corresponding Author)
2. **Maulida**
3. **Nur Majid**
4. **Eka Triwahyuni Br. Solin**
5. **Muhammad Abid Al Ghifari**

---

## Ringkasan Penelitian
Penelitian ini mengklasifikasikan citra daun tanaman cabai ke dalam tiga kelas (**`Anthracnose`**, **`Healthy`**, dan **`Veinal_Mottle_Virus`**) menggunakan pendekatan pengolahan citra digital dan algoritma *machine learning*.

* **Dataset:** 339 citra seimbang (113 citra per kelas, 0 duplikat) hasil kurasi dari *Chilli Plant Diseases Dataset* (Kaggle) dengan `random_state = 45`.
* **Preprocessing & Segmentasi:** *Resize* $256 \times 256$ piksel, *Gaussian Blur* ($5 \times 5$), CLAHE pada kanal Lightness (CIELAB), serta segmentasi Otsu pada kanal Saturasi (HSV) + operasi morfologi.
* **Ekstraksi Fitur (29 Fitur):** 18 fitur warna (momen warna RGB & HSV), 6 fitur bentuk (`regionprops`), dan 5 fitur tekstur (*Gray Level Co-occurrence Matrix* / GLCM).
* **Pemodelan & Evaluasi:** Pembagian data latih dan uji 80:20 (271 latih, 68 uji) secara *stratified*, dibungkus dalam `Pipeline` (`StandardScaler`) dengan 5-Fold Cross-Validation dan `GridSearchCV` pada empat algoritma: **kNN**, **SVM**, **Naive Bayes**, dan **Decision Tree**.

---

## Ringkasan Hasil Eksperimen (E1–E4)

| Eksperimen | Fokus Pengujian | CV F1-Macro (5-Fold) | Test F1-Macro | Temuan Utama |
| :--- | :--- | :---: | :---: | :--- |
| **E1** | Seleksi Model (kNN, SVM, NB, DT) | `0.9000 ± 0.0145` | `0.8952` | **SVM Tuned** (`C=100`, RBF) terbaik (Akurasi uji **89.71%**) |
| **E2** | Kelompok Fitur (Warna, Bentuk, Tekstur, Gabungan) | `0.9071 ± 0.0202` | `0.9259` | **Fitur Warna (18 fitur)** melampaui Gabungan (`0.8952`), Tekstur (`0.7707`), dan Bentuk (`0.5301`) |
| **E3** | Pengaruh Praproses CLAHE | `0.9227 ± 0.0174` | `0.9258` | **Tanpa CLAHE** cenderung lebih baik dibanding Dengan CLAHE (`0.8952`) |
| **E4** | Evaluasi Data Uji & Analisis Kesalahan | `0.9000 ± 0.0145` | `0.8952` | `Veinal_Mottle_Virus` recall **100%**; 5 dari 7 kesalahan terjadi antara `Healthy` dan `Anthracnose` |

---

## Struktur Repositori

```text
UAS_PCD_Kel02/
├── hasil/                        # Output ekstraksi fitur (fitur.csv) dan visualisasi grafik (E1–E4)
├── .gitignore                    # Mengecualikan folder data/ dan file sementara
├── metadata.csv                  # Daftar 339 citra final beserta label kelas
├── README.md                     # Dokumentasi proyek
├── UAS_PCD_Kel02_Artikel.pdf     # Naskah artikel ilmiah (Format JTI UTU)
└── UAS_PCD_Kel02_Notebook.ipynb  # Notebook eksperimen lengkap (Python)
```

> **Catatan:** Folder `data/` (339 citra mentah) tidak diunggah langsung ke repositori ini agar ukuran repositori tetap ringan. Seluruh citra final dapat diunduh melalui tautan Google Drive di bawah.

---

## Ketersediaan Data dan Kode
* **Sumber Dataset Publik (Kaggle):** [Chilli Plant Diseases Dataset](https://www.kaggle.com/datasets/ravindubandara3002/chilli-plant-diseases-dataset)
* **Dataset Final & `metadata.csv` (Google Drive):** [Akses Folder Google Drive](https://drive.google.com/drive/folders/1W20y6EjUGVAIFpyxnXFl3LK8i8Y-BQvh?usp=sharing)
* **Notebook Eksperimen (Google Colab):** [Buka di Google Colab](https://drive.google.com/file/d/1Ra5qsFOKQSOwRAI69sihIRc7Wd006IbU/view?usp=sharing)

---

## Cara Menjalankan Notebook
1. Unduh folder `data/` dari tautan Google Drive di atas dan letakkan di dalam direktori utama proyek (sejajar dengan `metadata.csv` dan `UAS_PCD_Kel02_Notebook.ipynb`).
2. Buka `UAS_PCD_Kel02_Notebook.ipynb` menggunakan **Google Colab** atau **Jupyter Notebook / VS Code**.
3. Pastikan pustaka Python berikut sudah terpasang: `opencv-python`, `scikit-image`, `scikit-learn`, `numpy`, `pandas`, `matplotlib`, dan `seaborn`.
4. Jalankan seluruh sel secara berurutan (*Run All*). Nilai `random_state = 45` digunakan secara konsisten untuk menjaga reprodusibilitas hasil.