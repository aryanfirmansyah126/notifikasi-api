# Sistem Push Notification & Web Admin (Python Flask + MySQL)

Layanan *backend* REST API dan panel Web Admin berbasis **Python Flask**, **MySQL**, dan **Firebase Cloud Messaging (FCM)** untuk mengelola data pengguna, registrasi token perangkat, serta pengiriman dan riwayat *push notification*.

| Mahasiswa | NIM | Kelas | Kampus |
| :--- | :--- | :--- | :--- |
| Aryan Firmansyah | 1124160175 | SE2 | Institut Bina Sarana Global |

---

## Susunan Direktori

```text
notification_api/
├── routes/                       # Definisi endpoint REST API & routing halaman web
├── templates/ & static/          # Tampilan HTML dan script Fetch API Web Admin
├── app.py                        # Titik masuk utama aplikasi & registrasi blueprint
├── config.py                     # Pemuat variabel konfigurasi dari file .env
├── db.py                         # Utilitas koneksi & eksekusi query database MySQL
├── auth.py                       # Middleware validasi X-API-Key & Firebase Token
├── fcm.py                        # Integrasi pengiriman pesan ke FCM HTTP v1
├── responses.py                  # Helper format respons JSON yang seragam
├── schema.sql & seed.sql         # Skema tabel database & data sampel pengguna
├── API_Postman_Collection.json   # Koleksi request untuk pengujian via Postman
├── bukti-berhasil.png            # Tangkapan layar bukti server & API berjalan
└── README.md                     # Dokumentasi proyek
```

---

## Panduan Instalasi & Menjalankan

1. **Persiapan Database MySQL (Laragon)**
   - Jalankan aplikasi **Laragon** dan klik **Start All** (pastikan service MySQL aktif di port `3306`).
   - Buka `http://localhost/phpmyadmin`, lalu **Import** berkas `schema.sql` dan `seed.sql` untuk membentuk database `kampus_notif`.

2. **Pengaturan `.env` & Kredensial Firebase**
   - Salin `.env.example` menjadi `.env`, kemudian isi `ADMIN_API_KEY` dengan kunci rahasia pilihanmu.
   - Pastikan berkas `service-account.json` dari Firebase sudah diletakkan di direktori proyek (atau di folder `../notification_sender/`).

3. **Instalasi Pustaka & Menjalankan Server**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   python app.py
   ```

---

## Panduan Penggunaan

### 1. Dashboard Web Admin (`http://localhost:5000`)
1. Akses `http://localhost:5000` melalui browser.
2. Ketikkan nilai **`ADMIN_API_KEY`** (sesuai konfigurasi `.env`) pada kolom **API Key** di pojok kanan atas, lalu tekan **Simpan**.
3. Gunakan menu yang tersedia untuk mengelola sistem:
   - **Kirim Notifikasi:** Tentukan target penerima (`Satu user`, `Semua user`, atau `Topic`), masukkan judul beserta isi pesan, lalu klik **Kirim Notifikasi**.
   - **Data User:** Lihat, cari, saring berdasarkan prodi, ubah, atau hapus akun pengguna.
   - **Device:** Pantau daftar perangkat dan token FCM yang terdaftar.
   - **Riwayat:** Periksa log pengiriman notifikasi serta status terbaca dari penerima.

### 2. Pengujian Endpoint di Postman
1. Buka aplikasi **Postman** $\rightarrow$ klik **Import** $\rightarrow$ unggah berkas `API_Postman_Collection.json`.
2. Masuk ke tab **Variables** pada collection tersebut, atur `base_url` menjadi `http://localhost:5000` dan isi `api_key` sesuai `.env`, lalu klik **Save**.
3. Pilih endpoint yang hendak diuji dan klik **Send**.

---

## Spesifikasi Endpoint Utama

| Method | Endpoint | Autentikasi | Keterangan |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | – | Memeriksa status operasional server |
| `GET` | `/api/stats` | `X-API-Key` | Mengambil ringkasan statistik untuk dashboard |
| `GET` / `PUT` / `DELETE` | `/api/users` & `/api/users/<id>` | `X-API-Key` | Manajemen data pengguna |
| `GET` | `/api/prodi` | `X-API-Key` | Mengambil daftar program studi |
| `GET` / `DELETE` | `/api/devices` & `/api/devices/<id>` | `X-API-Key` | Manajemen token perangkat terdaftar |
| `GET` / `POST` | `/api/notifications` & `.../<id>` | `X-API-Key` | Mengirim notifikasi & melihat detail riwayat |
| `POST` / `GET` / `PUT` | `/api/me/login` & `/api/me` | `Bearer <Token>` | Autentikasi login & kelola profil aplikasi mobile |
| `POST` / `DELETE` | `/api/me/devices` | `Bearer <Token>` | Mendaftarkan & menghapus token perangkat |
| `GET` / `PATCH` | `/api/me/notifications` & `.../read` | `Bearer <Token>` | Mengambil kotak masuk & menandai telah dibaca |

> **Perhatian:** Berkas `.env` dan `service-account.json` menyimpan kredensial sensitif dan telah dikecualikan lewat `.gitignore` agar tidak terunggah ke repositori.

---

## Dokumentasi Pengujian

![Bukti Pengujian Berhasil](ss_notif.jpeg)