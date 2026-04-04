# 🤖 SakuSelamat: On-Device Disaster Intelligence

SakuSelamat adalah mesin NLP (Natural Language Processing) di balik aplikasi PWA kesiapsiagaan bencana dengan filosofi **"Small Apps for Big Preparedness"**. Repositori ini menyimpan seluruh rangkaian proses pengembangan model, mulai dari pemrosesan dataset hingga optimasi arsitektur saraf.

---

## 🚀 Filosofi & Arsitektur
Kami percaya bahwa saat bencana terjadi, koneksi internet seringkali tidak stabil. Oleh karena itu, model ini dibangun dengan prinsip:

* **Ultra-Lightweight:** Arsitektur yang ramping untuk memastikan waktu pemuatan (loading) yang instan.
* **Privacy-First:** Seluruh proses inferensi dilakukan di sisi klien menggunakan **TensorFlow.js (TFJS)**. Tidak ada data percakapan yang dikirim ke server.
* **Zero Latency:** Respons instan bahkan dalam mode *offline* murni di dalam browser.

---

## 📂 Struktur Data & Intent
Model dilatih menggunakan dataset hibrida (Manual & Sintetis) yang dirancang untuk menangani situasi kritis dengan akurasi tinggi.

### Kategori Utama Model
| Intent | Deskripsi | Fokus Edukasi |
| :--- | :--- | :--- |
| **Bencana Alam** | Respon darurat untuk anomali alam. | Prosedur evakuasi Gempa & Banjir. |
| **Medis (P3K)** | Tindakan medis awal yang krusial. | Penanganan Pendarahan & Luka. |
| **Analisis Risiko** | Deteksi dini potensi bahaya. | Fitur `cek_risiko` mandiri. |
| **Small Talk** | Interaksi manusiawi dasar. | Sapaan & pengenalan bot. |

---

## 🛠️ Alur Kerja Teknis
1.  **Preprocessing:** Tokenisasi dan pembersihan teks bahasa Indonesia secara efisien.
2.  **Training:** Pelatihan model menggunakan framework TensorFlow/Keras.
3.  **Optimization:** Kuantisasi model untuk memperkecil ukuran file tanpa mengorbankan akurasi secara signifikan.
4.  **Deployment:** Konversi model ke format `.json` dan `.bin` untuk integrasi langsung dengan web browser melalui TFJS.

---

## 📋 Persyaratan Sistem
Karena model ini berjalan di sisi klien, pengguna hanya membutuhkan:
* Browser modern (Chrome, Edge, Safari, atau Firefox).
* Dukungan terhadap Service Workers (untuk fitur PWA/Offline).

---

> **Catatan Penting:** Model ini adalah alat bantu edukasi dan panduan awal. Dalam situasi darurat yang mengancam nyawa, selalu prioritaskan instruksi dari otoritas berwenang dan layanan darurat lokal.
