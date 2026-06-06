# 🌊 Spaceborne Flood Impact Assessment & LULC Exposure Mapping in Aceh Tamiang: Integrated SAR & Optical GEE Pipeline

Ekosistem skrip **Google Earth Engine (GEE)** komprehensif untuk deteksi genangan banjir secara otomatis menggunakan citra radar **Sentinel-1 SAR** (pendekatan *Adaptive Otsu Thresholding* & *Canny Edge*) dan pemetaan paparan dampak terhadap tutupan lahan berbasis **Landsat 8 Machine Learning** di Kabupaten Aceh Tamiang (Kejadian Banjir: Akhir November 2025).

---

## 📌 1. Alur Arsitektur Sistem

Proyek ini mengintegrasikan data radar aktif bebas awan (*Sentinel-1 GRD*) untuk deliniasi air genangan ekstrem dan data optik (*Landsat 8 Tier 1 Level 2*) untuk klasifikasi aset permukaan bumi guna mengukur metrik kerugian spasial secara presisi.

```metasql
🧭 ALUR PIPELINE GEOSPASIAL BANJIR ACEH TAMIANG
├── 🟢 Pilar 1: Baseline Tutupan Lahan (Landsat 8)
│   ├── Cloud Masking (QA_PIXEL) & Scaling Factor
│   ├── Algoritma Random Forest (50 Trees) -> 6 Kelas Utama
│   └── Validasi Statistik: Confusion Matrix, Overall Accuracy, & Kappa
│
├── 🟠 Pilar 2: Ekstraksi Genangan Radar (Sentinel-1 SAR)
│   ├── Filter Polarisasi VV, Orbit Ascending, Mode IW
│   ├── Segmentasi Air Otomatis via Global Otsu Thresholding
│   ├── Optimasi Adaptif via Canny Edge Detector & Edge Buffering (300m)
│   └── Isolasi Baseline Water (Integrasi JRC GSW & S1 Kondisi Pra-Banjir)
│
└── 🔵 Pilar 3: Analisis Spasial & Exposure Intersection
    └── Ekstraksi Masking Spasial Luasan Banjir per Kelas Tutupan Lahan (Hektar)
```

---

## 🛠️ 2. Katalog Modul & Tautan Skrip GEE

Seluruh skrip di bawah ini siap dijalankan secara interaktif melalui Google Earth Engine Code Editor:

| Modul | Fokus Analisis | Deskripsi Teknikal & Parameter Utama | Akses Skrip |
| :---: | :--- | :--- | :---: |
| **Modul 1** | **Integrated Flood & LULC Intersection** | Menggabungkan model klasifikasi tutupan lahan **Random Forest (50 Trees)** dengan ekstraksi banjir adaptif. Berfungsi menghitung luas area terdampak per kelas dalam satuan Hektar (Ha) secara otomatis di panel Console. | [Buka Skrip Modul 1 🔗](https://code.earthengine.google.com/376345463bd41fa1decb27ae995f57ec) |
| **Modul 2** | **SAR Otsu & Adaptive Edge Pipeline** | Skrip khusus optimasi deteksi badan air menggunakan sensor radar Sentinel-1. Berfokus pada perbandingan performa grafik *Global Histogram* vs *Adaptive Edge Histogram* serta isolasi tepi air. | [Buka Skrip Modul 2 🔗](https://code.earthengine.google.com/0c1c7cfd00daca0d0802feeb5129ce9c) |

---

## 📐 3. Landasan Metodologi & Formulasi Spektral

### A. Klasifikasi Random Forest (Landsat 8)
Algoritma *supervised machine learning* berbasis pohon keputusan jamak digunakan untuk memetakan kondisi biofisik daratan ke dalam 6 kelas: *Hutan Homogen (0), Bangunan (1), Sawah (2), Sungai (3), Vegetasi (4), dan Lahan Terbuka (5)* menggunakan 7 saluran spektral utama (`SR_B1` hingga `SR_B7`).

### B. Segmentasi Air Otomatis (Otsu Thresholding)
Untuk memisahkan piksel air (pantulan balik rendah/gelap) dan non-air (pantulan balik tinggi/terang) pada polarisasi VV, algoritma memaksimalkan nilai *Between-Class Variance* ($BSS$) dari histogram citra secara matematis:

$$\sigma_B^2(t) = P_a(t)[M_a(t) - M]^2 + P_b(t)[M_b(t) - M]^2$$

Di mana $P$ adalah probabilitas kelas piksel, $M$ adalah nilai rata-rata (*mean*) kelompok piksel pada ambang batas $t$, dan $M$ global adalah rata-rata keseluruhan nilai piksel raster.

### C. Pembersihan Noise Genangan (Canny Edge & Edge Buffer)
Guna meminimalisir kesalahan deteksi genangan akibat *speckle noise* atau bayangan topografi, diimplementasikan algoritma *Canny Edge Detector* untuk mendeteksi batas tepi air linier awal, lalu diberikan pelebaran spasial (*Distance Transform Buffer*) sejauh 300 meter untuk mengisolasi area pencarian histogram lokal.

### D. Ekstraksi Banjir Murni (Flood Surface Isolation)
Luasan genangan banjir diperoleh dengan cara memotong luas badan air saat bencana (28 November 2025) dengan data *Baseline Water* (kondisi air normal historis JRC ditambah kondisi air pra-banjir tanggal 29 Oktober 2025):

$$\text{Flood Surface} = \text{Water}_{\text{current}} \cap \neg(\text{Baseline Water}_{\text{JRC} \cup \text{PreFlood}})$$

---

## 📊 4. Antarmuka Grafis & Hasil Analisis Console

Skrip ini dilengkapi dengan fitur visualisasi mutakhir pada panel peta GEE:
* 🗺️ **Multi-Layer Map Legend:** Panel legenda interaktif interwajah (`ui.Panel`) untuk representasi visual hasil klasifikasi 6 kelas tutupan lahan.
* 📈 **Interactive Backscatter Histograms:** Grafik *AreaChart* harian yang memetakan kurva nilai bimodal *backscatter* (dB) sekaligus garis penanda otomatis ambang batas klasifikasi (*Otsu Threshold Line*).
* 📋 **Automated Exposure Report:** Ekstraksi data otomatis dalam bentuk `FeatureCollection` di tab console, siap diekspor menjadi format CSV/Spreadsheet untuk keperluan pelaporan bencana.

---

## 🚀 5. Panduan Operasional Run Skrip

1. **Akses Editor GEE:** Pastikan Anda telah masuk menggunakan akun Google Earth Engine yang terautentikasi, kemudian buka salah satu tautan skrip di atas.
2. **Definisi Variabel AOI:** Pastikan variabel geometri area kajian (`aoi`) merujuk pada batas administrasi Kabupaten Aceh Tamiang (secara default sudah dipanggil melalui FAO GAUL 2015 Level 2 pada kode).
3. **Eksekusi Pipeline:** Klik tombol **Run** pada panel bagian atas Code Editor.
4. **Inspeksi Hasil:**
   * Amati sebaran genangan banjir berwarna **merah tua (firebrick)** pada peta.
   * Amati tab **Console** di panel sebelah kanan untuk melihat akurasi keseluruhan (*Overall Accuracy*), koefisien Kappa, serta tabel rinci luasan lahan sawah/bangunan yang terendam banjir dalam satuan Hektar.

---

## 👥 6. Kolaborasi & Sitasi Peneliti

Repository ini bersifat terbuka (*open-source*) untuk keperluan mitigasi bencana, riset akademis, dan validasi lapangan terkait manajemen bencana hidrometeorologi.

```text
Sitasi Rekomendasi:
[Nama Anda/Institusi], 2026. Analisis Genangan Banjir Adaptif Berbasis Sentinel-1 SAR dan Landsat-8 di Kabupaten Aceh Tamiang Menggunakan Google Earth Engine. Repositori GitHub.
```
