# Project-Daspro
Logika program ini bekerja dengan mengombinasikan kamus data bawaan berisi 20 jenis bahan makanan (KATALOG_BAHAN) beserta fitur input manual untuk menghitung perkiraan tanggal kedaluwarsa secara otomatis berdasarkan kondisi penyimpanan dan tanggal produksi. Setelah pengguna memilih bahan makanan serta metode penyimpanannya (seperti suhu ruang, kulkas, atau freezer), fungsi hitung_kedaluwarsa() akan memproses aturan durasi simpan menggunakan modul datetime dan timedelta untuk satuan hari maupun minggu, serta fungsi khusus tambah_bulan() yang memanfaatkan modul calendar guna menyesuaikan batas akhir tanggal setiap bulan termasuk tahun kabisat. Untuk bahan yang tidak memiliki masa kedaluwarsa seperti gula, garam, dan madu murni, program akan mendeteksi nilai durasi kosong (None) dan langsung menetapkannya sebagai tidak pernah kedaluwarsa, lalu menyimpan seluruh hasil perhitungan ke dalam struktur dictionary utama dengan kode ID otomatis sebelum menampilkan rekapitulasi lengkap di akhir sesi.

Untuk Menjalankan Program kita dapat menyalin nya dan membuka visual studio code yang sudah terinstal Extension Python 3. pada saat di run, akan muncul tampilan menu di layar, masukkan angka 1 sampai 20 untuk memilih bahan dari katalog, angka 0 untuk menginput bahan makanan secara manual, atau ketik selesai untuk keluar, kemudian ikuti instruksi berikutnya untuk memilih kondisi penyimpanan, mengisi tanggal produksi dengan format YYYY-MM-DD, dan menentukan apakah ingin menambah data bahan makanan lainnya hingga rekap akhir ditampilkan.

Hizkia Felix Lamro Sihite - NIM: 261712040
Bagian Kode: Baris 1 - 194
Rincian Kontribusi:
Melakukan impor modul standar Python (datetime, timedelta, dan calendar) sebagai fondasi manipulasi tanggal. Merancang serta mengimplementasikan fungsi tambah_bulan() untuk menghitung penambahan durasi berbasis bulan secara akurat dengan menyesuaikan batas hari maksimal tiap bulan (termasuk penanganan tahun kabisat menggunakan calendar.monthrange). Selain itu, menyusun struktur kamus bersarang (nested dictionary) KATALOG_BAHAN yang berisi 20 jenis bahan makanan lengkap dengan nama bahan, ringkasan informasi masa simpan, saran teknis penyimpanan, serta pemetaan opsi kondisi penyimpanan beserta aturan durasinya.

Syarif Faiz Raditya - NIM: 261712026
Bagian Kode: Baris 195 - 209
Rincian Kontribusi:
Merancang dan mengimplementasikan fungsi logika inti hitung_kedaluwarsa() yang bertugas mengonversi aturan durasi simpan menjadi tanggal kedaluwarsa aktual. Menangani percabangan logika perhitungan berdasarkan satuan waktu yang berbeda (hari dan minggu menggunakan timedelta, serta bulan dengan memanggil fungsi tambah_bulan()), sekaligus menangani kondisi khusus bernilai None untuk bahan makanan yang tidak pernah kedaluwarsa seperti gula, garam, dan madu murni.

Nayna Al Thafunnisya - NIM: 261712027
Bagian Kode: Baris 210 - 236
Rincian Kontribusi:
Membangun fungsi antarmuka tampilan berbasis teks (CLI) yang terstruktur dan mudah dibaca oleh pengguna. Mengimplementasikan tampilkan_menu_bahan() untuk merender daftar seluruh katalog bahan makanan (nomor 1-20) beserta opsi input manual (0) dalam format tabel garis pembatas, serta membuat fungsi tampilkan_data_tersimpan() untuk menampilkan seluruh detail rekaman bahan makanan yang telah disimpan (meliputi ID item, nama bahan, status kemasan, metode penyimpanan, tanggal produksi, tanggal kedaluwarsa, dan catatan) maupun pesan pemberitahuan ketika data masih kosong.

Sazkia Ro'ihatul Jannah - NIM: 261712031
Bagian Kode: Baris 237 - 304
Rincian Kontribusi:
Merancang dan mengembangkan fitur penambahan bahan makanan kustom melalui fungsi input_bahan_manual(). Mengimplementasikan serangkaian perulangan validasi (input validation loops) yang ketat untuk memastikan setiap masukan pengguna valid dan bebas dari error, mencakup pengecekan nama bahan agar tidak kosong, pemilihan status kemasan (Masih Tersegel atau Sudah Dibuka), penentuan jenis tempat penyimpanan, pemilihan satuan durasi simpan (hari, minggu, bulan, atau Tidak pernah kedaluwarsa) beserta validasi angka bulat positif (> 0), hingga pengisian catatan opsional dengan nilai bawaan (default).

Brian Tunggul Haloho - 261712039
Bagian Kode: Baris 305 - 404
Rincian Kontribusi:
Merancang dan mengintegrasikan fungsi pengendali utama program (jalankan_sistem()) beserta blok eksekusi utama (if name == "main":). Mengelola alur perulangan utama aplikasi, validasi pilihan menu (0-20 maupun perintah keluar selesai/exit/quit), pemilihan sub-opsi penyimpanan dari katalog, serta validasi penguraian format tanggal produksi (YYYY-MM-DD) menggunakan blok try-except ValueError. Mengatur penyimpanan hasil kalkulasi ke dalam dictionary utama (data_bahan_kedaluwarsa) dengan penomoran ID otomatis (ITEM-001, dst.), menyusun dictionary comprehension untuk ringkasan akhir, serta melaksanakan pengujian menyeluruh pada program.
