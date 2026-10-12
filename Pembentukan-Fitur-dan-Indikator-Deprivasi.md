## 1. Tujuan

Pembentukan fitur dan indikator deprivasi mengubah karakteristik sosial ekonomi keluarga menjadi informasi yang dapat digunakan untuk pemetaan program bantuan. Pengolahan dilakukan pada tingkat keluarga dengan memanfaatkan data keluarga dan anggota keluarga.

## 2. Dimensi Deprivasi

Sistem berfokus pada empat dimensi:

- **Pendidikan:** karakteristik pendidikan dan partisipasi sekolah anggota keluarga.
- **Perumahan:** kondisi bangunan, status kepemilikan tempat tinggal, dan fasilitas rumah.
- **Kesehatan:** karakteristik kesehatan dan kondisi anggota keluarga yang relevan.
- **Ekonomi:** karakteristik pekerjaan, aset, dan informasi ekonomi yang tersedia.

Definisi setiap indikator harus mengacu pada metadata dan aturan yang diterapkan dalam konfigurasi pipeline.

## 3. Pembentukan Fitur Keluarga

Fitur keluarga dibentuk dengan menggabungkan informasi tingkat keluarga dan ringkasan karakteristik anggota keluarga. Fitur agregat dapat menggambarkan keberadaan anggota dengan karakteristik tertentu atau kondisi keluarga berdasarkan aturan yang ditetapkan.

Proses agregasi perlu mempertahankan hubungan anggota dengan keluarga yang benar. Kesalahan identitas atau pengelompokan dapat menyebabkan indikator dan rekomendasi terbentuk untuk keluarga yang keliru.

## 4. Aturan Berurutan

Sebagian indikator memerlukan pemeriksaan kondisi secara berurutan. Sebagai contoh, kelompok umur perlu diperiksa sebelum kondisi lain dievaluasi apabila aturan indikator mensyaratkan hal tersebut.

Urutan evaluasi harus dipertahankan sesuai definisi aturan. Pengubahan urutan atau penggabungan kondisi tanpa memahami maknanya dapat menghasilkan status indikator yang berbeda.

## 5. Penanganan NULL

NULL menunjukkan nilai yang tidak tersedia atau tidak dapat ditentukan berdasarkan data yang ada. Nilai ini tidak otomatis sama dengan nol, karena nol dapat menunjukkan kondisi yang secara eksplisit tidak terpenuhi.

Pada logika indikator, hasil bernilai satu jika terdapat kondisi pemicu yang terpenuhi. Jika tidak ada kondisi bernilai satu tetapi terdapat kondisi NULL yang relevan, hasil dapat tetap NULL sesuai aturan propagasi yang diterapkan. Jika semua kondisi yang relevan diketahui dan tidak terpenuhi, hasilnya nol.

## 6. Validasi Indikator

Validasi perlu mencakup kasus indikator bernilai satu, nol, dan NULL. Periksa pula kasus yang melibatkan beberapa anggota keluarga, kelompok umur, kondisi berurutan, serta kombinasi aturan AND dan OR.

Hasil indikator perlu dibandingkan dengan contoh perhitungan manual untuk memastikan konfigurasi dan implementasi memberikan hasil yang sesuai.