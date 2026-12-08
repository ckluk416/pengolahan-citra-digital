# Model Kerawanan Banjir Berbobot Data dengan Label Genangan Sentinel-1 Siklon Senyar: Perbandingan dengan Model Harkat Multikriteria dan Evaluasi Partisi Blok Spasial di Aceh Utara

Fathin Yassarahman

[afiliasi: program studi, jurusan, institusi, kota]

Draf pertama, 8 Desember 2026. Naskah ini melaporkan eksperimen praktikum Pengolahan Citra Digital dan belum dikirim ke jurnal mana pun.

---

## Abstrak

Peta kerawanan banjir berbasis harkat multikriteria menjumlahkan skor beberapa faktor dengan bobot dan ambang yang ditetapkan lebih dulu, sehingga jarang diuji dengan kejadian banjir yang benar-benar terjadi. Penelitian ini memakai genangan banjir Siklon Senyar 27 sampai 28 November 2025 di Aceh Utara, Lhokseumawe, dan sebagian Aceh Timur sebagai label untuk menguji dan memperbaiki model tersebut. Genangan dipetakan dari Sentinel-1 dengan filter Lee, ambang Otsu, dan *change detection*, menghasilkan 27.285 ha genangan baru dengan kesesuaian terhadap MNDWI Sentinel-2 sebesar OA 0,886 dan kappa 0,711. Empat prediktor yang sama dengan model harkat (elevasi, TPI, jarak dari air, dan NDVI) dipakai untuk melatih regresi logistik dan *random forest*, lalu dibandingkan dengan model harkat dan model elevasi saja pada partisi acak serta partisi blok spasial 1, 2, dan 4 km dengan lima *seed*. Pada blok uji 2 km, *random forest* mencapai AUC 0,935 dan *average precision* (AP) 0,715, dibandingkan model harkat 0,782 dan 0,335, dengan keunggulan signifikan di kelima *seed* (bootstrap blok, koreksi Holm). Regresi logistik unggul atas elevasi saja menurut AUC, tetapi tidak menurut AP. Dibandingkan partisi blok 2 dan 4 km, partisi acak menaikkan AUC *random forest* sebesar 0,011 sampai 0,017 dan AP sebesar 0,037 sampai 0,071. Elevasi menjadi variabel paling berpengaruh, sedangkan TPI dapat dibuang tanpa menurunkan kinerja. Hasil ini menunjukkan bahwa bobot yang dipelajari dari satu kejadian banjir sudah memperbaiki model harkat secara nyata, dan bahwa evaluasi dengan AUC dan partisi acak saja menyamarkan sebagian perbedaan antarmodel.

Kata kunci: kerawanan banjir, Sentinel-1, *random forest*, validasi silang spasial, Siklon Senyar

---

## 1. Pendahuluan

Siklon tropis Senyar terbentuk di Selat Malaka pada malam 25 ke 26 November 2025 dan mendarat di Sumatra keesokan harinya (EU Space, 2025). Sampai 28 November 2025, BNPB mencatat 174 korban meninggal dan 79 orang hilang di Aceh, Sumatera Utara, dan Sumatera Barat (Investortrust, 2025). Citra Sentinel-2 tanggal 29 November 2025 memperlihatkan Lhoksukon dan Panton Labu di Aceh Utara dikelilingi air (EU Space, 2025). Wilayah ini berupa dataran rendah pesisir yang datar dengan sawah dan tambak yang luas, dan pernah dilanda banjir besar pada Oktober 2022 (Budiarto & Bioresita, 2023).

Pemetaan kerawanan banjir yang umum dipakai di tingkat praktik dan pembelajaran adalah model harkat multikriteria: setiap faktor pengondisi, misalnya elevasi atau jarak dari sungai, diberi skor 1 sampai 5 menurut kelas yang ditetapkan lebih dulu, lalu skor dijumlahkan dengan bobot sama dan dikelaskan ulang. Model ini mudah dibaca dan tidak memerlukan data kejadian banjir. Karena tidak memerlukan data kejadian, bobot dan ambang kelasnya juga jarang diuji dengan banjir nyata. [RUJUKAN DIPERLUKAN: contoh pemetaan kerawanan banjir berbasis skoring atau AHP di Indonesia, serta sumber asli Tabel 4 dan 5 modul praktikum P5]. Studi pendahuluan penelitian ini menjalankan model harkat dari modul praktikum P5 di Aceh Utara dan mengujinya dengan genangan Senyar. Hasilnya, model tersebut hanya menempatkan 9,7% genangan di kelas rawan (kelas 4 dan 5), dan AUC gabungan empat faktornya (0,782) lebih rendah daripada AUC elevasi saja (0,871).

Penelitian terdahulu menawarkan dua jalan keluar. Jalan pertama adalah mengganti bobot yang ditetapkan pakar dengan bobot yang dipelajari dari data kejadian banjir memakai *machine learning*. Islam dkk. (2021), Feizbahr dkk. (2025), dan Rashid dkk. (2026) melaporkan bahwa model seperti *random forest* dan XGBoost mengungguli model *frequency ratio*, AHP, atau Fuzzy AHP. Jalan kedua menyangkut sumber data kejadian: peta genangan dari radar Sentinel-1 dapat dibuat untuk satu kejadian tanpa survei lapangan, karena radar menembus awan yang menutupi wilayah selama siklon (Tiwari dkk., 2020; Amitrano dkk., 2024). Feizbahr dkk. (2025) dan Tesfay dkk. (2026) sudah memakai genangan Sentinel-1 sebagai inventaris banjir untuk melatih model kerawanan.

Ada dua celah yang tersisa. Celah pertama ada pada cara evaluasi. Banyak studi kerawanan mengevaluasi model dengan validasi silang acak atau terstratifikasi, misalnya Rashid dkk. (2026). Pada data spasial, piksel yang berdekatan cenderung mirip, sehingga partisi acak dapat menempatkan piksel uji tepat di sebelah piksel latih yang hampir sama dan memberi estimasi kinerja yang terlalu optimistis (Roberts dkk., 2017; Ploton dkk., 2020; Meyer & Pebesma, 2022). Wadoux dkk. (2021) berpendapat sebaliknya, bahwa partisi spasial dapat terlalu pesimistis. Besar selisih ini untuk kasus kerawanan banjir dengan sedikit prediktor belum banyak diukur. Selain itu, sebagian besar studi melaporkan AUC, padahal kelas tergenang biasanya jauh lebih sedikit daripada kelas kering, dan pada data yang tidak seimbang kurva precision-recall lebih informatif daripada kurva ROC (Saito & Rehmsmeier, 2015). Celah kedua bersifat kontekstual. Sejauh penelusuran yang sudah dilakukan, belum ditemukan studi yang menguji model harkat seperti P5 terhadap genangan Sentinel-1 satu kejadian siklon di dataran pesisir Aceh, sekaligus mengukur seberapa besar skema partisi mengubah kesimpulan perbandingan model.

Penelitian ini memakai genangan Sentinel-1 banjir Senyar sebagai label untuk melatih regresi logistik dan *random forest* dengan empat prediktor yang sama dengan model harkat P5. Kedua model dibandingkan dengan dua baseline, yaitu model harkat P5 dan model elevasi saja, pada blok spasial yang tidak dipakai saat pelatihan. Evaluasi memakai AUC, F1, dan *average precision* (AP), dengan uji statistik per blok. Tiga pertanyaan penelitian diajukan:

| RQ | pertanyaan | hipotesis |
| --- | --- | --- |
| RQ1 | Apakah regresi logistik dan *random forest* lebih baik daripada model harkat P5 dan model elevasi saja pada blok uji 2 km? | H1: AUC model berbobot data lebih besar daripada AUC kedua baseline (α = 0,05) |
| RQ2 | Seberapa besar estimasi kinerja berubah bila data dipartisi acak per piksel dibandingkan per blok 1, 2, dan 4 km? | H2: AUC partisi acak lebih besar daripada AUC partisi blok (α = 0,05) |
| RQ3 | Variabel mana yang paling menentukan, dan apakah model dengan variabel terpenting saja setara dengan model empat variabel? | P3 (proposisi eksploratif): elevasi paling berpengaruh, sedangkan jarak dari air dan TPI tidak berbeda dari nol |

Kontribusi penelitian ini ada tiga. Pertama, angka kinerja model harkat dan model berbobot data pada kejadian banjir nyata di pesisir Aceh. Kedua, protokol evaluasi yang membandingkan partisi acak dan partisi blok secara langsung, dengan AUC dan AP sekaligus. Ketiga, seluruh tahap dikerjakan dengan Python dan data terbuka Microsoft Planetary Computer, sehingga setiap operasi pengolahan citra dapat diperiksa ulang.

## 2. Tinjauan Pustaka

### 2.1 Pemetaan genangan dari citra SAR

Radar *synthetic aperture* (SAR) C-band pada Sentinel-1 merekam pantulan balik dari permukaan bumi siang dan malam, tanpa terhalang awan. Permukaan air yang tenang memantulkan sinyal menjauh dari sensor, sehingga air tampak gelap dan dapat dipisahkan dari daratan dengan ambang intensitas. Amitrano dkk. (2024) mengelompokkan teknik deteksi banjir dari SAR ke dalam metode ambang, *change detection*, dan *machine learning*.

Metode ambang yang paling banyak dipakai adalah Otsu (1979), yang memilih ambang dengan memaksimalkan varians antarkelas pada histogram citra itu sendiri. Tiwari dkk. (2020) memakai ambang Otsu otomatis pada Sentinel-1 untuk banjir Kerala 2018 dan memperoleh akurasi keseluruhan 94,3% dan 94,1%. Sebelum ambang diterapkan, derau *speckle* pada citra SAR biasanya diredam dengan filter adaptif seperti filter Lee (Lee, 1980), yang menghaluskan area homogen dan mempertahankan tepi objek. *Change detection* membandingkan citra saat banjir dengan citra sebelum banjir, sehingga badan air permanen dan permukaan yang memang gelap tidak ikut terhitung. Budiarto dan Bioresita (2023) memakai pendekatan ini pada Sentinel-1 VH untuk banjir Aceh Utara Oktober 2022 dan mendapatkan 12.331 ha genangan pada 8 Oktober dan 6.070 ha pada 20 Oktober. DeVries dkk. (2020) memadukan Sentinel-1 dan Landsat di Google Earth Engine untuk pemantauan banjir yang cepat.

Untuk kejadian Senyar, Mulyani dkk. (2026) memadukan genangan Sentinel-1 dengan data lahan baku sawah dan memperkirakan sekitar 102.189 ha sawah terdampak di Aceh bagian timur dan Sumatera Utara. Studi-studi tersebut berhenti pada luas dan sebaran genangan. Penelitian ini memakai peta genangan sebagai label untuk tahap berikutnya, yaitu pemodelan kerawanan.

### 2.2 Model kerawanan banjir: harkat multikriteria dan *machine learning*

Model kerawanan memetakan peluang suatu lokasi tergenang dari faktor pengondisi yang tersedia sebelum kejadian, seperti elevasi, kemiringan, jarak dari sungai, tutupan lahan, dan curah hujan. Pada model multikriteria, bobot faktor ditentukan pakar, baik dengan bobot sama maupun dengan perbandingan berpasangan seperti AHP. Pada model berbasis data, bobot dan bentuk hubungan dipelajari dari inventaris banjir. Regresi logistik mempelajari bobot linier pada skala log-odds, sedangkan *random forest* (Breiman, 2001) menggabungkan banyak pohon keputusan dan dapat menangkap hubungan tidak linier serta interaksi antarfaktor.

Tabel 1 merangkum studi yang membandingkan kedua pendekatan, beserta baseline yang dipakai. Dari tabel ini diturunkan dua baseline penelitian ini: model harkat multikriteria berbobot sama (setara dengan kelompok AHP dan *frequency ratio* yang bobotnya tidak dilatih) dan model satu faktor, yaitu elevasi saja, sebagai batas bawah yang menguji apakah faktor tambahan memang membantu.

Tabel 1. Studi terdahulu tentang kerawanan banjir dan baseline yang dibandingkan

| studi | lokasi | label | model dan baseline | evaluasi | catatan terhadap penelitian ini |
| --- | --- | --- | --- | --- | --- |
| Islam dkk. (2021) | Bangladesh | inventaris banjir | beberapa ensemble *machine learning* | kurva ROC | belum memakai partisi blok spasial |
| Feizbahr dkk. (2025) | Jefferson County, Texas | genangan Sentinel-1 | *frequency ratio*, *random forest*, XGBoost, CNN, 13 faktor | AUC XGBoost 0,92, *frequency ratio* 0,65 | partisi tidak dirancang memisahkan area secara spasial |
| Rashid dkk. (2026) | DAS Mohmand, Pakistan | inventaris banjir | AHP, Fuzzy AHP, regresi logistik, KNN, *random forest*, SVM, MLP, 14 faktor | validasi silang 10-*fold* terstratifikasi, *random forest* terbaik | validasi acak pada data spasial |
| Tesfay dkk. (2026) | Sub-DAS Bilate, Ethiopia | genangan Sentinel-1 | regresi logistik, *random forest*, XGBoost, ensemble | validasi silang blok 3 km | tidak dibandingkan dengan model multikriteria |
| penelitian ini | Aceh Utara dan sekitarnya | genangan Sentinel-1 Senyar | harkat P5, elevasi saja, regresi logistik, *random forest*, 4 faktor | partisi acak dan blok 1, 2, 4 km, AUC, F1, AP | menggabungkan perbandingan dengan model multikriteria dan partisi blok |

### 2.3 Validasi model spasial

Roberts dkk. (2017) menunjukkan bahwa data dengan struktur spasial, temporal, atau hierarkis melanggar asumsi independensi validasi silang acak, dan menganjurkan partisi per blok. Ploton dkk. (2020) menemukan bahwa model peta biomassa hutan Afrika Tengah yang tampak akurat dengan validasi acak kehilangan sebagian besar daya prediksinya saat divalidasi secara spasial. Meyer dan Pebesma (2022) menyarankan validasi spasial dan penetapan area keberlakuan model untuk peta global berbasis *machine learning*. Wadoux dkk. (2021) mengkritik validasi silang spasial dan berpendapat bahwa estimasi akurasi peta yang tepat memerlukan sampel probabilistik, sedangkan partisi spasial dapat terlalu pesimistis. Perdebatan ini menjadi alasan RQ2 membandingkan beberapa ukuran blok, bukan satu ukuran saja.

### 2.4 Metrik pada kelas yang tidak seimbang

AUC (luas di bawah kurva ROC) mengukur peluang model memberi skor lebih tinggi pada piksel tergenang dibandingkan piksel kering, dan tidak bergantung pada ambang. Ketika kelas positif sedikit, sebagian besar kurva ROC ditentukan oleh urutan di antara piksel negatif. Saito dan Rehmsmeier (2015) menunjukkan bahwa kurva precision-recall lebih informatif daripada kurva ROC pada data yang tidak seimbang, karena presisi langsung memperlihatkan berapa banyak prediksi positif yang salah. Penelitian ini melaporkan AUC sebagai metrik utama yang direncanakan, dan AP sebagai pemeriksaan tambahan, ditambah F1 untuk peta biner.

## 3. Metode

### 3.1 Wilayah kajian dan data

Wilayah kajian berupa kotak 96,95° sampai 97,55° BT dan 4,85° sampai 5,25° LU (sekitar 66 x 44 km), dari Lhokseumawe sampai Panton Labu. Kotak ini tidak mengikuti batas administrasi; menurut batas kecamatan GADM 4.1 (GADM, 2022), 23.263 ha genangan berada di Aceh Utara, 849 ha di Lhokseumawe, dan 3.141 ha di Aceh Timur. Seluruh raster diproyeksikan ke grid UTM zona 47N beresolusi 20 m (2.222 x 3.334 piksel) dan dibaca melalui API STAC Microsoft Planetary Computer dengan `pystac-client` dan `odc-stac`. Tabel 2 merinci data yang dipakai.

Tabel 2. Data penelitian

| data | resolusi asli | kegunaan |
| --- | --- | --- |
| Sentinel-1 RTC VV, orbit 41 (15 dan 27 November 2025) dan orbit 143 (16 dan 28 November 2025) | 10 m | label genangan |
| Sentinel-2 L2A, 29 November 2025 | 10 sampai 20 m | validasi label dengan MNDWI |
| Landsat 8 dan 9 Collection 2 Level 2, median 2024 | 30 m | NDWI (badan air) dan NDVI |
| NASADEM (NASA JPL, 2020) | 30 m | elevasi dan TPI |
| Copernicus DEM GLO-30 | 30 m | mask lereng |
| ESA WorldCover 2021 v200 (Zanaga dkk., 2022) | 10 m | mask air permanen dan kawasan terbangun |

### 3.2 Label genangan

Label genangan dibuat dengan alur pengolahan citra berikut, terpisah untuk tiap orbit lalu digabung:

1. Citra Sentinel-1 VV dibaca pada 20 m dengan rata-rata 2 x 2 dan dikonversi ke desibel, 10·log10(γ0).
2. Derau *speckle* diredam dengan filter Lee 7 x 7. Lima kandidat filter (rerata, gaussian, median 5 x 5, Lee 5 x 5, Lee 7 x 7) dibandingkan dengan ENL (*equivalent number of looks*) pada area homogen dan rasio varians antarkelas Otsu (η). Lee 7 x 7 dipilih karena meredam derau di area homogen sambil mempertahankan tepi; pengaruh pilihan ini terhadap luas genangan diuji pada analisis kepekaan.
3. Ambang Otsu dihitung dari histogram citra saat banjir di luar air permanen, lalu dipakai juga untuk citra sebelum banjir pada orbit yang sama. Histogram citra sebelum banjir hanya memiliki satu puncak, sehingga ambang Otsu-nya sendiri tidak bermakna.
4. Piksel dinyatakan genangan baru bila gelap pada citra saat banjir, tidak gelap pada citra sebelum banjir, dan selisih desibelnya kurang dari -3 dB.
5. Air permanen (WorldCover kelas 80) dan lereng lebih dari 5° dikeluarkan.
6. Operasi *opening* 3 x 3 dan penghapusan komponen terhubung di bawah 10 piksel (0,4 ha) membersihkan sisa derau.
7. Orbit 41 dipakai untuk bagian barat dan orbit 143 untuk sisanya.

Label divalidasi terhadap air dari MNDWI Sentinel-2 (Xu, 2006) dengan ambang Otsu pada piksel bebas awan menurut lapisan SCL, memakai OA, kappa, presisi, recall, dan F1. Karena tidak ada data lapangan, angka ini dibaca sebagai kesesuaian antarsensor, bukan akurasi lapangan. Kepekaan luas genangan terhadap filter, ambang selisih (-2, -3, -4 dB), dan MMU (5, 10, 20 piksel) diuji dengan 27 kombinasi.

### 3.3 Area uji dan prediktor

Area uji model kerawanan adalah piksel darat (NDWI Landsat 2024 tidak lebih dari 0,1) di luar air permanen, lereng lebih dari 5°, dan kawasan terbangun WorldCover kelas 50. Kawasan terbangun dikeluarkan karena pantulan ganda (*double bounce*) antara dinding bangunan dan air membuat genangan di permukiman tidak terlihat oleh radar; label di sana hanya memuat 16 ha genangan. Area uji akhir seluas 174.402 ha (4.360.057 piksel), 15,6% di antaranya tergenang.

Empat prediktor diambil dari data sebelum banjir, sama dengan model harkat P5:

| prediktor | definisi | harkat P5 (skor 5 sampai 1) |
| --- | --- | --- |
| elevasi | NASADEM (m) | < 5, 5 sampai 10, 10 sampai 15, 15 sampai 20, > 20 m |
| TPI | elevasi dikurangi rata-rata elevasi dalam lingkaran berjari-jari 80 m (m) | < -0,75, ..., > 0 m |
| jarak dari air | jarak Euclid ke piksel NDWI > 0,1 (m) | < 50, 50 sampai 100, 100 sampai 150, 150 sampai 200, > 200 m |
| NDVI | (NIR - Red) / (NIR + Red), median Landsat 2024 | < -0,25, ..., > 0,5 |

Tidak ada informasi dari citra banjir yang masuk ke prediktor, sehingga tidak ada kebocoran temporal.

### 3.4 Model

Empat model dibandingkan:

| kode | model | pelatihan |
| --- | --- | --- |
| B1 | harkat P5: jumlah skor empat prediktor (4 sampai 20), dikelaskan ulang ke kelas 1 sampai 5; peta biner = kelas 4 ke atas | tidak |
| B2 | elevasi saja, makin rendah makin rawan | tidak |
| M1 | regresi logistik dengan empat prediktor yang distandarkan | ya |
| M2 | *random forest* 300 pohon dengan empat prediktor | ya |

M1 dan M2 dilatih dengan 200.000 piksel acak dari data latih dan bobot kelas seimbang. Hyperparameter dipilih berdasarkan AUC pada data validasi (200.000 piksel): C dalam {0,01; 0,1; 1; 10} untuk M1, serta kedalaman maksimum {8, 16, tanpa batas} dan minimum sampel daun {20, 100} untuk M2. Ambang peta biner B2, M1, dan M2 adalah ambang dengan F1 tertinggi pada data validasi, yang kemudian dipakai apa adanya pada data uji. *Scaler* M1 berada di dalam *pipeline*, sehingga hanya di-*fit* dengan data latih.

### 3.5 Skema partisi

Empat skema partisi dibandingkan. Pada skema acak, setiap piksel diacak ke data latih (70%), validasi (15%), dan uji (15%). Pada skema blok, grid dibagi menjadi blok persegi 1, 2, atau 4 km; blok, bukan piksel, diacak ke latih, validasi, dan uji dengan proporsi 70/15/15, terstratifikasi menurut ada tidaknya genangan di blok. Piksel latih yang berjarak 200 m atau kurang dari piksel uji dibuang sebagai pita penyangga, karena studi pendahuluan menemukan korelasi label genangan masih 0,71 pada jarak 100 m. Setiap skema diulang dengan lima *seed* (42 sampai 46) untuk pembagian data, pengambilan sampel, dan pelatihan, sehingga terdapat 40 *run* pelatihan. Pada *seed* 42, blok uji berjumlah 408 dari 2.721 (1 km), 108 dari 721 (2 km), dan 29 dari 194 (4 km).

### 3.6 Evaluasi dan uji statistik

Metrik evaluasi adalah AUC, F1 pada ambang dari data validasi, dan AP. Uji statistik ditetapkan sebelum eksperimen dijalankan, kecuali AP yang ditambahkan sesudahnya sebagai pemeriksaan tambahan:

- RQ1, pada blok uji 2 km: selisih AUC empat pasangan (M1 dan M2 terhadap B1 dan B2) diuji dengan bootstrap blok 1.000 kali (Efron, 1979). Blok uji diambil ulang dengan pengembalian, lalu metrik keempat model dihitung ulang pada sampel yang sama. *p-value* satu sisi dikoreksi dengan metode Holm (Holm, 1979) untuk empat perbandingan per *seed*. H0 ditolak bila *p* terkoreksi di bawah 0,05 dan interval kepercayaan 95% selisih berada di atas nol pada minimal 4 dari 5 *seed*.
- RQ2: selisih metrik partisi acak dikurangi partisi blok per *seed* diuji dengan Wilcoxon *signed-rank* satu sisi (Wilcoxon, 1945). Dengan lima *seed*, *p-value* terkecil yang mungkin adalah 1/32 (sekitar 0,031), sehingga H0 hanya dapat ditolak bila kelima selisih positif.
- RQ3: *permutation importance* dihitung pada 100.000 piksel acak dari blok uji 2 km dengan 10 pengulangan, sebagai penurunan AUC saat nilai satu variabel diacak. Model ringkas memakai variabel yang persentil 2,5 importance-nya di atas 0,005 pada M2, dan dinyatakan setara dengan model lengkap bila interval bootstrap blok 95% selisih AUC-nya berada di dalam ±0,01.

### 3.7 Perangkat

Seluruh tahap dijalankan dengan Python 3.13, NumPy 2.5, OpenCV, scikit-image 0.26, scikit-learn 1.9.1, dan odc-stac 0.5. Kode dan notebook tersedia di repositori GitHub `ckluk416/pengolahan-citra-digital`, folder `p6-pratubes-22102026`, dengan dependensi dikunci dalam `uv.lock`. Hasil setiap *run* disimpan dalam berkas `.npz`, sehingga tabel dan gambar dapat dibuat ulang tanpa pelatihan ulang.

## 4. Hasil dan Pembahasan

### 4.1 Label genangan

Filter Lee 7 x 7 menaikkan ENL dari 19,65 menjadi 155,42. Ambang Otsu citra saat banjir adalah -12,2 dB (orbit 41) dan -12,8 dB (orbit 143). Gabungan kedua orbit menghasilkan 27.285 ha genangan baru, 23.162 ha (85%) di antaranya di lahan pertanian (Gambar 1). Pada irisan kedua orbit seluas 73.576 ha, kesesuaian keduanya mencapai IoU 0,51; selisih waktu sehari antara kedua akuisisi kemungkinan ikut menurunkan angka ini.

![Gambar 1](../gambar/06-peta-genangan.png)

Gambar 1. Peta genangan baru 27 sampai 28 November 2025 dari Sentinel-1

Terhadap MNDWI Sentinel-2 pada 145.523 ha piksel cerah, label genangan memperoleh OA 0,886, kappa 0,711, presisi 0,905, recall 0,697, dan F1 0,787. Presisi yang tinggi berarti piksel yang dilabeli genangan hampir selalu juga tampak sebagai air di Sentinel-2. Recall 0,697 berarti sekitar 30% air yang terlihat di Sentinel-2 tidak terdeteksi; 46,7% dari air yang terlewat berada di kelas pohon dan 35,9% di lahan pertanian, pola yang sesuai dengan pantulan ganda pada genangan bervegetasi. Analisis kepekaan menunjukkan bahwa ambang selisih dan MMU hanya menggeser luas genangan 2,1% dan 1,8%, sedangkan pilihan filter menggesernya 9,0%. Filter median 5 x 5 memberi luas sekitar 9% lebih besar dengan presisi terhadap Sentinel-2 yang hampir sama (0,911 dan 0,913) dan recall yang lebih tinggi. Label yang dipakai pada tahap berikutnya tetap memakai Lee 7 x 7, sehingga cenderung melewatkan sebagian genangan daripada menambah genangan palsu.

### 4.2 Perbandingan model (RQ1)

Tabel 3 merangkum kinerja keempat model pada blok uji 2 km. Urutan modelnya sama di kelima *seed* dan pada ketiga metrik: model harkat P5, elevasi saja, regresi logistik, lalu *random forest*.

Tabel 3. Kinerja model pada blok uji 2 km (lima *seed*)

| model | AUC (rentang) | AUC (rata-rata) | F1 (rentang) | AP (rata-rata ± simpangan baku) |
| --- | ---: | ---: | ---: | ---: |
| model acak (prevalensi) | 0,500 | 0,500 | - | 0,160 |
| B1 harkat P5 | 0,776 sampai 0,788 | 0,782 | 0,154 sampai 0,171 | 0,335 ± 0,047 |
| B2 elevasi saja | 0,879 sampai 0,892 | 0,886 | 0,486 sampai 0,634 | 0,529 ± 0,076 |
| M1 regresi logistik | 0,902 sampai 0,914 | 0,908 | 0,560 sampai 0,702 | 0,548 ± 0,070 |
| M2 *random forest* | 0,928 sampai 0,940 | 0,935 | 0,594 sampai 0,718 | 0,715 ± 0,020 |

Tabel 4. Selisih metrik model berbobot data terhadap baseline pada blok uji 2 km (bootstrap blok 1.000 kali, koreksi Holm)

| perbandingan | selisih AUC | *seed* menolak H0 (AUC) | selisih AP | *seed* menolak H0 (AP) |
| --- | ---: | ---: | ---: | ---: |
| M1 terhadap B1 | +0,117 sampai +0,134 | 5 dari 5 | +0,187 sampai +0,256 | 5 dari 5 |
| M1 terhadap B2 | +0,015 sampai +0,029 | 4 dari 5 | -0,013 sampai +0,044 | 0 dari 5 |
| M2 terhadap B1 | +0,149 sampai +0,159 | 5 dari 5 | +0,320 sampai +0,420 | 5 dari 5 |
| M2 terhadap B2 | +0,036 sampai +0,056 | 5 dari 5 | +0,085 sampai +0,269 | 5 dari 5 |

Dengan aturan keputusan yang ditetapkan sebelumnya, H1 diterima untuk keempat perbandingan AUC. Satu-satunya *seed* yang tidak memenuhi aturan adalah M1 terhadap B2 pada *seed* 44, dengan *p* terkoreksi 0,046 tetapi interval 95% [-0,003; +0,037] yang masih memuat nol. *Random forest* unggul atas kedua baseline dengan batas bawah interval selisih AUC terhadap elevasi saja tidak pernah di bawah +0,018.

![Gambar 2](../gambar/18-rq1-perbandingan-model.png)

Gambar 2. AUC dan F1 keempat model pada blok uji 2 km (titik: *seed*, garis: rata-rata)

AP memisahkan model lebih lebar daripada AUC. AP *random forest* sekitar 4,5 kali prevalensi genangan, sedangkan AP model harkat sekitar 2 kali. Perubahan terpenting terjadi pada regresi logistik terhadap elevasi saja: keunggulan yang signifikan menurut AUC tidak muncul menurut AP, karena semua interval selisih AP memuat nol. Kurva precision-recall pada Gambar 3 memperlihatkan polanya. Pada *seed* 42, untuk recall di bawah sekitar 0,2, elevasi saja lebih presisi daripada regresi logistik, dan regresi logistik baru unggul pada recall yang lebih tinggi. *Random forest* berada di atas ketiga model lain di sepanjang kurva.

![Gambar 3](../gambar/21-average-precision.png)

Gambar 3. Kiri: kurva precision-recall pada blok uji 2 km, *seed* 42 (titik: peta biner dengan ambang F1 dari data validasi). Kanan: AP per skema partisi

### 4.3 Partisi acak dan partisi blok (RQ2)

Tabel 5. AUC dan AP rata-rata lima *seed* per skema partisi

| skema | AUC M1 | AUC M2 | AP M1 | AP M2 |
| --- | ---: | ---: | ---: | ---: |
| acak | 0,913 ± 0,001 | 0,946 ± 0,000 | 0,563 ± 0,002 | 0,752 ± 0,002 |
| blok 1 km | 0,916 ± 0,007 | 0,940 ± 0,004 | 0,592 ± 0,023 | 0,738 ± 0,022 |
| blok 2 km | 0,908 ± 0,005 | 0,935 ± 0,004 | 0,548 ± 0,070 | 0,715 ± 0,020 |
| blok 4 km | 0,908 ± 0,010 | 0,928 ± 0,007 | 0,532 ± 0,047 | 0,680 ± 0,034 |

Untuk *random forest*, partisi acak memberi AUC lebih tinggi daripada partisi blok 2 km (+0,011) dan 4 km (+0,017), positif di kelima *seed* (*p* = 0,031), sehingga H2 diterima untuk kedua ukuran blok tersebut. Untuk blok 1 km, selisihnya +0,005 dan tidak signifikan (*p* = 0,062). Dengan AP, selisihnya lebih besar, yaitu +0,037 (2 km) dan +0,071 (4 km), juga dengan *p* = 0,031, sedangkan blok 1 km tetap tidak signifikan (+0,014; *p* = 0,156). Untuk regresi logistik, tidak ada ukuran blok yang memberi selisih signifikan, baik dengan AUC maupun AP, dan tanda selisihnya berganti antar-*seed*.

![Gambar 4](../gambar/19-rq2-skema-partisi.png)

Gambar 4. AUC keempat model per skema partisi (lima *seed* per kelompok)

Selain nilai rata-rata, skema partisi mengubah sebaran hasil. Simpangan baku AUC *random forest* antar-*seed* 0,000 pada partisi acak, tetapi 0,004 sampai 0,007 pada partisi blok; untuk AP, 0,002 dibandingkan 0,020 sampai 0,034. Partisi acak juga memengaruhi pemilihan hyperparameter. Pada kelima *seed* partisi acak, data validasi memilih *random forest* tanpa batas kedalaman dengan minimum 20 sampel per daun, yaitu konfigurasi paling lentur di dalam grid. Pada blok 2 km, yang terpilih adalah minimum 100 sampel per daun atau kedalaman 8.

### 4.4 Kontribusi variabel (RQ3)

Elevasi paling menentukan di kedua model, dengan penurunan AUC saat diacak 0,254 sampai 0,279 pada *random forest* dan 0,322 sampai 0,338 pada regresi logistik. NDVI berada di urutan kedua (0,067 sampai 0,097 pada *random forest*), disusul jarak dari air (0,038 sampai 0,055). TPI hampir tidak berpengaruh (0,001 sampai 0,004), sehingga tidak masuk model ringkas. Model ringkas dengan elevasi, jarak dari air, dan NDVI mencapai AUC 0,925 sampai 0,938, dibandingkan 0,928 sampai 0,940 untuk model lengkap, dengan interval selisih di dalam -0,007 sampai +0,000 dan setara di kelima *seed*.

![Gambar 5](../gambar/20-rq3-variabel-dan-peta.png)

Gambar 5. *Permutation importance random forest*, genangan teramati, peluang tergenang *random forest* (*seed* 42), dan kelas model harkat P5. Kotak hitam: blok uji 2 km

Proposisi P3 hanya terdukung sebagian. Elevasi memang paling berpengaruh dan TPI mendekati nol, tetapi jarak dari air tidak nol pada *random forest*, padahal sebagai prediktor tunggal AUC-nya hanya 0,490 pada studi pendahuluan. Pada peta (Gambar 5), peluang tinggi *random forest* membentuk koridor dataran rendah dari Lhoksukon ke Baktiya dan Tanah Jambo Aye yang mengikuti genangan teramati, sedangkan model harkat memberi sebagian besar koridor tersebut kelas 2 dan 3.

### 4.5 Pembahasan

Arah hasil RQ1 sejalan dengan Feizbahr dkk. (2025) dan Rashid dkk. (2026), yang juga menemukan model *machine learning* mengungguli model yang bobotnya tidak dilatih. Hasil penelitian ini menambahkan dua hal. Pertama, keunggulan tersebut bertahan ketika data uji dipisahkan per blok spasial dengan pita penyangga, sehingga tidak dapat dijelaskan hanya oleh kedekatan piksel uji dengan piksel latih. Kedua, model harkat P5 berada di bawah elevasi saja. Dengan bobot sama, dua faktor yang lemah di wilayah ini (jarak dari air dan TPI) ikut menentukan skor sebesar elevasi, sehingga sinyal elevasi teredam. Peta biner model harkat juga terlalu sempit: kelas 4 ke atas hanya menghasilkan F1 0,154 sampai 0,171. Bagi model multikriteria, ambang kelas ternyata sama menentukannya dengan bobot.

Hasil pada regresi logistik memperlihatkan pertukaran (*trade-off*) yang perlu dicatat. Regresi logistik lebih mudah ditafsirkan daripada *random forest*, tetapi keunggulannya atas elevasi saja tipis dan bergantung pada metrik. Pada bagian skor tertinggi, piksel terendah memang paling sering tergenang, dan batas linier pada empat prediktor tidak menambah banyak informasi di atas urutan elevasi. Keunggulan yang konsisten baru muncul pada *random forest*, yang dapat memakai jarak dari air secara tidak linier dan bersama elevasi. Jarak dari air tidak berguna sebagai harkat yang naik terus, tetapi berguna di dalam *random forest*. Hal ini menunjukkan bahwa hubungannya dengan genangan tidak searah. Dugaan penelitian ini, piksel yang sangat dekat dengan laut dan tambak jarang menjadi genangan baru karena sudah berair sebelum banjir, sehingga tidak memenuhi syarat *change detection*; dugaan ini belum diperiksa secara terpisah.

Optimisme partisi acak pada RQ2 jauh lebih kecil daripada yang dilaporkan Ploton dkk. (2020) untuk peta biomassa. Salah satu penjelasan yang mungkin adalah jenis prediktornya: hanya empat variabel topografi dan vegetasi tanpa koordinat, sehingga model sulit menghafal lokasi. Regresi logistik yang hanya dapat membentuk batas linier tidak terpengaruh, sedangkan *random forest* yang lebih lentur terpengaruh, dan pengaruhnya naik bersama ukuran blok. Pemilihan hyperparameter mendukung penjelasan ini: partisi acak selalu memilih konfigurasi *random forest* paling lentur, sedangkan partisi blok memilih konfigurasi yang lebih kasar. Urutan keempat model tidak berubah di semua skema, sejalan dengan catatan Wadoux dkk. (2021) bahwa partisi spasial tidak selalu mengubah kesimpulan. Meskipun demikian, partisi acak memberi kesan hasil yang sangat stabil, padahal kinerja model bervariasi menurut wilayah yang diuji. Bagi pengguna peta kerawanan, variasi antarwilayah inilah yang relevan.

Perbedaan antara AUC dan AP berkaitan dengan komposisi area uji. Sekitar 84% area uji adalah piksel kering, dan AUC ikut menghitung urutan di antara piksel kering yang hampir tidak berpengaruh pada peta biner. AP menilai bagian skor tinggi secara lebih ketat, sesuai dengan argumen Saito dan Rehmsmeier (2015). Pada data ini, pemakaian AUC saja menyamarkan dua temuan: lemahnya keunggulan regresi logistik atas elevasi saja, dan besarnya optimisme partisi acak.

### 4.6 Keterbatasan

Penelitian ini memiliki beberapa keterbatasan. Label berasal dari satu kejadian dan satu sensor, dengan recall 0,697 terhadap Sentinel-2, sehingga sebagian piksel berlabel kering sebenarnya tergenang, terutama di bawah vegetasi. Seluruh metrik dalam penelitian ini dibaca sebagai batas bawah. Kawasan terbangun dikeluarkan dari area uji, sehingga model tidak berlaku untuk permukiman. Model dilatih dan diuji pada banjir yang sama, jadi kemampuannya memprediksi banjir lain belum diuji. Prediktor dibatasi pada empat faktor model harkat P5 agar perbandingannya adil, tanpa curah hujan, jenis tanah, atau tutupan lahan. Kotak kajian tidak mengikuti batas DAS. AP ditambahkan sesudah rencana analisis ditetapkan, sehingga hasilnya diperlakukan sebagai pemeriksaan tambahan.

## 5. Kesimpulan

Bobot yang dipelajari dari satu kejadian banjir sudah cukup untuk memperbaiki model kerawanan harkat secara nyata di dataran pesisir Aceh Utara. *Random forest* yang dilatih dengan genangan Sentinel-1 Siklon Senyar mengurutkan lokasi rawan jauh lebih baik daripada model harkat P5, dan presisi rata-ratanya sekitar dua kali lipat model harkat pada wilayah yang tidak dipakai saat pelatihan. Model harkat dengan bobot sama bahkan kalah dari elevasi saja, karena faktor yang lemah di wilayah ini ikut menentukan skor sebesar faktor yang kuat. Regresi logistik hanya sedikit lebih baik daripada elevasi saja, dan keunggulan itu hilang ketika penilaian dipusatkan pada lokasi dengan skor tertinggi.

Partisi acak membuat model tampak sedikit lebih baik dan jauh lebih stabil daripada kenyataannya. Bila diukur dengan *average precision*, optimisme ini tiga sampai empat kali lebih besar daripada bila diukur dengan AUC, dan makin besar pada blok uji yang lebih luas. Urutan model tidak berubah, sehingga kesimpulan perbandingan tetap berlaku, tetapi angka kinerja dari partisi acak tidak dapat dipakai sebagai perkiraan kinerja di wilayah baru.

Elevasi menjadi faktor penentu utama, NDVI dan jarak dari air memberi tambahan yang lebih kecil, sedangkan TPI dapat dibuang tanpa kehilangan kinerja. Untuk pemetaan kerawanan di dataran pesisir yang datar, model dengan tiga faktor sudah setara dengan model empat faktor.

Penelitian lanjutan perlu menguji model yang dilatih pada banjir Senyar terhadap banjir Aceh Utara Oktober 2022 (Budiarto & Bioresita, 2023) sebagai uji lintas kejadian, menambah faktor seperti curah hujan dan tutupan lahan, serta memvalidasi label genangan dengan sumber independen kedua.

## Daftar Pustaka

Amitrano, D., Di Martino, G., Di Simone, A., & Imperatore, P. (2024). Flood detection with SAR: A review of techniques and datasets. *Remote Sensing*, 16(4), 656. https://doi.org/10.3390/rs16040656

Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5-32. https://doi.org/10.1023/A:1010933404324

Budiarto, F. A., & Bioresita, F. (2023). Pemanfaatan citra Sentinel-1 SAR dan metode change detection approach untuk analisis sebaran spasial wilayah banjir dan area terdampak (studi kasus: banjir Kabupaten Aceh Utara 2022). *JGISE: Journal of Geospatial Information Science and Engineering*, 6(2). https://doi.org/10.22146/jgise.87585

DeVries, B., Huang, C., Armston, J., Huang, W., Jones, J. W., & Lang, M. W. (2020). Rapid and robust monitoring of flood events using Sentinel-1 and Landsat data on the Google Earth Engine. *Remote Sensing of Environment*, 240, 111664. https://doi.org/10.1016/j.rse.2020.111664

Efron, B. (1979). Bootstrap methods: Another look at the jackknife. *The Annals of Statistics*, 7(1), 1-26. https://doi.org/10.1214/aos/1176344552

EU Space. (2025, 2 Desember). *Flooding in northern Sumatra, Indonesia*. EU Agency for the Space Programme. https://eu-space.europa.eu/components/earth-observation-copernicus/image-of-day/flooding-northern-sumatra-indonesia

Feizbahr, M., Brake, N., Arbabkhah, H., Hariri Asli, H., & Woods, K. (2025). Flood susceptibility mapping using machine learning and geospatial-Sentinel-1 SAR integration for enhanced early warning systems. *Remote Sensing*, 17(20), 3471. https://doi.org/10.3390/rs17203471

GADM. (2022). *GADM database of global administrative areas, version 4.1*. https://gadm.org

Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics*, 6(2), 65-70. [VERIFIKASI: artikel ini tidak memiliki DOI; cek halaman di JSTOR 4615733]

Investortrust. (2025, 28 November). *Korban tewas siklon Senyar di Sumatra tembus 174 orang, 79 masih hilang*. https://investortrust.id/national/86957/korban-tewas-siklon-senyar-di-sumatra-tembus-174-orang-79-masih-hilang

Islam, A. R. M. T., Talukdar, S., Mahato, S., Kundu, S., Eibek, K. U., Pham, Q. B., Kuriqi, A., & Linh, N. T. T. (2021). Flood susceptibility modelling using advanced ensemble machine learning models. *Geoscience Frontiers*, 12(3), 101075. https://doi.org/10.1016/j.gsf.2020.09.006

Lee, J.-S. (1980). Digital image enhancement and noise filtering by use of local statistics. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, PAMI-2(2), 165-168. https://doi.org/10.1109/TPAMI.1980.4766994

Meyer, H., & Pebesma, E. (2022). Machine learning-based global maps of ecological variables and the challenge of assessing them. *Nature Communications*, 13(1), 2208. https://doi.org/10.1038/s41467-022-29838-9

Mulyani, A., Hati, D. P., Manurung, E. D., dkk. (2026). Rapid identification of tropical cyclone Senyar-affected paddy fields in Sumatra using Sentinel-1 and official paddy field area data. *Theoretical and Applied Climatology*, 157, 615. https://doi.org/10.1007/s00704-026-06455-w

NASA JPL. (2020). *NASADEM merged DEM global 1 arc second V001*. NASA EOSDIS Land Processes DAAC. https://doi.org/10.5067/MEaSUREs/NASADEM/NASADEM_HGT.001

Otsu, N. (1979). A threshold selection method from gray-level histograms. *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), 62-66. https://doi.org/10.1109/TSMC.1979.4310076

Ploton, P., Mortier, F., Réjou-Méchain, M., Barbier, N., Picard, N., Rossi, V., Dormann, C., Cornu, G., Viennois, G., Bayol, N., Lyapustin, A., Gourlet-Fleury, S., & Pélissier, R. (2020). Spatial validation reveals poor predictive performance of large-scale ecological mapping models. *Nature Communications*, 11(1), 4540. https://doi.org/10.1038/s41467-020-18321-y

Rashid, M., Ullah, S., Farnaz, Farooq, S., Haider, S., Liso, I. S., & Parise, M. (2026). Integrated data-driven multi-criteria analysis and machine learning approaches for assessment of flood susceptibility mapping. *Water*, 18(7), 844. https://doi.org/10.3390/w18070844

Roberts, D. R., Bahn, V., Ciuti, S., Boyce, M. S., Elith, J., Guillera-Arroita, G., Hauenstein, S., Lahoz-Monfort, J. J., Schröder, B., Thuiller, W., Warton, D. I., Wintle, B. A., Hartig, F., & Dormann, C. F. (2017). Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. *Ecography*, 40(8), 913-929. https://doi.org/10.1111/ecog.02881

Saito, T., & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. *PLOS ONE*, 10(3), e0118432. https://doi.org/10.1371/journal.pone.0118432

Tesfay, A., Jothimani, M., Khan, S., & Niaz, R. (2026). Spatially robust flood susceptibility mapping in the Bilate sub-basin, Ethiopia, using machine learning and explainable AI. *Earth Systems and Environment*, 11(1), 5. https://doi.org/10.1007/s41748-026-01345-7

Tiwari, V., Kumar, V., Matin, M. A., Thapa, A., Ellenburg, W. L., Gupta, N., & Thapa, S. (2020). Flood inundation mapping- Kerala 2018; Harnessing the power of SAR, automatic threshold detection method and Google Earth Engine. *PLOS ONE*, 15(8), e0237324. https://doi.org/10.1371/journal.pone.0237324

Wadoux, A. M. J.-C., Heuvelink, G. B. M., de Bruin, S., & Brus, D. J. (2021). Spatial cross-validation is not the right way to evaluate map accuracy. *Ecological Modelling*, 457, 109692. https://doi.org/10.1016/j.ecolmodel.2021.109692

Wilcoxon, F. (1945). Individual comparisons by ranking methods. *Biometrics Bulletin*, 1(6), 80-83. https://doi.org/10.2307/3001968

Xu, H. (2006). Modification of normalised difference water index (NDWI) to enhance open water features in remotely sensed imagery. *International Journal of Remote Sensing*, 27(14), 3025-3033. https://doi.org/10.1080/01431160600589179

Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., dkk. (2022). *ESA WorldCover 10 m 2021 v200*. Zenodo. https://doi.org/10.5281/zenodo.7254221
