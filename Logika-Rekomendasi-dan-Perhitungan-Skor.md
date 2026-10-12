## 1. Tujuan

Mesin rekomendasi memetakan profil deprivasi keluarga ke program bantuan yang relevan berdasarkan aturan dan bobot yang diterapkan. Sistem berfokus pada kecocokan kondisi keluarga dengan karakteristik program, bukan menggantikan proses resmi penetapan penerima bantuan.

## 2. Pemetaan Indikator ke Program

Setiap program bantuan dikaitkan dengan indikator yang relevan. Keluarga dapat memperoleh rekomendasi lebih dari satu program apabila memenuhi ketentuan pada beberapa program.

Pemetaan program disimpan atau dikelola berdasarkan konfigurasi yang digunakan pipeline. Perubahan aturan program perlu diperiksa agar tidak menimbulkan ketidaksesuaian antara indikator, status rekomendasi, dan perhitungan skor.

## 3. Penentuan Status Program

Status program ditentukan berdasarkan status indikator yang terkait dengan program tersebut.

Secara umum, jika setidaknya satu indikator pemicu bernilai satu, status program dapat ditetapkan sebagai terpenuhi. Jika tidak ada indikator bernilai satu tetapi terdapat nilai NULL yang relevan, status program mengikuti aturan ketidakpastian yang diterapkan. Jika semua indikator yang relevan diketahui dan tidak terpenuhi, status program bernilai nol.

Program dengan status nol tidak dimasukkan ke keluaran rekomendasi akhir apabila aturan pipeline memang mengecualikan status tersebut.

## 4. Perhitungan Skor

Skor digunakan untuk menggambarkan tingkat kecocokan berdasarkan indikator dan bobot yang diterapkan. Pada implementasi yang menggunakan penjumlahan berbobot, skor dihitung dari penjumlahan hasil perkalian bobot dengan nilai deprivasi setiap komponen.

Skor hanya dihitung ketika status program memenuhi ketentuan perhitungan. Nilai skor akhir mengikuti format yang diterapkan oleh pipeline, termasuk pembulatan dan pengubahan skala apabila digunakan.

Rumus, bobot, skala akhir, dan penanganan nilai yang tidak tersedia harus mengacu pada kode dan konfigurasi aktual.

## 5. Penanganan Nilai Tidak Tersedia

Nilai NULL pada indikator perlu diperlakukan sesuai aturan yang diterapkan dalam mesin rekomendasi. Pada konfigurasi yang menggunakan aturan netral untuk desil NULL dan nilai nol untuk aset NULL dalam perhitungan skor, perlakuan tersebut harus didokumentasikan serta diuji secara eksplisit.

Penanganan NULL untuk penentuan status tidak boleh disamakan begitu saja dengan penanganan NULL pada perhitungan skor. Keduanya memiliki tujuan berbeda dan perlu mengikuti aturan masing-masing.

## 6. Bobot Indikator

Bobot indikator dapat berasal dari hasil pembobotan yang digunakan dalam penelitian atau konfigurasi program. Jika bobot diperbarui, pastikan bobot yang digunakan konsisten dengan program, urutan indikator, dan skala skor.

Bobot yang disimpan dengan angka desimal perlu diperiksa agar pembulatan tidak menyebabkan ketidaksesuaian yang berarti pada jumlah bobot atau hasil perhitungan.

## 7. Aturan Pengecualian

Jika implementasi menerapkan pengecualian keluarga berdasarkan status pekerjaan tertentu, misalnya keberadaan anggota dengan kode pekerjaan yang ditetapkan sebagai PNS/TNI/POLRI, aturan tersebut harus diperiksa sebelum hasil akhir disimpan.

Definisi kode kategori, ruang lingkup pengecualian, dan urutan penerapan aturan harus mengikuti konfigurasi serta implementasi aktual.

## 8. Validasi Mesin Rekomendasi

Validasi dilakukan dengan membandingkan hasil sistem dengan perhitungan manual pada contoh keluarga. Pengujian perlu mencakup status program, nilai NULL, perhitungan skor, pengecualian, dan kemungkinan satu keluarga memiliki beberapa rekomendasi.

Perubahan konfigurasi tidak boleh langsung diterapkan pada seluruh data tanpa pemeriksaan terhadap hasil uji dan dampaknya pada keluaran akhir.