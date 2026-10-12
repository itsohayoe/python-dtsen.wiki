## 1. Tujuan

Halaman ini menjelaskan pemeriksaan yang perlu dilakukan sebelum dan sesudah pipeline dijalankan, termasuk ketika konfigurasi atau metadata DTSEN diperbarui. Tujuannya menjaga konsistensi hasil pengolahan dan mempermudah penelusuran kesalahan.

## 2. Validasi Data Masukan

Periksa jumlah data, identitas keluarga, tipe kolom, format kategori, dan nilai yang tidak tersedia. Pastikan hubungan antara data keluarga dan anggota keluarga sesuai dengan struktur sumber.

Jika terdapat perbedaan skema pada dataset baru, sesuaikan proses pemetaan kolom sebelum melanjutkan pengolahan.

## 3. Pengujian Pembentukan Fitur

Bandingkan hasil pembentukan fitur dengan contoh data yang dapat diperiksa secara manual. Pengujian perlu mencakup keluarga dengan jumlah anggota berbeda, kategori yang beragam, dan kondisi nilai kosong.

## 4. Pengujian Indikator Deprivasi

Uji setiap indikator menggunakan kasus yang mewakili status satu, nol, dan NULL. Untuk aturan berurutan, periksa apakah kondisi awal dievaluasi sebelum kondisi lanjutan.

Pengujian juga perlu mencakup kombinasi beberapa kondisi agar perubahan konfigurasi tidak mengubah hasil secara tidak sengaja.

## 5. Pengujian Rekomendasi dan Skor

Periksa pemetaan indikator ke program, status rekomendasi, perhitungan skor, dan aturan pengecualian. Bandingkan hasil sistem dengan perhitungan manual pada sampel keluarga yang telah ditentukan.

Periksa pula bahwa program berstatus nol tidak muncul pada keluaran akhir apabila aturan sistem mensyaratkan penghapusan status tersebut.

## 6. Kinerja Pipeline

Pada dataset berukuran besar, periksa waktu eksekusi, penggunaan memori, ukuran tabel, dan tahapan yang menjadi hambatan. Perubahan optimasi harus mempertahankan hasil pengolahan dan penanganan NULL sesuai aturan.

Pengujian skala kecil dapat digunakan untuk memeriksa logika, tetapi belum cukup untuk membuktikan kinerja pada dataset nasional.

## 7. Pembaruan Metadata dan Konfigurasi

Ketika metadata atau aturan program berubah, identifikasi variabel dan indikator yang terdampak. Perbarui konfigurasi secara terkontrol dan jalankan kembali pengujian yang relevan.

Simpan catatan perubahan, alasan pembaruan, serta hasil pengujian agar tim dapat menelusuri perubahan pada versi berikutnya.

## 8. Pemulihan dan Penanganan Kesalahan

Jika pipeline gagal, catat tahapan yang gagal dan pesan kesalahan yang relevan tanpa membagikan kredensial atau data sensitif. Periksa konfigurasi, ketersediaan tabel sumber, kompatibilitas skema, dan sumber daya pemrosesan sebelum menjalankan ulang proses.

Strategi pengulangan proses harus memperhatikan apakah skrip membuat ulang tabel, menghapus data lama, atau menambahkan hasil baru agar tidak menimbulkan duplikasi atau kehilangan data.