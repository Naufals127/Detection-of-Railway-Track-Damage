# Detection-of-Railway-Track-Damage
Machine-Learning-Project
---
Judul Penelitian: Deteksi Kerusakan Rel Kereta Api Menggunakan Pendekatan Ensemble Transfer Learning (ResNet50 & EfficientNet-B0) dan Klasifikasi Machine Learning (SVM & Random Forest) Berbasis Soft Voting

Author: Sholikin & Naufal Shalih

Link Dataset: https://www.kaggle.com/datasets/salmaneunus/railway-track-fault-detection

---

## Gambaran Umum Proyek

Proyek ini mengklasifikasikan citra rel kereta api ke dalam dua kelas, yaitu rusak (defective) dan tidak rusak (non-defective). ResNet50 dan EfficientNet-B0 digunakan melalui pendekatan transfer learning, sedangkan SVM dan Random Forest mengklasifikasikan fitur hasil ekstraksi kedua arsitektur tersebut. Prediksi model kemudian digabungkan dengan Soft Voting Ensemble, yaitu merata-ratakan probabilitas tiap kelas. Dataset diperoleh dari Kaggle (salmaneunus).

## Alur Penelitian
1. Persiapan data: pengumpulan, eksplorasi, dan pra-pemrosesan dataset.
2. Pemodelan, pelatihan, dan evaluasi:
- ResNet50 (feature extraction dan fine-tuning)
- EfficientNet-B0 (feature extraction dan fine-tuning)
- SVM (fitur ResNet50 dan EfficientNet-B0)
- Random Forest (fitur ResNet50 dan EfficientNet-B0)
3. Interpretasi: visualisasi Grad-CAM dan analisis confidence.
4. Ensemble: penggabungan prediksi dengan Soft Voting.
5. Evaluasi akhir dan analisis hasil.

## Tujuan Penelitian
- Membangun sistem klasifikasi citra untuk mendeteksi kerusakan rel kereta api.
- Membandingkan kinerja ResNet50, EfficientNet-B0, SVM, dan Random Forest.
- Mengetahui pengaruh Soft Voting Ensemble terhadap kinerja deteksi.
- Menjelaskan dasar keputusan model deep learning melalui Grad-CAM.

## Struktur Repository
```text
├── data/                  # Dataset citra rel (atau tautan unduhan)
├── notebooks/             # Notebook eksplorasi, pelatihan, dan evaluasi         
├── results/               # Model terbaik (.pth dan .pkl)
└── README.md
```

## Lisensi

Proyek ini dikembangkan untuk tujuan pendidikan dan penelitian.
