# Dokumentasi Database – Aplikasi Jadwal Kegiatan Harian

## 1. Informasi Umum Database
- **DBMS:** SQLite (Native Android `SQLiteOpenHelper`)
- **Nama Database:** `jadwal.db`
- **Versi Database:** `2`
- **Lokasi Penyimpanan:** Penyimpanan internal privat aplikasi (`/data/data/com.example.jadwalkegiatanapp/databases/jadwal.db`)

## 2. Struktur Tabel (`kegiatan`)
Database `jadwal.db` memiliki satu tabel utama bernama **`kegiatan`** yang digunakan untuk menyimpan seluruh jadwal aktivitas pengguna serta parameter waktu pemicu alarm.

| Nama Kolom | Tipe Data | Keterangan / Constraint |
| :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` — Penanda unik setiap jadwal kegiatan & ID `PendingIntent` alarm |
| `judul` | `TEXT` | Judul atau nama kegiatan harian |
| `catatan` | `TEXT` | Keterangan atau catatan tambahan kegiatan (opsional) |
| `tanggal` | `INTEGER` | Tanggal pelaksanaan kegiatan (`1–31`) |
| `bulan` | `INTEGER` | Bulan pelaksanaan kegiatan (indeks `0–11` sesuai standar `Calendar` Android) |
| `tahun` | `INTEGER` | Tahun pelaksanaan kegiatan (contoh: `2026`) |
| `jam` | `INTEGER` | Jam pelaksanaan alarm dalam format 24 jam (`0–23`) |
| `menit` | `INTEGER` | Menit pelaksanaan alarm (`0–59`) |

## 3. Operasi CRUD yang Diimplementasikan (`DatabaseHelper.kt`)
- **Create (`tambahKegiatan`):** Menyisipkan baris jadwal baru ke tabel `kegiatan` menggunakan `ContentValues` dan mengembalikan nilai `id` baris baru untuk didaftarkan ke `AlarmManager`.
- **Read (`ambilSemuaKegiatan`):** Mengambil seluruh data jadwal dari tabel `kegiatan` yang diurutkan secara kronologis (`ORDER BY tahun ASC, bulan ASC, tanggal ASC, jam ASC, menit ASC`).
- **Update (`updateKegiatan`):** Memperbarui judul, catatan, tanggal, dan jam berdasarkan `id` kegiatan sekaligus memperbarui jadwal alarmnya.
- **Delete (`hapusKegiatan`):** Menghapus baris data kegiatan dari tabel `kegiatan` berdasarkan `id` dan membatalkan alarm terkait.

## 4. Bukti Implementasi Database
Berikut adalah tangkapan layar (*screenshot*) struktur dan isi tabel `kegiatan` pada database `jadwal.db`:

![Screenshot Database SQLite](screenshot-database.png)
