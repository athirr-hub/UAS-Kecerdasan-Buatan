# Model Prediktif Keterlambatan Pengiriman Logistik dan Optimasi Rute Distribusi Berbasis Komparasi Random Forest dan Support Vector Machine dengan Uniform Cost Search

Proyek Final (UAS) Mata Kuliah **Kecerdasan Buatan**.

| Informasi | Detail |
| --- | --- |
| **Nama** | La Ode Muhammad Faathir Asshadiq |
| **NIM** | E1E125050 |
| **Kelas** | C |
| **Semester / SKS** | Semester III / 3 SKS |
| **Dosen Pengampu** | Rizal Adi Saputra, S.T., M.Kom. |

---

## Deskripsi Singkat Sistem
Sistem cerdas ini dirancang untuk memprediksi risiko keterlambatan pengiriman paket logistik dan menentukan rute distribusi paling efisien di Kota Kendari melalui integrasi dua pendekatan kecerdasan buatan:

1. **Prediksi Risiko Keterlambatan (*Machine Learning*):** Membandingkan algoritma **Random Forest** dan **Support Vector Machine (SVM RBF)** yang dilatih menggunakan 280 sampel *stratified* dari dataset *DataCo Smart Supply Chain* dan diuji pada 70 data pengiriman riil masyarakat di Kota Kendari.
2. **Optimasi Rute Distribusi (*Classical AI*):** Menggunakan algoritma **Uniform Cost Search (UCS)** pada jaringan 8 kecamatan di Kota Kendari. Probabilitas keterlambatan dari model ML terbaik digunakan sebagai penalti bobot biaya pada rumus `Biaya = Jarak (km) × (1 + α × Risiko × Faktor_Jalan)` untuk memilih rute dengan biaya kumulatif terendah.
3. **Antarmuka Interaktif:** Sistem dibungkus dalam aplikasi web berbasis **Gradio** agar dapat diuji coba secara langsung dengan berbagai skenario pengiriman.

---

## Struktur Repositori
* `E1E125050_La_Ode_Muhammad_Faathir_Asshadiq_UAS_KB.ipynb` — Notebook utama Google Colab berisi seluruh tahapan mulai dari inspeksi skema, pembersihan data, pelatihan & validasi silang model, evaluasi lintas-domain, algoritma UCS, hingga aplikasi Gradio.
* `data_latih_280.csv` — Sampel *stratified* 280 baris data latih dari dataset DataCo (80% dari total rasio 280:70) untuk menjaga reproduktibilitas hasil.
* `README.md` — Dokumentasi proyek, ringkasan hasil eksperimen, dan pernyataan penggunaan AI.

*(Catatan: File data uji lokal tidak disertakan dalam repositori publik ini guna menjaga privasi dan mematuhi prinsip pelindungan data responden sesuai UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi).*

---

## Sumber dan Lisensi Data
1. **Data Latih (Global):** *DataCo Smart Supply Chain for Big Data Analysis* (tersedia secara publik di [Kaggle](https://kaggle.com) untuk keperluan riset akademik). Dari 53 kolom asli, diseleksi 5 kolom irisan yang bebas dari kebocoran data (*data leakage*) dan atribut privasi.
2. **Data Uji (Lokal Kendari):** Dikumpulkan secara mandiri melalui kuesioner daring pengalaman pengiriman paket masyarakat di Kota Kendari pada Desember 2026 (70 data pengiriman riil).
3. **Data Jaringan Rute Kendari:** Jarak jalan raya antarpusat kecamatan di Kota Kendari (Kadia, Mandonga, Wua-Wua, Kambu, Poasia, Baruga, Kendari Barat, dan Abeli) diukur berdasarkan jarak riil pada Google Maps.

---

## Cara Menjalankan Proyek
1. Unduh file `.ipynb` dari repositori ini atau buka langsung melalui **Google Colab**.
2. Pastikan koneksi internet aktif karena sel ke-2 pada notebook akan otomatis mengunduh dataset yang diperlukan dari folder Google Drive proyek.
3. Jalankan seluruh sel secara berurutan dari atas ke bawah (**Runtime** → **Run all**).
4. Pada sel terakhir (Sel 17), klik tautan publik Gradio (`*.gradio.live`) yang muncul untuk mencoba simulasi prediksi keterlambatan dan rekomendasi rute secara interaktif.

---

## Ringkasan Hasil Utama & Keterbatasan

| Skenario Pengujian | Model / Pembanding | Akurasi | F1-Score | ROC-AUC | Keterangan |
| --- | --- | --- | --- | --- | --- |
| **Validasi Silang 5-Fold** (DataCo, n = 280) | **SVM (RBF)** | 0,686 | 0,666 | **0,720** | Terpilih (celah latih-validasi = 0,023) |
| **Validasi Silang 5-Fold** (DataCo, n = 280) | **Random Forest** | 0,686 | 0,666 | **0,709** | Fit seimbang (celah = 0,068) |
| **Data Uji Penuh** (Kendari, n = 70) | **SVM (RBF)** | 0,629 | 0,071 | **0,381** | Terpengaruh *domain shift* |
| **Data Uji Penuh** (Kendari, n = 70) | **Random Forest** | 0,571 | 0,167 | **0,373** | Terpengaruh *domain shift* |
| **Data Uji Penuh** (Kendari, n = 70) | *Baseline* (Tebak Tepat Waktu) | **0,743** | 0,000 | 0,500 | Pembanding mayoritas kelas |
| **Data Uji Bersih Audit** (Kendari, n = 43) | **Random Forest** | 0,581 | 0,250 | **0,507** | Meningkat setelah penyaringan anomali |

* **Keterbatasan (*Domain Shift*):** Penurunan metrik pada data uji lokal disebabkan oleh pergeseran karakteristik (*domain shift*) antara pola logistik ritel global DataCo dan pengiriman ekspedisi lokal di Indonesia, serta terbatasnya ukuran sampel uji.

---

## Pernyataan Penggunaan AI
Pengembangan proyek ini memanfaatkan bantuan asisten AI (**Google Gemini**) dalam penyusunan kerangka struktur kode Python, perbaikan sintaks visualisasi grafik (kurva ROC dan graf jaringan UCS), serta penyuntingan dokumentasi laporan dan `README.md`. Seluruh proses pengumpulan data, pengukuran jarak peta lokal, eksekusi ulang eksperimen di Google Colab, verifikasi kesesuaian angka keluaran kode dengan laporan, serta pemahaman alur kerja algoritma telah diperiksa dan divalidasi secara mandiri oleh penulis.

---

## Demo Aplikasi Interaktif (Gradio)
* *Tautan Aplikasi Langsung:* [Buka Simulasi Gradio](https://5cfa02003658336208.gradio.live)
* Catatan: Tautan publik Gradio dari Google Colab bersifat sementara (aktif selama sesi runtime berjalan). Jika tautan sudah kedaluwarsa, silakan jalankan ulang notebook pada Google Colab untuk menghasilkan tautan aktif yang baru.
