# Draft Proposal Topik Pra-Tubes

Pemetaan Genangan Banjir Pasca-Siklon Senyar di Aceh Utara, Lhokseumawe, dan Sebagian Aceh Timur dari Citra Sentinel-1 SAR Menggunakan Filter Speckle, Thresholding Otsu, dan Change Detection

| | |
| --- | --- |
| nama | Fathin Y |
| NIM | 241524041 |
| kelas | 3B |
| mata kuliah | Pengolahan Citra Digital, semester 5 |
| status | draft kedua, diperbarui 29 November 2026, masih menunggu ketentuan tubes diumumkan |
| notebook utama | `p6-pratubes-22102026/notebook/pratubes-banjir-senyar.ipynb` |
| notebook lanjutan | `sensitivitas-parameter`, `durasi-genangan`, `luas-per-kecamatan`, `genangan-lama-vs-2024`, `kerawanan-p5-vs-genangan`, `genangan-lama-multi-musim` |
| log mingguan | `p6-pratubes-22102026/docs/progress.md` |

Perubahan dari draft pertama (22 Oktober 2026): judul dan batasan area dikoreksi karena 11,5% genangan ternyata ada di Aceh Timur, rumusan masalah ditambah empat pertanyaan yang sudah dikerjakan, dan hasil enam analisis lanjutan dimasukkan ke bagian hasil

---

## Latar Belakang

Siklon tropis Senyar terbentuk di Selat Malaka pada malam 25 ke 26 November 2025 dan mendarat di Sumatra keesokan harinya (EU Space, 2025). sampai 28 November, BNPB mencatat 174 korban meninggal dan 79 orang hilang di Aceh, Sumatera Utara, dan Sumatera Barat. di Lhokseumawe sendiri tercatat satu korban meninggal dan tiga orang hilang (Investortrust, 2025)

Citra Sentinel-2 tanggal 29 November 2025 memperlihatkan kota Lhoksukon dan Panton Labu di Aceh Utara dikelilingi air (EU Space, 2025), tapi citra optik seperti ini hanya bisa dipakai kalau langit cerah, sementara selama siklon wilayah ini hampir selalu tertutup awan. Sentinel-1 membawa radar C-band yang tembus awan dan tetap merekam di malam hari. permukaan air yang tenang memantulkan sinyal radar menjauh dari sensor, jadi air tampak gelap di citra, dan sifat ini yang dipakai untuk memisahkan genangan dari daratan

Pendekatan ini sudah dipakai di wilayah yang sama. Budiarto dan Bioresita (2023) memetakan banjir Aceh Utara Oktober 2022 dari Sentinel-1 polarisasi VH dengan change detection di Google Earth Engine, hasilnya 12.331 ha pada 8 Oktober dan 6.070 ha pada 20 Oktober dengan akurasi 97% dan 98%. Tiwari dkk. (2020) memakai thresholding Otsu pada Sentinel-1 untuk banjir Kerala 2018 dengan akurasi keseluruhan 94,3% dan 94,1%. Untuk kejadian Senyar, Mulyani dkk. (2026) memadukan genangan Sentinel-1 dengan data lahan baku sawah dan mendapat sekitar 102.189 ha sawah terdampak di Aceh bagian timur dan Sumatera Utara

Ketiga penelitian tersebut berfokus pada hasil akhir berupa luas genangan. Pilihan di tahap preprocessing, misalnya filter speckle yang dipakai dan cara menentukan ambang, jarang dibandingkan secara terkur, padahal pilihan ini yang menentukan bentuk histogram dan akhirnya luas genangan. Sebagian besar juga dikerjakan di Google Earth Engine atau ArcGIS. Penelitian ini mengerjakan seluruh tahap dengan Python (OpenCV, scikit-image) dan data terbuka dari Microsoft Planetary Computer, jadi setiap operasi pengolahan citra ditulis dan bisa diperiksa langusng

Topik ini juga menyambung ke dua klaster dari daftar topik awal: klaster 4 menyebut pariwisata Lhokseumawe yang lesu pasca bencana, dan klaster 1 menyoroti ketahanan pangan, di sini dalam bentuk sawah yang tergenang. selain itu, model kerawanan banjir dari praktikum P5 bisa diuji langsung dengan kejadian banjir nyata ini

## Rumusan Masalah

Pertanyaan 1 sampai 4 berasal dari draft pertama, pertanyaan 5 sampai 8 ditambahkan sesudah analisis lanjutan:

1. Filter speckle mana yang paling baik memisahkan air dan bukan air pada citra VV Sentinel-1 di lokasi ini, diukur dengan ENL (equivalent number of looks) dan rasio varians antar kelas Otsu (η)? seberapa besar pengaruh filter, ambang selisih, dan MMU (minimum mapping unit) terhadap luas genangan?
2. Berapa luas genangan baru pada 27 sampai 28 November 2025 di area studi, hasil gabungan thresholding Otsu, change detection, masking, dan operasi morfologi?
3. Seberapa sesuai peta air dari Sentinel-1 dengan peta air dari MNDWI Sentinel-2 tanggal 29 November 2025 pada piksel yang bebas awan?
4. Tutupan lahan apa yang paling luas tergenang?
5. Berapa lama genangan bertahan, dilihat dari deret Sentinel-1 sampai 22 Desember 2025?
6. Kecamatan mana yang paling luas tergenang?
7. Genangan yang bertahan 24 hari atau lebih itu sisa banjir, atau petak sawah dan tambak yang memang biasa berair di musim ini?
8. Seberapa baik model kerawanan banjir berbasis harkat dari praktikum P5 memprediksi genangan Senyar?

## Batasan

- Area studi berupa bounding box 96,95° sampai 97,55° BT dan 4,85° sampai 5,25° LU (sekitar 66 x 44 km), mencakup Lhokseumawe sampai Panton Labu. kotak ini tidak mengikuti batas administrasi, jadi ikut memotong sebagian Aceh Timur di timur dan Bener Meriah di selatan, sementara sebagian kecil Aceh Utara di selatan terpotong
- Citra utama Sentinel-1 RTC polarisasi VV dan VH resolusi 20 m. dua pasang orbit dipakai karena tidak ada satu orbit yang menutup seluruh area studi pada 27 sampai 28 November: orbit 41 (15 dan 27 November) di bagian barat, orbit 143 (16 dan 28 November) di bagian timur. gabungan keduanya menutup seluruh kotak
- Fokus tugas ini sampai tahap preprocessing dan peta genangan berbasis aturan (rule based). tidak ada training model
- Validasi memakai Sentinel-2 karena tidak ada data lapangan, jadi angka kesesuaian bukan akurasi lapangan
- Luas per kecamatan memakai batas GADM 4.1, bukan batas resmi BPS terbaru, jadi cocok untuk perbandingan antar kecamatan, belum untuk angka resmi

## Data

| data | sumber | resolusi | kegunaan |
| --- | --- | --- | --- |
| Sentinel-1 RTC, VV dan VH, November sampai Desember 2025 | Planetary Computer, `sentinel-1-rtc` | 10 m, dibaca 20 m | citra sebelum dan saat banjir, deret durasi genangan |
| Sentinel-1 RTC, musim hujan 2022 sampai 2024 dan kemarau 2025 | Planetary Computer, `sentinel-1-rtc` | 10 m, dibaca 20 m | pembanding pola berair musiman, empat scene per orbit per periode |
| Sentinel-2 L2A | Planetary Computer, `sentinel-2-l2a` | 10 sampai 20 m | validasi MNDWI, 29 November 2025 |
| Landsat 8 dan 9 Collection 2 L2, 2024 | Planetary Computer, `landsat-c2-l2` | 30 m, dibaca 20 m | NDWI dan NDVI untuk model kerawanan P5 |
| ESA WorldCover 2021 v200 | Planetary Computer, `esa-worldcover` | 10 m | mask air permanen, luas per tutupan lahan |
| Copernicus DEM GLO-30 | Planetary Computer, `cop-dem-glo-30` | 30 m | mask lereng |
| NASADEM | Planetary Computer, `nasadem` | 30 m | elevasi dan TPI untuk model kerawanan P5, pengganti SRTM di modul |
| GADM 4.1 level 3 | gadm.org | vektor | batas kecamatan |

Semua data raster dibaca lewat API STAC dengan `pystac-client` dan `odc-stac`, tanpa akun Google Earth Engine. catatan: halaman koleksi `sentinel-1-rtc` menyebut akun Planetary Computer diperlukan, tapi sampai 29 November 2026 data masih terbaca tanpa akun. beberapa kali server mengembalikan tile kosong saat mengunduh, jadi notebook terakhir mengulang unduhan sampai tiga kali

## Metode

| tahap | operasi | alat |
| --- | --- | --- |
| 1. pencarian scene | filter STAC per tanggal dan orbit relatif, hitung cakupan area studi | `pystac-client`, `shapely` |
| 2. pembacaan dan resampling | 10 m ke 20 m dengan rata rata 2x2 (multilook), grid UTM 47N yang sama untuk semua data | `odc-stac` |
| 3. konversi radiometrik | linear ke desibel, `10·log10(γ0)`, mask no-data | `numpy` |
| 4. filter speckle | perbandingan mean, gaussian, median, Lee 5x5 dan Lee 7x7, diukur dengan ENL dan η Otsu | `cv2` |
| 5. thresholding | Otsu pada histogram VV citra saat banjir di luar air permanen, ambang yang sama dipakai untuk citra sebelum banjir di orbit yang sama | `skimage.filters.threshold_otsu` |
| 6. change detection | selisih dB saat dikurangi sebelum, genangan baru jika selisih < -3 dB dan bukan air sebelumnya | `numpy` |
| 7. masking | air permanen (WorldCover kelas 80) dan lereng > 5° dari DEM yang dihaluskan rata rata 9x9 | `cv2`, `numpy` |
| 8. morfologi | opening 3x3, connected component, buang komponen < 10 piksel (0,4 ha) | `cv2` |
| 9. penggabungan orbit | orbit 41 diutamakan, sisanya orbit 143, irisan dipakai untuk uji konsistensi | `numpy` |
| 10. validasi | MNDWI Sentinel-2 + Otsu di piksel cerah (SCL), confusion matrix, OA, kappa, F1 | `numpy` |
| 11. luas per tutupan lahan | luas genangan per kelas WorldCover | `numpy` |
| 12. uji sensitivitas | 27 kombinasi: filter (Lee 5x5, Lee 7x7, median 5x5) x ambang selisih (-2, -3, -4 dB) x MMU (5, 10, 20 piksel) | `numpy`, `cv2` |
| 13. durasi genangan | tahap 3 sampai 8 diulang untuk empat scene Desember tiap orbit dengan ambang Otsu tanggal banjir, durasi = jumlah scene berurutan yang masih tergenang | `numpy` |
| 14. luas per kecamatan | rasterisasi poligon GADM ke grid 20 m, luas dihitung per nomor kecamatan | `rasterio`, `pyproj`, `shapely` |
| 15. pola berair musiman | frekuensi berair tiap piksel di musim hujan 2022 sampai 2024 dan kemarau 2025, dengan ambang yang sama | `numpy` |
| 16. uji model kerawanan P5 | jarak dari air, elevasi, TPI, dan NDVI diharkat sesuai Tabel 4 dan 5 modul P5, lalu dibandingkan dengan peta genangan lewat presisi, recall, dan AUC | `cv2`, `numpy` |

Filter Lee (Lee, 1980) dipilih sebagai kandidat utama karena bobotnya bergantung pada statistik lokal: di area homogen piksel diganti rata rata tetangga, di tepi objek nilai asli dipertahankan. Otsu (1979) dipilih karena ambang dihitung dari histogram citra itu sendiri, jadi tidak perlu ambang tetap yang belum tentu cocok untuk tanggal dan orbit lain. MNDWI (Xu, 2006) dipakai untuk validasi karena memakai band SWIR yang lebih peka terhadap air terbuka dibanding NDWI

## Hasil Sementara

Semua notebook sudah dijalankan penuh dengan data asli. tiap bagian di bawah merujuk ke notebook dan tanggal log di `progress.md`

### Peta genangan dan validasi (22 Oktober)

| tahap | hasil |
| --- | --- |
| filter speckle | ENL naik dari 19,65 (tanpa filter) ke 155,42 (Lee 7x7). η tertinggi median 5x5 (0,830), yang dipakai Lee 7x7 (η 0,775) |
| Otsu citra saat banjir, VV | -12,2 dB (orbit 41) dan -12,8 dB (orbit 143), η 0,77 dan 0,79 |
| Otsu citra sebelum banjir, VV | -8,1 dan -8,6 dB dengan η 0,46 dan 0,44. histogramnya satu puncak, ambang ini tidak dipakai |
| genangan baru gabungan | 27.285 ha, 23.162 ha (85%) di lahan pertanian |
| konsistensi dua orbit | IoU 0,51 di irisan 73.576 ha |
| validasi Sentinel-2, 145.523 ha piksel cerah | OA 0,886, kappa 0,711, presisi 0,905, recall 0,697, F1 0,787 |

![peta genangan](../gambar/06-peta-genangan.png)

Tiga temuan dari tahap ini:

1. Otsu selalu mengembalikan satu ambang walau histogramnya tidak punya dua puncak. di citra sebelum banjir ambangnya jatuh di dalam puncak daratan dan membelah daratan jadi dua kelompok. masalah ini baru terlihat sesudah histogram dan η diperiksa, dari peta saja tidak kelihatan. solusinya memakai ambang citra saat banjir untuk kedua tanggal di orbit yang sama
2. Recall 0,697 berarti sekitar 30% air yang terlihat di Sentinel-2 terlewat. dari air yang hanya terdeteksi Sentinel-2, 46,7% ada di kelas pohon dan 35,9% di lahan pertanian, dan kelas terbangun hanya 16 ha tergenang padahal Lhoksukon terlihat dikelilingi air. ketiganya mengarah ke double bounce di genangan bervegetasi dan permukimann
3. WorldCover 2021 memberi label air permanen pada kawasan tambak di pesisir timur, jadi genangan di kawasan itu tidak terhitung. sebaliknya waduk di bagian selatan kotak studi tidak ada di WorldCover tapi tetap tidak terdeteksi sebagai genangan, karena sudah gelap di citra sebelum banjir. syarat bukan air sebelumnya ternyata ikut menutupi kekurangan mask

### Sensitivitas parameter (29 Oktober)

| parameter diubah | perubahan luas dari dasar |
| --- | --- |
| ambang selisih -2 sampai -4 dB | 578 ha (2,1%) |
| MMU 5 sampai 20 piksel | 484 ha (1,8%) |
| filter Lee 5x5, Lee 7x7, median 5x5 | 2.464 ha (9,0%) |

Ambang selisih dan MMU hampir tidak menggeser hasil, filter yang paling menentukan. median 5x5 memberi luas sekitar 9% lebih besar dengan presisi genangan baru terhadap Sentinel-2 yang sama (0,911 dan 0,913) dan recall lebih tinggi (0,635 dan 0,589), F1 naik dari 0,716 ke 0,749. jadi alasan di draft pertama bahwa median "menghapus pematang sehingga genangan melebar secara palsu" tidak didukung data ini. notebook utama belum diganti ke median karena band SWIR yang dipakai MNDWI beresolusi 20 m dan juga tidak bisa melihat pematang sempit, jadi referensinya sendiri condong ke filter yang halus

### Durasi genangan (4 November)

| durasi | luas (ha) | persen |
| --- | ---: | ---: |
| kurang dari 6 hari | 18.707 | 68,6% |
| 6 sampai 11 hari | 3.782 | 13,9% |
| 12 sampai 17 hari | 709 | 2,6% |
| 18 sampai 23 hari | 989 | 3,6% |
| 24 hari atau lebih | 3.098 | 11,4% |

Genangan surut cepat. enam hari sesudah banjir luasnya tinggal 28% di orbit 41 dan 32% di orbit 143. luas sempat naik lagi pada 15 sampai 16 Desember, kemungkinan dari hujan susulan atau pengairan sawah. yang bertahan 24 hari atau lebih hampir semuanya petak persegi di lahan pertanian dekat pesisir, dan asalnya diperiksa lagi di dua analisis berikutnya

### Luas per kecamatan (11 November)

| kabupaten/kota | tergenang (ha) | persen luas di kotak |
| --- | ---: | ---: |
| Aceh Utara | 23.263 | 11,4% |
| Lhokseumawe | 849 | 6,1% |
| Aceh Timur | 3.141 | 11,1% |
| Bener Meriah | 5 | 0,0% |

![per kecamatan](../gambar/10-peta-genangan-per-kecamatan.png)

Empat kecamatan teratas, Baktiya (4.194 ha), Lhoksukon (3.759 ha), Tanah Jambo Aye (2.427 ha), dan Baktiya Barat (2.236 ha), mencakup 46% genangan. persentase tertinggi ada di Syamtalira Aron (46,1% luasnya). Lhokseumawe kecil angkanya karena kawasan terbangun tidak terdeteksi radar, bukan karena kota tidak banjir. hasil ini juga yang membuat judul draft pertama dikoreksi

### Genangan yang bertahan lama (18 dan 27 November)

3.098 ha genangan 24 hari atau lebih dibandingkan dengan musim yang sama di tiga tahun sebelumnya dan dengan kemarau 2025, masing masing empat scene per orbit

| kategori | luas (ha) | persen |
| --- | ---: | ---: |
| berair juga di kemarau 2025 | 586 | 18,9% |
| berair di minimal dua musim hujan, kering di kemarau | 728 | 23,5% |
| hanya sekali berair di musim hujan | 1.128 | 36,4% |
| tidak pernah berair di empat periode | 656 | 21,2% |

![kategori genangan lama](../gambar/17-kategori-genangan-lama.png)

Sekitar 42,4% punya pola berair yang berulang, kemungkinan besar tambak atau sawah yang diairi, dan kebetulan masih kering pada citra sebelum banjir 15 sampai 16 November. genangan banjir yang benar benar tertahan diperkirakan 656 sampai 1.784 ha, bukan 3.098 ha. musim hujan 2024 ternyata paling basah dari ketiganya, jadi perkiraan dari satu tahun saja (47,9% di analisis 18 November) terlalu besar. kemarau 2025 belum bisa memisahkan tambak dari sawah, kemungkinan karena Juli sampai Agustus juga musim tanam

### Uji model kerawanan P5 (25 November)

| kelas kerawanan | luas (ha) | % kelas tergenang | % dari genangan |
| --- | ---: | ---: | ---: |
| 1 | 39.403 | 0,5% | 0,7% |
| 2 | 85.367 | 10,6% | 33,2% |
| 3 | 48.392 | 31,8% | 56,4% |
| 4 | 6.054 | 43,9% | 9,7% |
| 5 | 123 | 3,5% | 0,0% |

Model P5 searah dengan kenyataan (AUC 0,782), tapi sebagai peta prediksi lemah: kelas 4 dan 5 hanya menangkap 9,7% genangan, dan kalau batasnya diturunkan ke kelas 3 presisinya tinggal 0,330. dari empat variabel hanya elevasi yang membawa informasi, AUC-nya sendiri 0,871, lebih tinggi dari gabungan keempatnya. jarak dari air (0,490) dan TPI (0,512) setara menebak di dataran rendah yang datar dengan sungai yang terlalu sempit untuk NDWI Landsat. penjumlahan dengan bobot sama membuat variabel yang lemah meratakan sinyal elevasi

## Pengembangan Berikutnya

Tiga arah lanjutan di draft pertama sudah dikerjakan (durasi, luas per kecamatan, uji model kerawanan), ditambah uji sensitivitas dan pemeriksaan pola musiman. yang belum:

| arah | isi | butuh training |
| --- | --- | --- |
| model kerawanan berbobot data | regresi logistik dengan variabel yang sama seperti P5, dibandingkan dengan AUC 0,782 model harkat | ya, ringan |
| pembanding filter yang lebih tajam | digitasi manual beberapa petak dari Sentinel-2 10 m untuk memutuskan Lee 7x7 atau median 5x5 | tidak |
| pemisahan tambak dan sawah | peta tambak atau kalender tanam setempat untuk kategori genangan yang berair berulang | tidak |
| klasifikasi klasik | Random Forest atau SVM dengan fitur VV, VH, rasio VV/VH, dan tekstur GLCM, label dari MNDWI Sentinel-2 di piksel cerah | ya, ringan |
| deep learning | segmentasi U-Net dilatih dengan dataset Sen1Floods11 (Bonafilia dkk., 2020) yang berisi 4.831 chip dari 11 kejadian banjir, lalu diuji di Aceh Utara, dengan hasil Otsu sebagai baseline | ya |

Kalau ketentuan tubes nanti tidak meminta training, hasil yang sudah ada sudah cukup sebagai analisis lanjutan, tinggal dirapikan jadi laporan. kalau meminta, model kerawanan berbobot data dan klasifikasi klasik paling realsitis dikerjakan sendiri karena labelnya sudah tersedia dari peta genangan dan Sentinel-2, tanpa digitasi manual

## Risiko

| risiko | dampak | rencana |
| --- | --- | --- |
| akses `sentinel-1-rtc` butuh akun | data tidak bisa dibaca | daftar akun Planetary Computer gratis, cache `.npz` di `data/` sudah tersimpan |
| tile kosong dari server saat unduh | notebook berhenti di tengah | unduhan diulang sampai tiga kali, scene yang berhasil disimpan di cache |
| genangan di permukiman | dinding bangunan dan air memantulkan sinyal balik ke sensor (double bounce), jadi permukiman tergenang tampak terang dan tidak terdeteksi | dicatat sebagai keterbatsan, angka kawasan terbangun dan Lhokseumawe dibaca sebagai batas bawah |
| genangan di bawah vegetasi | efek yang sama di sawah dan kebun yang tergenang | sama seperti di atas |
| jeda waktu validasi | Sentinel-2 29 November, Sentinel-1 27 dan 28 November | hasil validasi disebut kesesuaian, bukan akurasi |
| tambak dan sawah yang berair musiman | ikut terhitung genangan kalau kebetulan kering di citra sebelum banjir | dipisahkan lewat frekuensi berair di musim hujan 2022 sampai 2024 dan kemarau 2025 |

## Daftar Pustaka

Bonafilia, D., Tellman, B., Anderson, T., & Issenberg, E. (2020). Sen1Floods11: A georeferenced dataset to train and test deep learning flood algorithms for Sentinel-1. *2020 IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)*, 835-845. https://doi.org/10.1109/CVPRW50498.2020.00113

Budiarto, F. A., & Bioresita, F. (2023). Pemanfaatan citra Sentinel-1 SAR dan metode change detection approach untuk analisis sebaran spasial wilayah banjir dan area terdampak (studi kasus: banjir Kabupaten Aceh Utara 2022). *JGISE: Journal of Geospatial Information Science and Engineering*, 6(2). https://doi.org/10.22146/jgise.87585

DeVries, B., Huang, C., Armston, J., Huang, W., Jones, J. W., & Lang, M. W. (2020). Rapid and robust monitoring of flood events using Sentinel-1 and Landsat data on the Google Earth Engine. *Remote Sensing of Environment*, 240, 111664. https://doi.org/10.1016/j.rse.2020.111664

EU Space. (2025, 2 Desember). *Flooding in northern Sumatra, Indonesia*. EU Agency for the Space Programme. https://eu-space.europa.eu/components/earth-observation-copernicus/image-of-day/flooding-northern-sumatra-indonesia

GADM. (2022). *GADM database of global administrative areas, version 4.1*. https://gadm.org

Investortrust. (2025, 28 November). *Korban tewas siklon Senyar di Sumatra tembus 174 orang, 79 masih hilang*. https://investortrust.id/national/86957/korban-tewas-siklon-senyar-di-sumatra-tembus-174-orang-79-masih-hilang

Lee, J.-S. (1980). Digital image enhancement and noise filtering by use of local statistics. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, PAMI-2(2), 165-168. https://doi.org/10.1109/TPAMI.1980.4766994

Mulyani, A., Hati, D. P., Manurung, E. D., dkk. (2026). Rapid identification of tropical cyclone Senyar-affected paddy fields in Sumatra using Sentinel-1 and official paddy field area data. *Theoretical and Applied Climatology*, 157, 615. https://doi.org/10.1007/s00704-026-06455-w

NASA JPL. (2020). *NASADEM merged DEM global 1 arc second V001*. NASA EOSDIS Land Processes DAAC. https://doi.org/10.5067/MEaSUREs/NASADEM/NASADEM_HGT.001

Otsu, N. (1979). A threshold selection method from gray-level histograms. *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), 62-66. https://doi.org/10.1109/TSMC.1979.4310076

Tiwari, V., Kumar, V., Matin, M. A., Thapa, A., Ellenburg, W. L., Gupta, N., & Thapa, S. (2020). Flood inundation mapping- Kerala 2018; Harnessing the power of SAR, automatic threshold detection method and Google Earth Engine. *PLOS ONE*, 15(8), e0237324. https://doi.org/10.1371/journal.pone.0237324

Xu, H. (2006). Modification of normalised difference water index (NDWI) to enhance open water features in remotely sensed imagery. *International Journal of Remote Sensing*, 27(14), 3025-3033. https://doi.org/10.1080/01431160600589179

Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., dkk. (2022). *ESA WorldCover 10 m 2021 v200*. Zenodo. https://doi.org/10.5281/zenodo.7254221
