# Kasir Teh Pesona: cara jadi APK

Proyek ini sudah siap dibangun jadi file APK (aplikasi Android) lewat GitHub, gratis. Kamu tidak perlu install apa pun di laptop.

## Langkah

1. **Ekstrak** file zip ini. Pastikan ada folder `www`, folder `.github`, dan file `package.json`.
2. Buka **github.com**, daftar akun gratis, lalu buat repository baru bernama `kasir-teh-pesona` (boleh Private).
3. Di halaman repository, pilih **uploading an existing file**, lalu seret SEMUA isi folder hasil ekstrak, termasuk folder `.github` (folder titik ini wajib ikut). Tekan **Commit changes**.
4. Buka tab **Actions**. Proses "Build APK" jalan otomatis. Kalau tidak, pilih "Build APK" lalu **Run workflow**. Tunggu sekitar 5 sampai 10 menit sampai ada tanda centang hijau.
5. Klik proses yang hijau tadi, scroll ke bawah ke bagian **Artifacts**, lalu unduh **Kasir-Teh-Pesona-APK**. Ekstrak zip-nya, hasilnya `app-debug.apk`.
6. Kirim `app-debug.apk` ke HP Android (WhatsApp, kabel, atau Google Drive), buka, lalu izinkan **install dari sumber tidak dikenal**. Kalau muncul peringatan Play Protect, pilih tetap install.

## Catatan

- Aplikasi jalan penuh tanpa internet. Data tersimpan di HP.
- Kalau aplikasi di-uninstall atau data aplikasi dihapus, data hilang. Buat cadangan lewat tab Menu, bagian Cadangan data.
- Back Office (dashboard, stok, laporan, menu, pengaturan) bisa dikunci PIN lewat Pengaturan. Catat kode pemulihan yang muncul saat membuat PIN.
- Mau ubah isi aplikasi? Ganti file `www/index.html` di GitHub, commit, lalu APK baru dibangun lagi.
- Kalau proses build gagal (tanda silang merah), buka log-nya dan kirim tulisan error-nya ke Claude.
- Untuk coba cepat tanpa APK: buka `www/index.html` langsung di Chrome HP.
