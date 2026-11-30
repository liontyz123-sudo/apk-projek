AUTO BODY ACADEMY — PAKET SIAP BUILD APK VIA GITHUB ACTIONS

Isi paket:
- www/index.html                 Aplikasi web utama
- package.json                   Versi Capacitor dipatok agar konsisten
- capacitor.config.json          Identitas aplikasi Android
- .github/workflows/build-apk.yml Otomatis membangun APK debug

CARA BUILD APK TANPA ANDROID STUDIO (MELALUI GITHUB)

1. Ekstrak ZIP ini di komputer.
2. Buat repository GitHub baru (misalnya: auto-body-academy).
   Pilih Public atau Private sesuai kebutuhan; Private juga bisa untuk Actions.
3. Upload SELURUH ISI folder auto_body_academy_android ke ROOT repository.
   Penting: folder .github harus ikut ter-upload. Jangan upload folder induk
   auto_body_academy_android sebagai satu folder bersarang.
4. Buka tab Actions. Pilih "Build Auto Body Academy APK".
5. Klik Run workflow > branch main > Run workflow.
   Workflow juga berjalan otomatis setiap ada push ke main.
6. Tunggu sampai job hijau (Success).
7. Buka hasil run, cari bagian Artifacts, lalu download
   auto-body-academy-debug-apk.
8. Ekstrak ZIP artifact. Di dalamnya ada app-debug.apk.
9. Kirim APK ke perangkat Android dan instal. Android mungkin meminta izin
   "Install unknown apps" untuk aplikasi/file manager yang digunakan.

DETAIL TEKNIS
- App ID: com.mfauzan.autobodyacademy
- Nama: Auto Body Academy
- Capacitor: 7.4.3 (versi dipatok, tidak memakai "latest")
- Node.js: 22
- Java: 21
- Android compile platform: API 35
- Output: APK debug untuk pengujian/pemasangan langsung.

CATATAN
- APK debug cocok untuk uji coba dan distribusi terbatas. Untuk Google Play atau
  distribusi produksi, buat APK/AAB release yang ditandatangani dengan aman.
- Jangan unggah file keystore atau password signing ke repository publik.
- Materi aplikasi disimpan di www sehingga konten utama dapat dibuka offline.
- Tampilan hero menggunakan gradien lokal, bukan gambar eksternal.
- Riwayat kuis disimpan di penyimpanan lokal perangkat/browser melalui localStorage.
