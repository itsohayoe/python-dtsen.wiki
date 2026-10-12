# Pipeline Pengolahan Data DTSEN

## 1. Gambaran Umum

Repository `python-dtsen` berisi pipeline pengolahan data DTSEN untuk membentuk fitur keluarga, menghitung indikator deprivasi multidimensi, dan menghasilkan rekomendasi program bantuan. Pipeline menjadi bagian pengolahan data pada sistem pendukung keputusan rekomendasi bantuan.

Pengolahan berfokus pada dimensi pendidikan, perumahan, kesehatan, dan ekonomi. Hasil pipeline digunakan sebagai sumber informasi bagi analisis lanjutan dan aplikasi WebGIS DTSEN.

## 2. Fungsi Pipeline

Secara umum, pipeline mencakup pemuatan data, pembersihan data, pembentukan fitur, agregasi informasi anggota keluarga, pembentukan indikator deprivasi, pemetaan indikator ke program bantuan, serta penyimpanan hasil pengolahan.

Aturan dan parameter yang dapat dikonfigurasi perlu dikelola secara terstruktur agar perubahan metadata atau ketentuan pemetaan program dapat dilakukan tanpa mengubah seluruh proses secara manual.

## 3. Source Code

Repository: https://github.com/itsohayoe/python-dtsen

Aplikasi WebGIS yang menyajikan hasil pengolahan tersedia pada https://github.com/itsohayoe/webgis-dtsen.

## 4. Keluaran Utama

Kelompok keluaran pipeline mencakup fitur keluarga, status indikator deprivasi, dan hasil rekomendasi program bantuan. Nama tabel, kolom, serta format akhir harus mengacu pada implementasi yang digunakan pada lingkungan terkait.

## 5. Batasan dan Penggunaan

Hasil pipeline bergantung pada kualitas, cakupan, dan kelengkapan data masukan serta aturan yang diterapkan. Nilai yang tidak tersedia perlu dibedakan dari nilai yang secara eksplisit menunjukkan kondisi tidak terpenuhi.

Hasil rekomendasi digunakan sebagai bahan pendukung analisis dan tidak menggantikan mekanisme resmi penetapan penerima bantuan.