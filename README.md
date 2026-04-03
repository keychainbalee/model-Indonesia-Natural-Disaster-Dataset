# ⛑️ SakuSelamat NLP Model

Repositori ini berisi alur kerja *Machine Learning* dan *Natural Language Processing* (NLP) untuk **SakuSelamat**, sebuah aplikasi web berbasis PWA (*Progressive Web App*) untuk kesiapsiagaan bencana. 

Model ini dirancang dengan prinsip **"Small Apps for Big Preparedness"**, menghasilkan arsitektur AI yang sangat ringan sehingga dapat diekspor ke format TensorFlow.js (TFJS) dan dijalankan secara *offline* murni di sisi klien (*browser*).

---

## 📊 Dataset

Model ini dilatih menggunakan dua jenis sumber data utama:

1. **Dataset Intent Konversasional (Manual/Sintetis)**
   * Berisi pola pertanyaan (`patterns`) dan respons darurat (`responses`) terkait prosedur evakuasi dan P3K (Pertolongan Pertama Pada Kecelakaan).
   * **Kategori Intent:** `gempa`, `banjir`, `pendarahan`, `cek_risiko`, dan sapaan dasar.
2. **Indonesia Natural Disaster Dataset (Kaggle)**
   * Sumber: [BNPB Records](https://www.kaggle.com/datasets/maudiana/indonesia-natural-disaster-dataset-bnpb-records)
   * Digunakan untuk mengekstrak *Knowledge Base* historis bencana per wilayah (Kabupaten/Kota) sejak tahun 2021. Data diekstrak dan diringkas menjadi file JSON berukuran hitungan Kilobyte.

---

## 🧠 Arsitektur Model

Untuk menjaga ukuran model tetap minimalis (< 1 MB) agar ideal untuk aplikasi berbasis web, kami menggunakan arsitektur *Deep Learning* sederhana menggunakan **TensorFlow/Keras**:

- **Layer 1: Embedding** (`vocab_size=1000`, `output_dim=16`) - Mengonversi token kata menjadi vektor padat (*dense vectors*).
- **Layer 2: GlobalAveragePooling1D** - Meratakan (*flatten*) dimensi sekuensial.
- **Layer 3: Dense (Hidden Layer)** - 16 neuron dengan fungsi aktivasi `ReLU`.
- **Layer 4: Dense (Output Layer)** - Jumlah neuron menyesuaikan jumlah *intent*, menggunakan aktivasi `Softmax` untuk klasifikasi probabilitas.

---

## ⚙️ Cara Melatih Model (Training)

Seluruh proses *training* dilakukan di Google Colab.

1. Buka *notebook* Colab yang disediakan di repositori ini.
2. Pastikan file dataset historis `data_bnpb.csv` sudah diunggah ke *environment* Colab.
3. Instal dependensi TensorFlow.js:
   ```bash
   pip install tensorflowjs
