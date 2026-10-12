## 1. Gambaran Umum

Pipeline Python mengolah data keluarga dan anggota keluarga menjadi fitur keluarga, indikator deprivasi, dan rekomendasi program bantuan. Tahapan pengolahan disusun agar setiap proses memiliki masukan dan keluaran yang dapat diperiksa.

## 2. Tahapan Pengolahan

### 2.1 Pemuatan Data

Pipeline membaca data keluarga dan anggota keluarga dari sumber yang dikonfigurasi. Kedua sumber memiliki tingkat informasi berbeda dan perlu dihubungkan menggunakan identitas keluarga yang sesuai.

### 2.2 Pembersihan Data

Data dipersiapkan untuk pengolahan dengan memperhatikan format, tipe data, dan nilai kosong. Nilai yang tidak tersedia dipertahankan sebagai NULL sesuai ketentuan pipeline dan tidak otomatis disamakan dengan nol.

### 2.3 Pembentukan Fitur

Fitur dibentuk dari karakteristik keluarga dan anggota keluarga yang relevan. Contohnya mencakup keberadaan anak usia sekolah, balita, lansia, kondisi pendidikan, kondisi kesehatan, pekerjaan, kondisi tempat tinggal, fasilitas rumah, dan kepemilikan aset.

### 2.4 Agregasi Tingkat Keluarga

Informasi anggota keluarga diringkas menjadi fitur pada tingkat keluarga. Hasil agregasi digabungkan dengan informasi keluarga untuk membentuk dataset fitur yang digunakan pada tahapan berikutnya.

### 2.5 Pembentukan Indikator Deprivasi

Fitur dievaluasi berdasarkan aturan yang dikonfigurasi. Hasilnya menunjukkan status indikator yang terkait dengan dimensi pendidikan, perumahan, kesehatan, dan ekonomi.

### 2.6 Pembentukan Rekomendasi

Indikator dipetakan ke program bantuan sesuai aturan yang diterapkan. Status program dan skor rekomendasi dibentuk berdasarkan ketentuan mesin rekomendasi.

### 2.7 Penyimpanan Hasil

Hasil pengolahan disimpan pada tabel keluaran yang digunakan untuk analisis dan penyajian melalui WebGIS.

## 3. Dependensi Antartahap

Setiap tahap bergantung pada keluaran tahap sebelumnya. Perubahan pada struktur sumber, aturan fitur, atau indikator perlu diikuti pemeriksaan pada tahap agregasi dan rekomendasi.

Urutan skrip aktual, nama fungsi, serta perintah eksekusi harus dicatat berdasarkan source code agar pipeline dapat dijalankan ulang secara konsisten.

## 4. Pemeriksaan Hasil

Setelah pipeline dijalankan, periksa jumlah data pada setiap tahap, nilai NULL, konsistensi identitas keluarga, dan kesesuaian hasil rekomendasi. Pengujian pada sampel data sebaiknya dilakukan sebelum pemrosesan dataset yang lebih besar.