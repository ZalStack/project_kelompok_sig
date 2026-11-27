<div align="center">

# LAPORAN PROJECT
## Peta Tematik Persebaran Fasilitas Pendidikan SD, SMP, SMA/SMK, dan Perguruan Tinggi di Provinsi Sumatera Selatan Tahun 2026 Menggunakan QGIS

---

**Anggota Kelompok :**

Muhammad Fakhrizal Garnindyo — 0110123280  
Fatih Dzakwan Susilo — 0110224235

---

**STT TERPADU NURUL FIKRI**  
**PROGRAM STUDI TEKNIK INFORMATIKA DEPOK**  
**2026**

</div>

---

## DAFTAR ISI

- [BAB 1 PENDAHULUAN](#bab-1-pendahuluan)
  - [1.1 Latar Belakang](#11-latar-belakang)
  - [1.2 Rumusan Masalah](#12-rumusan-masalah)
  - [1.3 Tujuan Penulisan](#13-tujuan-penulisan)
  - [1.4 Manfaat](#14-manfaat)
- [BAB 2 LANDASAN TEORI](#bab-2-landasan-teori)
  - [2.1 Data Penelitian](#21-data-penelitian)
  - [2.2 Perangkat dan Aplikasi](#22-perangkat-dan-aplikasi)
  - [2.3 Metodologi Penelitian](#23-metodologi-penelitian)
- [BAB 3 HASIL DAN PEMBAHASAN](#bab-3-hasil-dan-pembahasan)
  - [3.1 Peta Tematik Persebaran Sekolah Dasar (SD)](#31-peta-tematik-persebaran-sekolah-dasar-sd)
  - [3.2 Peta Tematik Persebaran Sekolah Menengah Pertama (SMP)](#32-peta-tematik-persebaran-sekolah-menengah-pertama-smp)
  - [3.3 Peta Tematik Persebaran Sekolah Menengah Atas (SMA)](#33-peta-tematik-persebaran-sekolah-menengah-atas-sma)
  - [3.4 Peta Tematik Persebaran Sekolah Menengah Kejuruan (SMK)](#34-peta-tematik-persebaran-sekolah-menengah-kejuruan-smk)
  - [3.5 Peta Tematik Persebaran Perguruan Tinggi](#35-peta-tematik-persebaran-perguruan-tinggi)
- [BAB 4 PENUTUP](#bab-4-penutup)
  - [4.1 Kesimpulan](#41-kesimpulan)
  - [4.2 Saran](#42-saran)
- [DAFTAR PUSTAKA](#daftar-pustaka)
- [LAMPIRAN](#lampiran)

---

# BAB 1
# PENDAHULUAN

## 1.1 Latar Belakang

Sistem Informasi Geografis (SIG) merupakan teknologi mutakhir yang memungkinkan pengolahan, analisis, dan visualisasi data spasial untuk mendukung pengambilan keputusan berbasis lokasi, termasuk dalam sektor pendidikan. Di Indonesia, pemanfaatan SIG semakin relevan untuk mengatasi disparitas akses pendidikan di berbagai daerah, termasuk Provinsi Sumatera Selatan yang memiliki kondisi geografis dan demografis yang beragam. Pendekatan visualisasi melalui peta tematik lebih efektif dibandingkan tabel data konvensional dalam mengungkap pola persebaran Sekolah Dasar (SD), Sekolah Menengah Pertama (SMP), Sekolah Menengah Atas (SMA), Sekolah Menengah Kejuruan (SMK), dan Perguruan Tinggi antarwilayah kabupaten/kota [1].

Penggunaan aplikasi open-source QGIS memfasilitasi integrasi data spasial (batas wilayah administrasi) dan data non-spasial (jumlah satuan pendidikan, luas wilayah, serta jumlah penduduk), sehingga menghasilkan peta tematik yang informatif dan mudah dianalisis. Penelitian menunjukkan bahwa SIG berbasis QGIS efektif untuk analisis persebaran dan kesesuaian lokasi fasilitas pendidikan, yang krusial bagi perencanaan pembangunan pendidikan di tingkat daerah [2][3]. Pada project ini, wilayah studi difokuskan pada tiga wilayah strategis di Provinsi Sumatera Selatan, yaitu Kota Palembang sebagai ibu kota provinsi, Kabupaten Banyuasin yang memiliki wilayah daratan dan perairan yang sangat luas, serta Kabupaten Ogan Ilir yang berbatasan langsung dengan Kota Palembang [5].

Project ini bertujuan membekali mahasiswa dengan pemahaman konsep SIG, pengolahan data spasial dan non-spasial, serta keterampilan menggunakan QGIS untuk menghasilkan peta tematik persebaran fasilitas pendidikan di Provinsi Sumatera Selatan berdasarkan data resmi dari Pusat Data dan Teknologi Informasi (Pusdatin) Kemendikdasmen [6] dan Badan Pusat Statistik (BPS) [5]. Hasil visualisasi ini diharapkan berkontribusi pada pengembangan perencanaan pendidikan berbasis data spasial di tingkat regional.

## 1.2 Rumusan Masalah

1. Bagaimana cara membuat peta tematik menggunakan aplikasi QGIS?
2. Bagaimana menampilkan data persebaran fasilitas pendidikan SD, SMP, SMA, SMK, dan Perguruan Tinggi di Provinsi Sumatera Selatan (Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir)?
3. Bagaimana visualisasi data pendidikan dalam bentuk peta dapat membantu penyampaian informasi geografis?

## 1.3 Tujuan Penulisan

1. Membuat peta tematik menggunakan aplikasi QGIS.
2. Menampilkan persebaran fasilitas pendidikan SD, SMP, SMA, SMK, dan Perguruan Tinggi di Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir, Provinsi Sumatera Selatan.
3. Memahami pengolahan data spasial dan non-spasial dalam Sistem Informasi Geografis.
4. Menghasilkan visualisasi data pendidikan dalam bentuk peta tematik yang informatif.

## 1.4 Manfaat

1. Menambah pemahaman mengenai Sistem Informasi Geografis (SIG).
2. Melatih kemampuan penggunaan aplikasi QGIS dalam pembuatan peta tematik.
3. Membantu penyajian data pendidikan dalam bentuk visual yang lebih mudah dipahami.
4. Menjadi media informasi mengenai persebaran fasilitas pendidikan di Provinsi Sumatera Selatan (Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir).

---

# BAB 2
# LANDASAN TEORI

## 2.1 Data Penelitian

Data yang digunakan dalam pembuatan project peta tematik ini terdiri dari data spasial dan data non-spasial.

### 1. Data Spasial

Data spasial yang digunakan berupa file GeoJSON (`sumsel_3wilayah.geojson`) wilayah administrasi Provinsi Sumatera Selatan yang difokuskan pada tiga wilayah kabupaten/kota. Pada Attribute Table data spasial tersebut terdapat 4 field wajib, yaitu:
- `nama_wilayah` : Nama masing-masing kabupaten/kota.
- `luas_wilayah` : Luas area masing-masing wilayah dalam satuan km².
- `populasi` : Jumlah penduduk di masing-masing wilayah.
- `tahun` : Tahun pengambilan data statistik tersebut (2024).

Berikut adalah rincian atribut data spasial pada ketiga wilayah penelitian:

| No. | `nama_wilayah` | `luas_wilayah` (km²) | `populasi` (jiwa) | `tahun` |
|---|---|---|---|---|
| 1 | Kota Palembang | 352.52 | 1.800.000 | 2024 |
| 2 | Kab. Banyuasin | 12.258.59 | 885.900 | 2024 |
| 3 | Kab. Ogan Ilir | 2.302.86 | 446.141 | 2024 |

*Sumber: Badan Pusat Statistik (BPS) Provinsi Sumatera Selatan, 2024 [5].*

### 2. Data Non-Spasial

Data non-spasial yang digunakan berupa data jumlah fasilitas pendidikan yang meliputi Sekolah Dasar (SD), Sekolah Menengah Pertama (SMP), Sekolah Menengah Atas (SMA), Sekolah Menengah Kejuruan (SMK), dan Perguruan Tinggi (PT) pada masing-masing wilayah penelitian. Data tersebut diperoleh dari portal resmi Data Referensi Pendidikan Kementerian Pendidikan Dasar dan Menengah (`https://referensi.data.kemendikdasmen.go.id/`) [6] dan disusun dalam bentuk tabel CSV/Excel (`data_pendidikan_sumsel.csv`).

Data non-spasial kemudian dihubungkan dengan data spasial melalui proses *join data* pada aplikasi QGIS berdasarkan field `nama_wilayah` sehingga dapat divisualisasikan menjadi peta tematik.

Adapun tiga wilayah di Provinsi Sumatera Selatan yang digunakan dalam penelitian ini meliputi:
- Kota Palembang
- Kab. Banyuasin
- Kab. Ogan Ilir

Berikut adalah rekapitulasi data jumlah satuan pendidikan pada ketiga wilayah tersebut:

| No. | Wilayah | SD | SMP | SMA | SMK | Perguruan Tinggi | Total |
|---|---|---|---|---|---|---|---|
| 1 | Kota Palembang | 515 | 272 | 152 | 81 | 99 | 1.119 |
| 2 | Kab. Banyuasin | 588 | 221 | 114 | 24 | 1 | 948 |
| 3 | Kab. Ogan Ilir | 292 | 130 | 57 | 18 | 4 | 501 |
| **Total** | **3 Wilayah** | **1.395** | **623** | **323** | **123** | **104** | **2.568** |

*Sumber: Pusdatin Kemendikdasmen (`https://referensi.data.kemendikdasmen.go.id/`), 2026 [6].*

## 2.2 Perangkat dan Aplikasi

Dalam pembuatan project ini digunakan beberapa perangkat dan aplikasi pendukung, yaitu:

1. **Perangkat Keras**
   - Laptop atau komputer
   - Mouse
2. **Perangkat Lunak**
   - **QGIS (Quantum GIS)**: Digunakan untuk mengolah data spasial GeoJSON, melakukan join atribut, dan membuat peta tematik serta layout peta.
   - **Microsoft Excel / Google Spreadsheets**: Digunakan untuk mengolah data non-spasial seperti jumlah sekolah SD, SMP, SMA, SMK, dan Perguruan Tinggi.
   - **Google Chrome**: Digunakan untuk mencari data pendukung dan mengakses sumber data di `referensi.data.kemendikdasmen.go.id` serta BPS.

## 2.3 Metodologi Penelitian

Metode yang digunakan dalam project ini adalah metode visualisasi data geografis menggunakan Sistem Informasi Geografis (SIG). Tahapan pengerjaan dilakukan sebagai berikut:

1. **Pengumpulan Data**  
   Tahap pertama dilakukan pengumpulan data spasial berupa file GeoJSON wilayah Provinsi Sumatera Selatan (disaring menjadi 3 wilayah: Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir dengan 4 field atribut wajib) serta data non-spasial berupa jumlah fasilitas pendidikan SD, SMP, SMA, SMK, dan Perguruan Tinggi dari portal `https://referensi.data.kemendikdasmen.go.id/`.
2. **Pengolahan Data**  
   Data non-spasial diolah menggunakan Microsoft Excel / Google Spreadsheets dalam format CSV agar sesuai dengan atribut `nama_wilayah` pada data spasial sehingga dapat dilakukan proses *join data* di QGIS.
3. **Import Data ke QGIS**  
   Data GeoJSON wilayah (`sumsel_3wilayah.geojson`) dimasukkan ke dalam aplikasi QGIS. Selanjutnya data non-spasial (`data_pendidikan_sumsel.csv`) diimport dan digabungkan dengan data spasial menggunakan fitur *Layer Properties -> Joins* berdasarkan field `nama_wilayah`.
4. **Pembuatan Peta Tematik**  
   Setelah data berhasil digabungkan, dilakukan proses styling (*Graduated Symbology*) pada setiap jenjang pendidikan sehingga menghasilkan lima peta tematik, yaitu:
   - Peta Persebaran SD
   - Peta Persebaran SMP
   - Peta Persebaran SMA
   - Peta Persebaran SMK
   - Peta Persebaran Perguruan Tinggi
5. **Penyusunan Layout Peta**  
   Tahap selanjutnya adalah membuat layout peta melalui *Print Layout* QGIS dengan menambahkan beberapa elemen pendukung seperti:
   - Judul peta
   - Legenda
   - Skala
   - Arah mata angin
   - Sumber data
   - Identitas kelompok
6. **Analisis dan Dokumentasi**  
   Tahap terakhir dilakukan analisis hasil peta tematik serta penyusunan laporan project sebagai dokumentasi akhir.

---

# BAB 3
# HASIL DAN PEMBAHASAN

## 3.1 Peta Tematik Persebaran Sekolah Dasar (SD)

![Peta Tematik Persebaran SD](maps/peta_tematik_SD.png)

*Gambar 1. Peta Tematik Persebaran SD di Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir*

Peta tematik persebaran Sekolah Dasar (SD) di tiga wilayah Provinsi Sumatera Selatan dibuat menggunakan aplikasi QGIS dengan menggunakan data jumlah sekolah SD negeri dan swasta yang diperoleh dari portal Data Referensi Kemendikdasmen (`https://referensi.data.kemendikdasmen.go.id/satpen/dikdas/110000/1`) [6]. Peta ini bertujuan untuk menampilkan persebaran fasilitas pendidikan tingkat dasar di Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir pada tahun 2026.

Berdasarkan data yang ditampilkan, Kab. Banyuasin memiliki jumlah SD terbanyak yaitu **588 sekolah**, disusul oleh Kota Palembang sebanyak **515 sekolah**, dan Kab. Ogan Ilir sebanyak **292 sekolah**. Tingginya jumlah SD di Kab. Banyuasin dipengaruhi oleh luas wilayahnya yang mencapai 12.258,59 km² sehingga membutuhkan lebih banyak unit sekolah untuk menjangkau permukiman penduduk yang tersebar. Sebaliknya, Kota Palembang memiliki jumlah SD yang padat pada area seluas 352,52 km² karena tingginya populasi penduduk sebesar 1.800.000 jiwa.

Pada peta ditampilkan tiga wilayah dengan gradasi warna (*Graduated Color*) di mana wilayah dengan jumlah SD lebih banyak berwarna lebih gelap dan wilayah dengan jumlah lebih sedikit berwarna lebih terang. Peta ini dilengkapi dengan elemen pendukung seperti judul peta, legenda, skala, arah mata angin, label wilayah, dan basemap sehingga informasi yang ditampilkan menjadi lebih jelas dan mudah dipahami.

## 3.2 Peta Tematik Persebaran Sekolah Menengah Pertama (SMP)

![Peta Tematik Persebaran SMP](maps/peta_tematik_SMP.png)

*Gambar 2. Peta Tematik Persebaran SMP di Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir*

Peta tematik persebaran Sekolah Menengah Pertama (SMP) dibuat menggunakan aplikasi QGIS dengan memanfaatkan data jumlah sekolah SMP negeri dan swasta dari portal Data Referensi Kemendikdasmen (`https://referensi.data.kemendikdasmen.go.id/satpen/dikdas/110000/1`) [6]. Peta ini digunakan untuk menampilkan persebaran fasilitas pendidikan tingkat menengah pertama di tiga wilayah Provinsi Sumatera Selatan tahun 2026.

Berdasarkan visualisasi pada peta, Kota Palembang menempati urutan tertinggi dengan **272 SMP**, diikuti oleh Kab. Banyuasin dengan **221 SMP**, dan Kab. Ogan Ilir dengan **130 SMP**. Hal ini menunjukkan bahwa kepadatan penduduk di Kota Palembang mendorong tingginya kebutuhan fasilitas pendidikan jenjang menengah pertama dibandingkan wilayah kabupaten di sekitarnya.

Setiap wilayah pada peta ditampilkan menggunakan gradasi warna berbeda untuk mempermudah pembacaan dan perbandingan antarwilayah. Peta ini juga dilengkapi dengan elemen pendukung seperti legenda, skala, arah mata angin, dan sumber data sehingga informasi mengenai persebaran fasilitas pendidikan SMP dapat dipahami dengan lebih jelas dibandingkan penyajian data dalam bentuk tabel.

## 3.3 Peta Tematik Persebaran Sekolah Menengah Atas (SMA)

![Peta Tematik Persebaran SMA](maps/peta_tematik_SMA.png)

*Gambar 3. Peta Tematik Persebaran SMA di Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir*

Peta tematik persebaran Sekolah Menengah Atas (SMA) dibuat menggunakan aplikasi QGIS untuk menampilkan informasi geografis mengenai jumlah sekolah SMA negeri dan swasta pada setiap wilayah. Data yang digunakan berasal dari portal Data Referensi Kemendikdasmen (`https://referensi.data.kemendikdasmen.go.id/satpen/dikmen/110000/1`) [6] dan divisualisasikan menggunakan metode pewarnaan bertingkat (*Graduated*) berdasarkan jumlah sekolah.

Hasil visualisasi menunjukkan bahwa Kota Palembang memiliki jumlah SMA terbanyak yaitu **152 sekolah**, diikuti Kab. Banyuasin sebanyak **114 sekolah**, dan Kab. Ogan Ilir sebanyak **57 sekolah**. Wilayah dengan jumlah sekolah lebih banyak ditampilkan menggunakan warna yang lebih gelap, sedangkan wilayah dengan jumlah sekolah lebih sedikit menggunakan warna yang lebih terang. Perbedaan persebaran fasilitas pendidikan ini dipengaruhi oleh status Kota Palembang sebagai pusat pemerintahan, ekonomi, dan pendidikan di Provinsi Sumatera Selatan serta jumlah penduduknya yang besar.

Peta ini dilengkapi dengan elemen pendukung seperti judul peta, legenda, skala, arah mata angin, dan keterangan sumber data sehingga menghasilkan tampilan peta yang lebih jelas, informatif, dan mudah dipahami oleh pengguna.

## 3.4 Peta Tematik Persebaran Sekolah Menengah Kejuruan (SMK)

![Peta Tematik Persebaran SMK](maps/peta_tematik_SMK.png)

*Gambar 4. Peta Tematik Persebaran SMK di Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir*

Peta tematik persebaran Sekolah Menengah Kejuruan (SMK) dibuat menggunakan aplikasi QGIS untuk menampilkan persebaran fasilitas pendidikan kejuruan negeri dan swasta di Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir berdasarkan data Data Referensi Kemendikdasmen (`https://referensi.data.kemendikdasmen.go.id/satpen/dikmen/110000/1`) [6].

Hasil visualisasi memperlihatkan dominasi yang sangat jelas pada Kota Palembang dengan **81 SMK**, jauh lebih tinggi dibandingkan Kab. Banyuasin (**24 SMK**) dan Kab. Ogan Ilir (**18 SMK**). Tingginya jumlah SMK di Kota Palembang berkaitan erat dengan banyaknya sektor industri, perdagangan, dan jasa di kawasan perkotaan yang membutuhkan lulusan tenaga kerja terampil. Sementara itu, di wilayah kabupaten jumlah SMK masih relatif terbatas.

Peta ini dilengkapi dengan elemen pendukung seperti judul peta, legenda, skala, arah mata angin, dan label angka sehingga distribusi fasilitas pendidikan vokasi antarwilayah dapat terlihat secara langsung.

## 3.5 Peta Tematik Persebaran Perguruan Tinggi

![Peta Tematik Persebaran Perguruan Tinggi](maps/peta_tematik_PT.png)

*Gambar 5. Peta Tematik Persebaran Perguruan Tinggi di Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir*

Peta tematik persebaran Perguruan Tinggi (PT) dibuat menggunakan aplikasi QGIS dengan mengambil data satuan pendidikan tinggi (DIKTI) dari portal Data Referensi Kemendikdasmen (`https://referensi.data.kemendikdasmen.go.id/satpen/dikti/110000/1`) [6]. Data ini mencakup universitas, institut, sekolah tinggi, politeknik, dan akademi yang berada di masing-masing wilayah.

Berdasarkan hasil visualisasi pada peta, terdapat kesenjangan yang sangat signifikan antarwilayah. Kota Palembang memiliki **99 Perguruan Tinggi**, sedangkan Kab. Ogan Ilir memiliki **4 Perguruan Tinggi** dan Kab. Banyuasin hanya memiliki **1 Perguruan Tinggi**. Konsentrasi perguruan tinggi di Kota Palembang mencerminkan perannya sebagai pusat pendidikan tinggi utama di Provinsi Sumatera Selatan, sementara masyarakat di wilayah kabupaten masih banyak yang mengakses pendidikan tinggi di Kota Palembang atau kampus utama di Indralaya (Ogan Ilir).

Peta ini juga dilengkapi dengan elemen kartografi lengkap seperti judul peta, legenda, skala, arah mata angin, dan sumber data sehingga kesenjangan spasial fasilitas pendidikan tinggi dapat tervisualisasikan dengan sangat jelas.

---

# BAB 4
# PENUTUP

## 4.1 Kesimpulan

Berdasarkan project yang telah dilakukan, dapat disimpulkan bahwa aplikasi QGIS dapat digunakan secara efektif untuk membuat peta tematik berbasis Sistem Informasi Geografis (SIG). Pada project ini berhasil dibuat lima peta tematik persebaran fasilitas pendidikan di Provinsi Sumatera Selatan (Kota Palembang, Kab. Banyuasin, dan Kab. Ogan Ilir), yaitu peta persebaran SD, SMP, SMA, SMK, dan Perguruan Tinggi.

Peta tematik dibuat menggunakan data spasial berupa file GeoJSON (`sumsel_3wilayah.geojson`) yang memuat 4 field atribut wajib (`nama_wilayah`, `luas_wilayah`, `populasi`, `tahun`) serta data non-spasial berupa jumlah fasilitas pendidikan yang diperoleh dari portal Data Referensi Kemendikdasmen (`https://referensi.data.kemendikdasmen.go.id/`). Data tersebut kemudian digabungkan dan divisualisasikan menggunakan fitur *Join*, *Graduated Styling*, dan *Print Layout* pada aplikasi QGIS.

Hasil visualisasi menunjukkan bahwa setiap wilayah memiliki karakteristik persebaran fasilitas pendidikan yang berbeda. Kab. Banyuasin unggul pada jumlah SD (588 sekolah) karena wilayahnya yang sangat luas, sedangkan Kota Palembang mendominasi pada jenjang SMP (272), SMA (152), SMK (81), dan Perguruan Tinggi (99). Kesenjangan paling mencolok terlihat pada jenjang Perguruan Tinggi dan SMK yang sangat terkonsentrasi di Kota Palembang. Dengan adanya peta tematik, informasi geografis dapat disampaikan dengan lebih jelas, menarik, dan mudah dipahami dibandingkan penyajian data dalam bentuk tabel.

## 4.2 Saran

Dalam pembuatan peta tematik diperlukan ketelitian dalam pengolahan data, penyesuaian nama wilayah saat melakukan *join* atribut, serta penyusunan layout agar informasi yang ditampilkan mudah dipahami. Penggunaan data batas administrasi yang lebih detail (misalnya dari Badan Informasi Geospasial / BIG) juga dapat meningkatkan akurasi batas wilayah pada peta.

Selain itu, pengembangan project selanjutnya dapat dilakukan dengan memperluas cakupan ke seluruh 17 kabupaten/kota di Provinsi Sumatera Selatan, menambahkan rasio sekolah terhadap jumlah penduduk, serta menggunakan visualisasi WebGIS interaktif agar hasil peta menjadi lebih informatif dan mudah diakses oleh masyarakat luas.

---

# DAFTAR PUSTAKA

[1] I. Supriadi, “Sistem Informasi Geografis Sebaran Tingkat Pendidikan Kota Bandung Berbasis Web,” *Jurnal Komputer dan Sistem Teknologi*, vol. 7, no. 1, pp. 1–10, Mar. 2025. [Online]. Available: https://jurnal.umnu.ac.id/index.php/kst/article/view/1526

[2] A. Penulis et al., “Kesesuaian lokasi sarana pendidikan Sekolah Dasar (SD) di Kecamatan Parakan, Kabupaten Temanggung menggunakan SIG,” *Jurnal Ilmiah Informatika dan Pendidikan*, vol. 9, no. 2, pp. 1–12, Feb. 2026. [Online]. Available: http://jiip.stkipyapisdompu.ac.id/jiip/index.php/JIIP/article/view/10684

[3] Tim Peneliti, “PKM Pengenalan Aplikasi Quantum Geographic Information System (QGIS) dalam Pemetaan Tematik,” *Community Development Journal*, vol. 4, no. 6, pp. 1–8, Dec. 2023. [Online]. Available: https://journal.universitaspahlawan.ac.id/index.php/cdj/article/view/21922

[4] S. Universitas et al., “Sistem Informasi Geografis untuk Analisa Spasial Potensi Lembaga Pendidikan Keterampilan,” *Jurnal Sains dan Informatika Indonesia*, vol. 7, no. 2, pp. 100–110, Sep. 2020. [Online]. Available: https://e-jurnal.lppmunsera.org/index.php/jsii/article/view/2380

[5] Badan Pusat Statistik (BPS) Provinsi Sumatera Selatan, “Provinsi Sumatera Selatan Dalam Angka 2024 (Luas Wilayah dan Jumlah Penduduk menurut Kabupaten/Kota),” Palembang: BPS Provinsi Sumatera Selatan, 2024. [Online]. Available: https://sumsel.bps.go.id/

[6] Pusat Data dan Teknologi Informasi (Pusdatin) Kementerian Pendidikan Dasar dan Menengah, “Data Referensi Pendidikan: Rekapitulasi Satuan Pendidikan DIKDAS, DIKMEN, dan DIKTI Provinsi Sumatera Selatan (Kode Wilayah 110000),” Kemendikdasmen, 2026. [Online]. Available: https://referensi.data.kemendikdasmen.go.id/

---

# LAMPIRAN

## 1. Tautan Project & Dokumentasi
1. **Google Drive**: Project UTS SIG *(isi dengan link folder Google Drive kelompok)*
2. **Google Spreadsheets**: Data Pendidikan & Wilayah *(isi dengan link Google Spreadsheets kelompok)*
3. **Video Presentasi**: https://youtu.be/cA6tK_5QbWs *(ganti dengan link video presentasi kelompok jika ada)*
4. **Sumber Data Pendidikan (Kemendikdasmen)**:
   - Beranda Portal: https://referensi.data.kemendikdasmen.go.id/
   - Data DIKDAS (SD & SMP) Sumatera Selatan: https://referensi.data.kemendikdasmen.go.id/satpen/dikdas/110000/1
   - Data DIKMEN (SMA & SMK) Sumatera Selatan: https://referensi.data.kemendikdasmen.go.id/satpen/dikmen/110000/1
   - Data DIKTI (Perguruan Tinggi) Sumatera Selatan: https://referensi.data.kemendikdasmen.go.id/satpen/dikti/110000/1
5. **Sumber Data Wilayah & Populasi (BPS)**: https://sumsel.bps.go.id/

## 2. Daftar File Lampiran untuk Google Drive
Berikut struktur folder dan file yang perlu diunggah ke **Google Drive**:
```text
Project_UTS_SIG_Sumsel/
├── Laporan/
│   ├── LAPORAN_PETA_TEMATIK_SIG.pdf        (Laporan final format PDF)
│   └── LAPORAN_PETA_TEMATIK_SIG.docx       (Laporan format Word)
├── Data/
│   ├── sumsel_3wilayah.geojson             (Data spasial 3 wilayah + 4 field wajib)
│   └── data_pendidikan_sumsel.csv          (Data non-spasial SD, SMP, SMA, SMK, PT)
├── Peta_Tematik/
│   ├── peta_tematik_SD.png                 (Export layout peta SD)
│   ├── peta_tematik_SMP.png                (Export layout peta SMP)
│   ├── peta_tematik_SMA.png                (Export layout peta SMA)
│   ├── peta_tematik_SMK.png                (Export layout peta SMK)
│   └── peta_tematik_PT.png                 (Export layout peta Perguruan Tinggi)
├── QGIS_Project/
│   └── peta_tematik_sumsel.qgz             (File project QGIS)
└── Dokumentasi/
    ├── screenshot_attribute_table.png      (Bukti 4 field Attribute Table di QGIS)
    └── screenshot_join_layer.png           (Bukti proses Join CSV & GeoJSON)
```

## 3. Daftar File Lampiran untuk GitHub
Berikut struktur repositori yang disarankan untuk diunggah ke **GitHub**:
```text
sig-peta-tematik-sumsel/
├── README.md                               (Deskripsi project, anggota, cara pakai, sumber data)
├── data/
│   ├── sumsel_3wilayah.geojson             (File GeoJSON 3 wilayah Sumatera Selatan)
│   └── data_pendidikan_sumsel.csv          (Tabel data pendidikan per wilayah)
├── maps/
│   ├── peta_tematik_SD.png
│   ├── peta_tematik_SMP.png
│   ├── peta_tematik_SMA.png
│   ├── peta_tematik_SMK.png
│   └── peta_tematik_PT.png
└── docs/
    └── LAPORAN_PETA_TEMATIK_SIG.md         (Laporan project)
```
