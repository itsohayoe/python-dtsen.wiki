## 1. Tujuan

Halaman ini menjadi panduan awal untuk menyiapkan lingkungan Python dan menjalankan pipeline pengolahan data DTSEN. Perintah spesifik harus mengikuti file dependensi dan skrip yang tersedia pada repository.

## 2. Persiapan Lingkungan

Source code tersedia pada:

https://github.com/itsohayoe/python-dtsen

Siapkan Python dengan versi yang sesuai dengan dependensi proyek. Periksa file dependensi, konfigurasi koneksi basis data, serta kebutuhan sistem sebelum menjalankan pipeline.

## 3. Menyiapkan Source Code

Unduh atau klon repository ke lingkungan pengembangan. Setelah source code tersedia, periksa README, struktur direktori, file konfigurasi, skrip Python, dan skrip SQL yang digunakan dalam proses pengolahan.

## 4. Instalasi Dependensi

Instal dependensi berdasarkan file yang disediakan oleh repository. Jangan memasang versi pustaka secara sembarang apabila proyek telah menetapkan versi tertentu.

Pastikan pustaka untuk akses basis data, pengolahan data, dan pemrosesan konfigurasi tersedia sesuai kebutuhan pipeline.

## 5. Konfigurasi Basis Data

Atur koneksi menuju basis data yang akan digunakan. Pastikan alamat host, nama basis data, nama pengguna, kata sandi, dan hak akses sesuai dengan lingkungan tujuan.

Kredensial harus disimpan secara aman dan tidak dimasukkan ke dalam repository publik.

## 6. Persiapan Data dan Tabel

Pastikan tabel sumber tersedia, struktur kolom sesuai kebutuhan pipeline, dan identitas keluarga dapat digunakan untuk menghubungkan data keluarga dengan data anggota keluarga.

Sebelum pemrosesan skala besar, jalankan pemeriksaan awal terhadap jumlah data, tipe data, nilai kosong, dan konsistensi identitas.

## 7. Menjalankan Pipeline

Urutan eksekusi harus mengikuti dependensi antartahap yang diterapkan oleh repository. Secara konseptual, tahapan meliputi pemuatan data, pembentukan fitur, pembentukan indikator deprivasi, pembentukan rekomendasi, dan penyimpanan keluaran.

**Perintah aktual untuk setiap skrip harus ditambahkan berdasarkan file yang tersedia di repository.** Jangan menjalankan perintah contoh yang belum diverifikasi terhadap implementasi.

## 8. Pemeriksaan Setelah Eksekusi

Setelah proses selesai, periksa status eksekusi, jumlah data pada tabel keluaran, konsistensi nilai indikator, dan hasil rekomendasi. Jika proses gagal, periksa pesan kesalahan, konfigurasi koneksi, struktur data sumber, dan kebutuhan sumber daya.

Lakukan pengujian pada data terbatas terlebih dahulu sebelum menjalankan proses pada dataset yang lebih besar.