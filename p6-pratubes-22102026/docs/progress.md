# Progress Pra-Tubes

Topik: pemetaan genangan banjir pasca-Siklon Senyar di Aceh Utara dan Lhokseumawe dari Sentinel-1. proposal lengkap di `proposal-pratubes.md`

| minggu | tanggal | yang dikerjakan | hasil utama |
| --- | --- | --- | --- |
| 1 | 22 Oktober 2026 | proposal topik, notebook preprocessing sampai peta genangan | 27.285 ha genangan baru, OA 0,886 dan kappa 0,711 terhadap Sentinel-2 |
| 2 | 29 Oktober 2026 | uji sensitivitas tiga parameter preprocessing | filter speckle paling berpengaruh (9,0%), ambang selisih dan MMU di bawah 2,2% |
| 3 | 4 November 2026 | durasi genangan dari deret waktu Sentinel-1 Desember 2025 | 68,6% surut dalam 6 hari, 3.098 ha bertahan 24 hari atau lebih |
| 4 | 11 November 2026 | luas genangan per kecamatan dengan batas GADM | Aceh Utara 23.263 ha, Lhokseumawe 849 ha, 3.141 ha ternyata di Aceh Timur |
| 5 | 18 November 2026 | genangan 24 hari atau lebih dibandingkan dengan musim yang sama 2024 | 47,9% juga berair di 2024, genangan banjir yang bertahan lama sekitar 1.100 sampai 1.600 ha |
| 6 | 25 November 2026 | model kerawanan P5 dijalankan ulang di Aceh Utara dan diuji dengan genangan Senyar | AUC 0,782, tapi elevasi sendiri lebih baik (0,871), jarak dari air dan TPI setara menebak |
| 7 | 27 November 2026 | genangan lama dibandingkan dengan musim hujan 2022 sampai 2024 dan kemarau 2025 | 42,4% berair berulang, 656 ha tidak pernah berair, genangan banjir tertahan 656 sampai 1.784 ha |
| 8 | 29 November 2026 | proposal diperbarui dengan hasil minggu 1 sampai 7 | judul dan batasan area dikoreksi, rumusan masalah 5 sampai 8 ditambahkan |
| 9 | 2 Desember 2026 | model kerawanan berbobot data (regresi logistik dan random forest) dengan partisi blok spasial | AUC random forest 0,935 terhadap harkat P5 0,782 dan elevasi 0,886; optimisme partisi acak hanya +0,011 sampai +0,017 |
| 10 | 8 Desember 2026 | average precision (luas kurva precision-recall) ditambahkan ke model kerawanan | AP random forest 0,715 terhadap prevalensi 0,160; regresi logistik tidak lagi unggul atas elevasi saja; optimisme partisi acak +0,037 sampai +0,071 |
| 11 | 8 Desember 2026 | draft artikel Bab 1 sampai 5 dari hasil minggu 1 sampai 10 | fokus pada model kerawanan berbobot data, peta genangan sebagai label; 5 tabel, 5 gambar, 27 rujukan |

---

## 22 Oktober 2026, Proposal dan Notebook Preprocessing

Notebook `notebook/pratubes-banjir-senyar.ipynb` mengerjakan pencarian scene, konversi dB, perbandingan filter speckle, Otsu, change detection, masking, morfologi, penggabungan dua orbit, dan validasi dengan MNDWI Sentinel-2. semua data dibaca dari Planetary Computer tanpa akun GEE

Hasilnya 27.285 ha genangan baru pada 27 sampai 28 November 2025, 85% di lahan pertanian. terhadap Sentinel-2 29 November: OA 0,886, kappa 0,711, presisi 0,905, recall 0,697

## 29 Oktober 2026, Uji Sensitivitas Parameter

Notebook `notebook/sensitivitas-parameter.ipynb` menjalankan ulang pipeline dengan 27 kombinasi: ambang selisih (-2, -3, -4 dB), MMU (5, 10, 20 piksel), dan filter (Lee 5x5, Lee 7x7, median 5x5). data dibaca dari cache, jadi tidak ada unduhan baru

| parameter diubah | rentang luas | perubahan dari dasar |
| --- | --- | --- |
| ambang selisih -2 sampai -4 dB | 26.888 sampai 27.467 ha | 2,1% |
| MMU 5 sampai 20 piksel | 26.955 sampai 27.439 ha | 1,8% |
| filter Lee 5x5, Lee 7x7, median 5x5 | 27.285 sampai 29.748 ha | 9,0% |

![sensitivitas](../gambar/07-sensitivitas-parameter.png)

Ambang selisih dan MMU hampir tidak menggeser hasil, jadi nilai di notebook utama aman dipertahankan. filter yang paling menentukan. median 5x5 memberi luas sekitar 9% lebih besar dengan presisi terhadap Sentinel-2 yang sama (0,911 dan 0,913) dan recall lebih tinggi (0,635 dan 0,589), jadi alasan memilih Lee 7x7 di notebook utama perlu ditinjau ulang. notebook utama belum diubah karena referensi MNDWI memakai band SWIR 20 m yang juga tidak bisa melihat pematang sempit

## 4 November 2026, Durasi Genangan

Notebook `notebook/durasi-genangan.ipynb` menerapkan pipeline yang sama ke empat scene Desember 2025 dari tiap orbit (3, 9, 15, 21 Desember untuk orbit 41 dan 4, 10, 16, 22 Desember untuk orbit 143), dengan ambang Otsu tanggal saat banjir. luas di tanggal saat banjir sama dengan notebook utama, 27.285 ha

| durasi | luas (ha) | persen |
| --- | ---: | ---: |
| kurang dari 6 hari | 18.707 | 68,6% |
| 6 sampai 11 hari | 3.782 | 13,9% |
| 12 sampai 17 hari | 709 | 2,6% |
| 18 sampai 23 hari | 989 | 3,6% |
| 24 hari atau lebih | 3.098 | 11,4% |

![durasi](../gambar/09-peta-durasi-genangan.png)

Genangan surut cepat, enam hari sesudah banjir luasnya tinggal sekitar 30%. yang bertahan 24 hari atau lebih hampir semuanya lahan pertanian dan berbentuk petak persegi dekat pesisir. belum bisa dipastikan apakah itu genangan banjir yang tertahan atau petak sawah dan tambak yang memang sengaja digenangi, radar saja tidak bisa membedakannya. luas sempat naik lagi pada 15 sampai 16 Desember, kemungkinan dari hujan susulan atau pengairan sawah

## 11 November 2026, Luas Genangan per Kecamatan

Notebook `notebook/luas-per-kecamatan.ipynb` membagi peta genangan dan peta durasi ke kecamatan memakai batas GADM 4.1 level 3. poligon dirasterisasi ke grid 20 m yang sama dengan citra, lalu luas dihitung per nomor kecamatan. gabungan dua orbit menutup seluruh kotak kajian, jadi tidak perlu koreksi cakupan radar. tabel lengkapnya ada di `luas-genangan-per-kecamatan.csv`

| kabupaten/kota | tergenang (ha) | persen luas di kotak |
| --- | ---: | ---: |
| Aceh Utara | 23.263 | 11,4% |
| Lhokseumawe | 849 | 6,1% |
| Aceh Timur | 3.141 | 11,1% |
| Bener Meriah | 5 | 0,0% |

![per kecamatan](../gambar/10-peta-genangan-per-kecamatan.png)

Kotak kajian ternyata ikut memotong sebagian Aceh Timur, dan 11,5% genangan ada di sana, terutama Madat (1.651 ha). judul dan angka di proposal masih menyebut seluruh 27.285 ha sebagai Aceh Utara dan Lhokseumawe, jadi perlu dikoreksi

Empat kecamatan teratas, Baktiya (4.194 ha), Lhoksukon (3.759 ha), Tanah Jambo Aye (2.427 ha), dan Baktiya Barat (2.236 ha), mencakup 46% genangan. persentase tertinggi ada di Syamtalira Aron (46,1%). genangan 24 hari atau lebih banyak di kecamatan pesisir, Baktiya sendiri 1.208 ha atau 39% dari seluruh genangan yang bertahan lama, jadi dugaan tambak dan sawah berair makin kuat. Lhokseumawe kecil angkanya karena kawasan terbangun tidak terdeteksi radar (double bounce), bukan karena kota tidak banjir

Batas GADM bukan batas resmi BPS terbaru dan garis pantainya kasar, jadi angka ini untuk perbandingan antar kecamatan saja

## 18 November 2026, Genangan Lama dan Tahun Sebelumnya

Notebook `notebook/genangan-lama-vs-2024.ipynb` memeriksa 3.098 ha genangan yang bertahan 24 hari atau lebih dengan empat scene Sentinel-1A per orbit pada musim yang sama tahun 2024 (20 November sampai 2 Januari). ambang Otsu per orbit dari 2025 dipakai lagi karena orbit dan geometrinya sama. sebagai pembanding dipakai genangan singkat (kurang dari 6 hari) dan sawah yang tidak tergenang

| kelompok | rata-rata frekuensi berair 2024 |
| --- | ---: |
| genangan lama | 39,5% |
| genangan singkat | 22,8% |
| sawah tidak tergenang | 9,7% |

![2024 vs 2025](../gambar/13-genangan-lama-vs-2024.png)

Dari 3.098 ha genangan lama, 1.483 ha (47,9%) berair di minimal dua dari empat scene 2024, 481 ha di satu scene, dan 1.134 ha tidak pernah. petak persegi dekat pesisir terlihat berair juga di 2024, jadi kemungkinan besar tambak atau sawah yang diairi untuk musim tanam dan kebetulan masih kering pada citra sebelum banjir. kelompok genangan lama di bagian barat hampir tidak berair di 2024, jadi lebih mungkin genangan banjir yang tertahan

Artinya angka 3.098 ha di minggu durasi terlalu besar untuk genangan banjir yang bertahan lama, perkiraan yang lebih masuk akal sekitar 1.100 sampai 1.600 ha. angka ini masih kasar karena baru satu tahun pembanding dan Desember 2024 sendiri cukup basah, genangan singkat di 2024 berair 23% sampai 27%

## 25 November 2026, Model Kerawanan P5 dan Genangan Senyar

Notebook `notebook/kerawanan-p5-vs-genangan.ipynb` menjalankan ulang model harkat kerawanan dari P5 Task IV (jarak dari air, elevasi, TPI, NDVI, ambang Tabel 4 dan Tabel 5) di kotak kajian, memakai komposit median Landsat 8 dan 9 tahun 2024 dan NASADEM. hasilnya dibandingkan dengan peta genangan 27 sampai 28 November 2025

| kelas kerawanan | luas (ha) | % kelas tergenang | % dari genangan |
| --- | ---: | ---: | ---: |
| 1 | 39.403 | 0,5% | 0,7% |
| 2 | 85.367 | 10,6% | 33,2% |
| 3 | 48.392 | 31,8% | 56,4% |
| 4 | 6.054 | 43,9% | 9,7% |
| 5 | 123 | 3,5% | 0,0% |

![P5 vs genangan](../gambar/15-tergenang-per-harkat.png)

Model searah dengan kenyataan, AUC skor jumlahnya 0,782. tapi kelas 4 dan 5 hanya menangkap 9,7% genangan, dan kalau batasnya diturunkan ke kelas 3 presisinya tinggal 0,330. dari empat variabel hanya elevasi yang berguna, AUC-nya sendiri 0,871, lebih tinggi dari gabungan keempatnya. jarak dari air (0,490) dan TPI (0,512) setara menebak, karena sungai di sini terlalu sempit untuk NDWI Landsat dan dataran rendahnya terlalu datar untuk TPI. NDVI (0,654) polanya terbalik di ujung, NDVI rendah isinya bangunan dan pantai yang memang tidak terlihat tergenang oleh radar

Penjumlahan dengan bobot sama membuat tiga variabel lemah meratakan sinyal elevasi. ini menguatkan catatan di laporan P5 soal ambang jarak 200 m dan ambang TPI yang terlalu halus, sekarang dengan bukti dari banjir nyata

Rencana berikutnya: menambah tahun pembanding 2022 dan 2023 untuk genangan lama, dan mencoba model kerawanan dengan bobot dari data (misalnya regresi logistik atau Random Forest) sebagai pembanding harkat P5

## 27 November 2026, Genangan Lama dari Beberapa Musim

Notebook `notebook/genangan-lama-multi-musim.ipynb` memperluas pemeriksaan minggu 18 November. genangan 24 hari atau lebih dibandingkan dengan empat periode, masing masing empat scene per orbit: musim hujan 2022, 2023, 2024 (akhir November sampai awal Januari) dan kemarau 2025 (Juli sampai Agustus). dua scene sempat gagal diunduh karena tile kosong dari server, jadi notebook sekarang mengulang unduhan sampai tiga kali

| kelompok | hujan 2022 | hujan 2023 | hujan 2024 | kemarau 2025 |
| --- | ---: | ---: | ---: | ---: |
| genangan lama | 26,9% | 32,0% | 39,5% | 18,1% |
| genangan singkat | 9,3% | 11,3% | 22,8% | 16,2% |
| sawah tidak tergenang | 9,1% | 8,7% | 9,7% | 6,5% |

![kategori genangan lama](../gambar/17-kategori-genangan-lama.png)

Dari 3.098 ha genangan lama, 586 ha berair juga di kemarau, 728 ha berair di minimal dua musim hujan tapi kering di kemarau, 1.128 ha hanya sekali berair, dan 656 ha tidak pernah berair. jadi 42,4% punya pola berair berulang, lebih kecil dari perkiraan 47,9% minggu lalu karena musim hujan 2024 ternyata paling basah dari ketiganya. perkiraan genangan banjir yang benar benar tertahan sekarang 656 sampai 1.784 ha

Pemisahan tambak dan sawah lewat kemarau tidak berhasil penuh. Juli sampai Agustus kemungkinan musim tanam gadu, jadi sawah yang ditanam dua kali setahun ikut berair, dan WorldCover juga tidak memisahkan tambak dari sawah. kategori pertama lebih tepat dibaca "berair di dua musim tanam atau tambak"

Rencana berikutnya: memperbaiki proposal yang masih menyebut seluruh 27.285 ha sebagai Aceh Utara dan Lhokseumawe, lalu kalau waktunya cukup mencoba model kerawanan dengan bobot dari data sebagai pembanding harkat P5

## 29 November 2026, Pembaruan Proposal

`proposal-pratubes.md` diperbarui jadi draft kedua. judul sekarang menyebut Aceh Utara, Lhokseumawe, dan sebagian Aceh Timur, karena 11,5% genangan ada di Aceh Timur. batasan area menjelaskan bahwa kotak kajian tidak mengikuti batas administrasi

Rumusan masalah ditambah empat pertanyaan yang sudah dikerjakan: durasi genangan, luas per kecamatan, asal genangan yang bertahan lama, dan uji model kerawanan P5. tabel data dan metode ditambah sumber dan tahap yang dipakai sejak 29 Oktober (deret Sentinel-1 2022 sampai 2025, Landsat 2024, NASADEM, GADM). bagian hasil sekarang memuat ringkasan keenam analisis lanjutan, termasuk koreksi alasan pemilihan filter Lee 7x7 dari uji sensitivitas

Rencana berikutnya: model kerawanan dengan bobot dari data (regresi logistik) sebagai pembanding harkat P5, sambil menunggu ketentuan tubes

## 2 Desember 2026, Model Kerawanan Berbobot Data

Notebook `notebook/kerawanan-berbobot-data.ipynb` melatih regresi logistik dan random forest dengan empat variabel P5 dalam nilai aslinya, label genangan Senyar, dan area uji yang sama dengan minggu 25 November tanpa kawasan terbangun (174.402 ha). rancangannya sama dengan rencana di laporan Metodologi Penelitian: empat skema partisi (acak, blok 1, 2, 4 km dengan pita penyangga 200 m) dan lima seed, total 40 run pelatihan. `scikit-learn` ditambahkan ke `pyproject.toml` untuk ini

| model | AUC blok uji 2 km | F1 |
| --- | ---: | ---: |
| B1 harkat P5 | 0,776 sampai 0,788 | 0,154 sampai 0,171 |
| B2 elevasi saja | 0,879 sampai 0,892 | 0,486 sampai 0,634 |
| M1 regresi logistik | 0,902 sampai 0,914 | 0,560 sampai 0,702 |
| M2 random forest | 0,928 sampai 0,940 | 0,594 sampai 0,718 |

![perbandingan model](../gambar/18-rq1-perbandingan-model.png)

Random forest mengungguli model harkat (+0,149 sampai +0,159) dan elevasi saja (+0,036 sampai +0,056) di kelima seed dengan bootstrap per blok dan koreksi Holm. regresi logistik juga unggul, tapi selisihnya terhadap elevasi saja tipis (+0,015 sampai +0,029, satu seed intervalnya masih memuat nol)

Partisi acak hanya sedikit lebih optimistis dari partisi blok: +0,011 (2 km) dan +0,017 (4 km) untuk random forest, dan tidak signifikan untuk regresi logistik. urutan model tidak berubah di semua skema, tapi partisi acak menyembunyikan variasi antar wilayah uji (simpangan baku 0,000 dibandingkan 0,004 sampai 0,007)

Elevasi paling berpengaruh, disusul NDVI dan jarak dari air, sedangkan TPI hampir nol dan bisa dibuang tanpa menurunkan AUC. jarak dari air yang sendirian setara menebak ternyata berguna di random forest, jadi hubungannya dengan genangan tidak searah dan tidak bisa ditangkap harkat yang naik terus

Hasil ini sekaligus menjadi hasil eksperimen utama untuk laporan Metodologi Penelitian

Rencana berikutnya: menguji model ini pada banjir Aceh Utara Oktober 2022 sebagai uji lintas kejadian

## 8 Desember 2026, Average Precision

Hanya 15,6% area uji yang tergenang, jadi AUC ikut menilai urutan di antara piksel kering yang jumlahnya jauh lebih banyak. notebook `kerawanan-berbobot-data.ipynb` sekarang juga menghitung average precision (AP), yaitu luas di bawah kurva precision-recall, dengan uji yang sama seperti AUC (bootstrap blok untuk perbandingan model, Wilcoxon untuk skema partisi). tidak ada model yang dilatih ulang, karena peluang tiap piksel uji sudah tersimpan dari 40 run sebelumnya

| model | AP blok uji 2 km (rata rata ± simpangan baku 5 seed) |
| --- | ---: |
| model acak (prevalensi) | 0,160 |
| B1 harkat P5 | 0,335 ± 0,047 |
| B2 elevasi saja | 0,529 ± 0,076 |
| M1 regresi logistik | 0,548 ± 0,070 |
| M2 random forest | 0,715 ± 0,020 |

![average precision](../gambar/21-average-precision.png)

Random forest tetap unggul atas kedua baseline di kelima seed, dengan jarak yang lebih lebar dari AUC (+0,085 sampai +0,269 terhadap elevasi saja). regresi logistik masih unggul atas harkat P5, tapi tidak lagi atas elevasi saja: tidak ada seed yang menolak H0, padahal dengan AUC 4 dari 5 seed menolak. pada recall rendah, elevasi saja justru lebih presisi

Optimisme partisi acak untuk random forest naik jadi +0,037 (2 km) dan +0,071 (4 km), sekitar tiga sampai empat kali selisih AUC, keduanya signifikan (p = 0,031). kesimpulan untuk random forest tidak berubah, tapi AP menunjukkan bahwa sebagian perbedaan tersamar bila hanya AUC yang dilaporkan, dan keunggulan regresi logistik atas elevasi saja ternyata bergantung pada metrik

Rencana berikutnya: menyusun draft artikel Bab 1 sampai 5 dari hasil minggu 1 sampai 10

## 8 Desember 2026, Draft Artikel

Draft pertama artikel ada di `draft-artikel.md`, dengan salinan Word `draft-artikel.docx` yang dibuat dengan pandoc. alurnya mengikuti arahan coaching: pendahuluan (masalah, solusi peneliti sebelumnya, celah, usulan, RQ dan hipotesis), tinjauan pustaka dengan tabel baseline, metode, hasil dan pembahasan, lalu kesimpulan

Fokus artikel dipilih pada model kerawanan berbobot data, karena bagian ini yang punya baseline dan uji statistik. peta genangan, validasi Sentinel-2, dan uji sensitivitas masuk ke metode dan subbab hasil pertama sebagai sumber label. durasi genangan, luas per kecamatan, dan genangan yang bertahan lama tidak dimasukkan, dan bisa menjadi naskah terpisah

Yang masih perlu dilengkapi: afiliasi, rujukan contoh pemetaan kerawanan berbasis skoring di Indonesia dan sumber asli Tabel 4 dan 5 modul P5, verifikasi halaman Holm (1979), serta membaca naskah lengkap enam rujukan yang baru dicek dari abstraknya

Rencana berikutnya: revisi sesudah coaching, lalu uji lintas kejadian pada banjir Aceh Utara Oktober 2022 bila waktu masih ada
