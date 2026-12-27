TJIWALEN PHOTO BOOTH - PROYEK SUMBER + CLOUD BUILD

Kamu tidak harus punya komputer untuk memulai build. Gunakan GitHub melalui browser tablet.

LANGKAH CLOUD BUILD:
1. Ekstrak ZIP di perangkat jika memungkinkan, atau upload ZIP ke GitHub dengan cara membuat repository dan mengunggah isi folder proyek.
2. Buat repository GitHub baru (mis. tjiwalen-photo-booth), set Public atau Private.
3. Upload seluruh isi folder proyek ke root repository. Pastikan folder .github/workflows ikut terunggah. Jika aplikasi GitHub menyembunyikan folder tersembunyi, gunakan github.com melalui Chrome dan fitur Add file / Upload files.
4. Buka tab Actions di repository.
5. Pilih workflow "Build Tjiwalen Photo Booth APK".
6. Tekan Run workflow.
7. Setelah selesai hijau, buka hasil run dan unduh artifact "Tjiwalen-Photo-Booth-APK".
8. Ekstrak artifact ZIP, ambil app-debug.apk, lalu buka di tablet untuk instalasi.
9. Jika Android meminta izin, izinkan Chrome/File Manager memasang aplikasi dari sumber tersebut.

CATATAN:
- Workflow build otomatis disediakan di .github/workflows/build-apk.yml.
- File yang dihasilkan adalah debug APK untuk uji coba, belum APK rilis yang ditandatangani untuk distribusi luas.
- Build cloud perlu akun GitHub dan koneksi internet.
- Ini proyek sumber, bukan APK yang sudah jadi.
- Uji kamera, unduh file, dan perilaku WebView di Motorola Pad 60 Lite tetap wajib dilakukan.
