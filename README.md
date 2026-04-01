# Rangkuman Project Pijak in collaboration with IBM SkillsBuild

Repository ini berisi beberapa project pembelajaran machine learning dan deep learning, terutama untuk analisis sentimen, klasifikasi, clustering, dan deployment model menggunakan TensorFlow.js.

## Struktur Utama

1. `practice-deploy-model-machine-learning-with-tfjs`
2. `submission-analisis-sentimental-deep-learning`
3. `submission-membangun-proyek-machine-learning`

## 1) practice-deploy-model-machine-learning-with-tfjs

Fokus project ini adalah praktik deploy model machine learning ke web menggunakan TensorFlow.js.

### Isi penting

- `starter/index.html`: antarmuka web dasar untuk inferensi model.
- `starter/script.js`: logika JavaScript untuk memuat model dan melakukan prediksi di browser.
- `starter/tfjs_model/model.json` dan `starter/tfjs_model/group1-shard1of1.bin`: artefak model TensorFlow.js siap pakai.
- `starter/model.h5`: model Keras/TensorFlow sebelum konversi.
- `starter/word_index.json`: word index/token mapping untuk preprocessing teks.
- `starter/notebook.ipynb`: notebook eksperimen/training/konversi model.
- `starter/dataset-yield/sentiment labelled sentences/`: dataset label sentimen (Amazon, IMDb, Yelp).
- `list-solved-error.md`: catatan troubleshooting/error yang sudah diselesaikan.

### Tujuan

- Menjalankan model NLP sederhana langsung di browser.
- Memahami alur dari model `.h5` ke format TensorFlow.js.

## 2) submission-analisis-sentimental-deep-learning ⭐⭐⭐⭐⭐

Project submission deep learning untuk analisis sentimen ulasan aplikasi LinkedIn.

### Isi penting

- `Analisis_Sentimen_Ulasan_Aplikasi_LinkedIn.ipynb`: notebook utama analisis sentimen.
- `review_linkedin.csv`: dataset ulasan LinkedIn.
- `requirements.txt`: dependensi Python untuk menjalankan notebook.

### Tujuan

- Melakukan preprocessing teks, training model deep learning, dan evaluasi performa pada data ulasan.

## 3) submission-membangun-proyek-machine-learning ⭐⭐⭐⭐

Project submission akhir machine learning yang mencakup dua jalur: clustering dan klasifikasi.

### Isi penting

- `[Clustering]_Submission_Akhir_BMLP_Selly_Supriyatin.ipynb`: notebook untuk tugas clustering.
- `[Klasifikasi]_Submission_Akhir_BMLP_Selly_Supriyatin.ipynb`: notebook untuk tugas klasifikasi.
- `data_clustering.csv` dan `data_clustering_inverse.csv`: dataset hasil olah untuk proses clustering.
- `model_clustering.h5` dan `PCA_model_clustering.h5`: model/artefak terkait pipeline clustering.
- `decision_tree_model.h5`: model Decision Tree.
- `explore_random_forest_classification.h5`: model Random Forest hasil eksplorasi.
- `tuning_classification.h5`: model hasil tuning untuk klasifikasi.

### Tujuan

- Menyelesaikan end-to-end workflow machine learning untuk clustering dan klasifikasi.
- Membandingkan pendekatan model dasar vs model hasil tuning.

## Ringkasan Singkat

- **NLP Sentiment**: tersedia di project TFJS practice dan submission deep learning.
- **Deployment ke Web**: difokuskan pada project TensorFlow.js.
- **Tabular ML (Clustering + Classification)**: difokuskan pada submission proyek machine learning.

## Catatan

- Sebagian besar eksperimen/training dilakukan melalui notebook (`.ipynb`).
- Artefak model (`.h5`, `.json`, `.bin`) sudah tersimpan di repo untuk kebutuhan evaluasi atau demonstrasi.
