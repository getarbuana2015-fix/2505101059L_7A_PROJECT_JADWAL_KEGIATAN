# Jadwal Kegiatan Harian (Android CRUD & Alarm)

## Identitas Mahasiswa

- Nama: -Getar Buana Amukti
        -Panji Tri Wahyu Utomo
- NIM: -2505101059L
       -2505101078L
- Kelas: 7A
- Program Studi: Teknik Informatika
- Mata Kuliah: Pemrograman Bergerak
- Tahun Akademik: 2026/2027

## Deskripsi Proyek

Aplikasi **Jadwal Kegiatan Harian** adalah aplikasi mobile berbasis Android yang dirancang untuk membantu pengguna mencatat, mengatur, dan mengingat jadwal aktivitas sehari-hari. Permasalahan yang ingin diselesaikan adalah seringnya pengguna melewatkan jadwal penting karena pencatatan manual yang tidak disertai pengingat otomatis. Tujuan pengembangan aplikasi ini adalah menyediakan media pencatatan kegiatan berbasis database lokal (CRUD) yang terintegrasi langsung dengan fitur pemilihan tanggal kalender, pemilih waktu, serta alarm layar penuh dan getaran otomatis saat waktu kegiatan tiba.

## Fitur Aplikasi

1. **Tambah Jadwal & Set Alarm (Create):** Menambahkan nama kegiatan, catatan singkat, pemilihan tanggal melalui `DatePickerDialog`, pemilihan jam melalui `TimePickerDialog`, serta mengaktifkan alarm otomatis.
2. **Daftar Jadwal Terurut (Read):** Menampilkan seluruh daftar kegiatan tersimpan yang otomatis diurutkan berdasarkan tanggal dan waktu terdekat menggunakan `RecyclerView`.
3. **Ubah Jadwal & Waktu Alarm (Update):** Memperbarui judul, catatan, tanggal, maupun jam kegiatan melalui dialog edit sekaligus memperbarui jadwal alarmnya secara otomatis.
4. **Hapus Jadwal & Batalkan Alarm (Delete):** Menghapus data kegiatan dari database SQLite dan membatalkan alarm yang terdaftar agar tidak berbunyi lagi.
5. **Alarm Layar Penuh & Getar Otomatis:** Menampilkan layar peringatan khusus (`AlarmActivity`) berisi detail kegiatan, nada dering alarm, serta getaran berulang saat waktu tiba meskipun layar dalam kondisi terkunci.

## Teknologi yang Digunakan

### Mobile
- Bahasa Pemrograman: Kotlin
- Framework: Android SDK (Native Android / XML Views & ViewBinding)
- Tools: Android Studio, Gradle, Git & GitHub

### Backend (Jika ada)
- Bahasa Pemrograman: Tidak menggunakan backend eksternal (berjalan secara native/offline di perangkat Android)
- Framework: Android BroadcastReceiver & AlarmManager
- API: Android Native System API (`AlarmManager`, `NotificationManager`, `Vibrator`)

### Database (Jika ada)
- DBMS: SQLite (`SQLiteOpenHelper`)
- Nama Database: `jadwal.db`

## Arsitektur Aplikasi

Aplikasi ini menggunakan arsitektur **Local-First Native Android**. Seluruh interaksi pengguna pada antarmuka XML (`MainActivity` dan `AlarmActivity`) dikelola menggunakan *ViewBinding* dan diteruskan ke kelas `DatabaseHelper` untuk operasi CRUD ke database lokal SQLite (`jadwal.db`). Saat jadwal disimpan atau diubah, `MainActivity` mendaftarkan pemicu waktu ke sistem Android melalui `AlarmManager` yang akan memanggil `AlarmReceiver` dan membuka layar peringatan `AlarmActivity` secara otomatis saat waktu tiba.

## Struktur Repository

- `mobile/` : Berisi seluruh *source code* proyek Android Studio (`app/`, `gradle/`, `build.gradle.kts`, kode Kotlin, dan layout XML).
- `database/` : Berisi file `database.sql` yang memuat skema pembuatan tabel `kegiatan` dan contoh data.
- `screenshots/` : Berisi tangkapan layar (*screenshot*) hasil implementasi aplikasi di perangkat Android (halaman utama, form input, edit jadwal, dan layar alarm aktif).
- `README.md` : Dokumentasi lengkap identitas mahasiswa, deskripsi proyek, fitur, serta panduan menjalankan aplikasi.

## Persyaratan Menjalankan Aplikasi

- **Perangkat Lunak & Tools:** Android Studio (versi Iguana / Koala / Ladybug atau lebih baru) dan JDK 17.
- **Android SDK:** Minimum SDK API 24 (Android 7.0 Nougat) hingga Target SDK API 35/36.
- **Dependensi Utama:** `androidx.core:core-ktx`, `androidx.appcompat:appcompat`, `com.google.android.material:material`, `androidx.recyclerview:recyclerview`, dan `androidx.cardview:cardview`.
- **Perangkat Uji:** Smartphone Android fisik (USB Debugging aktif) atau Android Emulator.
- 
## Cara Menjalankan Aplikasi

1. *Clone* atau unduh repositori ini ke komputer lokal:
   ```bash
   git clone https://github.com/getarbuana2015-fix/2505101059L_7A_PROJECT_JADWAL_KEGIATAN/releases

## Konfigurasi Database

1. Aplikasi ini menggunakan database lokal **SQLite** bawaan Android sehingga tidak memerlukan server database atau backend eksternal.
2. Database `jadwal.db` (versi 2) beserta tabel `kegiatan` dibuat secara otomatis oleh kelas `DatabaseHelper.kt` saat aplikasi pertama kali dijalankan di perangkat.
3. Skema struktur tabel SQL dan contoh data tersedia pada file `database/database.sql` sebagai dokumentasi database.

## File APK

File instalasi aplikasi Android (`JadwalKegiatanApp.apk`) dapat diunduh langsung melalui halaman **Releases** pada repositori ini:
- Tautan Unduhan APK: https://github.com/getarbuana2015-fix/2505101059L_7A_PROJECT_JADWAL_KEGIATAN/releases

## Referensi

- Dokumentasi Resmi Android Developers – *Schedule Alarms (`AlarmManager`)*: https://android.com
- Dokumentasi Resmi Android Developers – *Save Data Using SQLite*: https://android.com
- Dokumentasi Resmi Android Developers – *Create Dynamic Lists with RecyclerView*: https://android.com
