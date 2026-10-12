## 1. Tujuan

Halaman ini menjelaskan kelompok data dan konfigurasi yang diperlukan oleh pipeline. Dokumentasi ini menjadi acuan untuk menyiapkan dataset baru atau menyesuaikan pipeline terhadap perubahan metadata DTSEN.

## 2. Data Masukan

Pipeline menggunakan data keluarga dan data anggota keluarga. Data keluarga memuat informasi pada tingkat keluarga, sedangkan data anggota keluarga memuat karakteristik masing-masing anggota.

Nama file, tabel sumber, skema, serta kunci penghubung harus mengikuti konfigurasi dan implementasi aktual. Sebelum menjalankan pipeline pada dataset lain, periksa kesesuaian kolom, tipe data, dan identitas keluarga.

## 3. Kelompok Tabel Hasil

Kelompok tabel yang dikenal pada alur pengolahan meliputi:

- `dataset_feature`: fitur hasil pengolahan pada tingkat keluarga.
- `data_deprivasi`: status indikator deprivasi.
- `data_rekomendasi`: hasil rekomendasi program bantuan.

Tabel `dataset_keluarga` dan `dataset_anggota_keluarga` merupakan kelompok data sumber yang digunakan pada proses pengolahan. Keberadaan, skema, dan hubungan tabel perlu diverifikasi pada basis data yang dipakai.

## 4. Konfigurasi Aturan

Aturan fitur, indikator, dan rekomendasi dikelola melalui file konfigurasi apabila didukung oleh implementasi terkait. Konfigurasi tersebut memungkinkan aturan tertentu disesuaikan tanpa menulis ulang keseluruhan pipeline.

Setiap perubahan harus memeriksa nama variabel, kode kategori, kondisi berurutan, pengelompokan OR, bobot, dan pemetaan program yang dirujuk oleh kode.

## 5. Penyesuaian Metadata

Ketika metadata DTSEN berubah, tim perlu memeriksa nama variabel, definisi indikator, nilai kategori, dan aturan pengolahan. Perubahan tidak boleh dilakukan hanya berdasarkan kesamaan nama kolom tanpa memeriksa makna dan tipe data.

Konfigurasi baru perlu diuji menggunakan data contoh yang hasilnya dapat diperiksa secara manual sebelum digunakan untuk seluruh dataset.

## 6. Pengelolaan Rahasia

Informasi koneksi basis data dan kredensial tidak boleh ditulis ke file konfigurasi yang dipublikasikan. Gunakan environment variables atau mekanisme penyimpanan rahasia yang sesuai dengan lingkungan eksekusi.