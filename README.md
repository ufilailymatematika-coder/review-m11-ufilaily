# review-m11-ufilaily
# Review Paper dan GitHub: Analisis Sentimen Teks Bahasa Indonesia dengan IndoNLU (IndoBERT)

**Nama:** Ufi Laily
**NPM:** 1052600050  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan
Analisis sentimen pada ulasan pelanggan, komentar media sosial, dan opini publik berbahasa Indonesia sangat penting untuk memahami kepuasan pengguna secara cepat. Namun, keterbatasan korpus latih standar serta banyaknya variasi gaya bahasa sehari-hari membuat model pemrosesan bahasa alami (*NLP*) sulit menangkap konteks kalimat bahasa Indonesia secara akurat jika hanya mengandalkan metode klasik berbasis frekuensi kata.

**Jenis data:** teks

## 2. Referensi
| | |
|---|---|
| **Judul paper** | IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding |
| **Penulis & tahun** | Bryan Wilie dkk. (2020) |
| **Jurnal / konferensi** | Proceedings of AACL-IJCNLP 2020, hlm. 843–857 |
| **DOI / link paper** | https://doi.org |
| **Repositori GitHub** | https://github.com/IndoNLP/indonlu |

## 3. Metode
Paper ini mengusulkan **IndoBERT**, yaitu model *Deep Learning* berbasis arsitektur **Transformer (BERT)** yang dilatih awal (*pretrained*) menggunakan korpus besar teks berbahasa Indonesia bernama **Indo4B** (sekitar 4 miliar kata atau lebih dari 20 GB teks). Untuk tugas analisis sentimen (SmSA), model IndoBERT dilakukan proses *fine-tuning* untuk mengklasifikasikan teks ke dalam tiga label sentimen (positif, netral, negatif) berdasarkan pemahaman konteks dua arah dalam kalimat.

## 4. Alur Proses
1. **Data:** Menggunakan dataset *Smartphone Sentiment Analysis* (SmSA) dari kumpulan 12 tugas IndoNLU yang berisi ribuan ulasan dan komentar berbahasa Indonesia yang sudah dibagi menjadi data latih (*train*), validasi (*valid*), dan uji (*test*).
2. **Pra-pemrosesan:** Teks mentah dipecah menjadi token sub-kata (*subword tokenization*) menggunakan *tokenizer* khusus IndoBERT dan diubah menjadi urutan ID numerik beserta *attention mask*.
3. **Pemodelan:**  Bobot model *pretrained* `indobert-base` dimuat, lalu ditambahkan lapisan klasifikasi di bagian akhir dan dilatih ulang (*fine-tuning*) pada data latih sentimen.
4. **Evaluasi:** Performa model diukur pada data validasi dan uji menggunakan metrik **F1-Score** dan **Akurasi**, di mana arsitektur IndoBERT mengungguli model pembanding seperti FastText maupun BiLSTM.

## 5. Kelebihan
- Menyediakan model bahasa *pretrained* IndoBERT dan IndoBERT-lite yang sudah dilatih pada kosakata bahasa Indonesia berskala besar sehingga tidak perlu melatih dari nol.
- Menyediakan 12 dataset standar terbuka beserta *starter code* lengkap sehingga mudah direproduksi untuk riset maupun pengembangan aplikasi.
- Mampu memahami konteks kalimat dan bahasa percakapan sehari-hari jauh lebih baik dibanding pendekatan *bag-of-words*

## 6. Keterbatasan
- Model berukuran besar (seperti `indobert-large` dengan 335,2 juta parameter) membutuhkan memori GPU yang tinggi dan waktu komputasi lebih lama saat pelatihan.
- Label pada data uji (*test set*) di repositori sengaja disembunyikan untuk keperluan papan peringkat (*leaderboard* CodaLab), sehingga evaluasi mandiri perlu memakai data validasi atau membagi ulang data latih.

## 7. Insight
Pemanfaatan model *pretrained* seperti IndoBERT memangkas kebutuhan data latih berlabel dalam jumlah raksasa karena model sudah memahami struktur bahasa Indonesia sejak awal. Untuk penerapan *mini project* dengan keterbatasan komputasi, varian ringan seperti `indobert-lite-base` menjadi pilihan yang lebih efisien dibanding versi *large* tanpa mengorbankan akurasi secara drastis.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** Notebook contoh *fine-tuning* klasifikasi urutan (*Sequence Classification*) IndoBERT dari folder `examples` pada repositori [IndoNLP/indonlu](https://github.com/IndoNLP/indonlu) di Google Colab.

<img width="952" height="470" alt="image" src="https://github.com/user-attachments/assets/233363e9-70ee-4192-b398-35928baacc02" />

<img width="958" height="418" alt="image" src="https://github.com/user-attachments/assets/bc825d64-c7d7-4918-9315-900accec10e6" />


## 9. Sumber
1. Wilie, B., dkk. (2020). IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding. *Proceedings of AACL-IJCNLP 2020*, 843–857. https://doi.org
2. Repositori GitHub IndoNLU: https://github.com/IndoNLP/indonlu
