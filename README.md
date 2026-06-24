# 🌐 IPS Human Security — Belajar Bersama!

Website pembelajaran interaktif untuk mata kuliah **IPS (Ilmu Pengetahuan Sosial)** dengan topik **Human Security**. Dibangun sebagai proyek kelompok mahasiswa dengan fitur manajemen konten berbasis Firebase.

---

## ✨ Fitur Utama

- **Beranda** — Halaman utama dengan statistik konten (materi, video, soal) dan akses cepat ke semua fitur
- **Materi Pembelajaran** — Kumpulan materi IPS yang dapat dikategorikan berdasarkan fase dan topik
- **Video Pembelajaran** — Galeri video edukatif dengan pemutar video terintegrasi
- **Soal Latihan** — Kuis interaktif pilihan ganda dengan feedback langsung dan skor real-time
- **Profil Tim** — Halaman anggota tim pengembang beserta NIM dan peran
- **Panel Admin** — Dashboard khusus admin untuk mengelola semua konten (CRUD penuh)

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| HTML5 / CSS3 / JavaScript | Struktur, tampilan, dan logika halaman |
| [Firebase Firestore](https://firebase.google.com/docs/firestore) | Database penyimpanan konten (materi, video, soal, profil) |
| [Firebase Authentication](https://firebase.google.com/docs/auth) | Login admin dengan email & password |
| [Google Fonts](https://fonts.google.com/) | Tipografi (Nunito & Poppins) |

> Semua dependensi dimuat via CDN — tidak perlu instalasi npm.

---

## 🚀 Cara Menjalankan

Karena seluruh aplikasi terdapat dalam satu file `index.html`, cara menjalankannya sangat mudah:

1. **Clone atau unduh** repositori ini
2. **Buka** file `index.html` di browser (Chrome, Firefox, Edge, dll.)

```bash
# Atau jalankan dengan server lokal sederhana (opsional)
npx serve .
# kemudian buka http://localhost:3000
```

> ⚠️ Untuk fitur Firebase (database & autentikasi) berfungsi, diperlukan koneksi internet.

---

## 🔐 Akses Admin

Panel admin diakses melalui tombol **"Admin"** di navbar.

Login menggunakan akun Firebase Authentication yang telah didaftarkan. Setelah berhasil login, admin dapat:

- Menambah, mengedit, dan menghapus **Materi**
- Menambah, mengedit, dan menghapus **Video**
- Menambah, mengedit, dan menghapus **Soal Latihan**
- Mengelola **data anggota tim** (Mahasiswa)

---

## 📁 Struktur Proyek

```
index.html          # Seluruh aplikasi (HTML + CSS + JS dalam satu file)
README.md           # Dokumentasi proyek
```

---

## 🗄️ Struktur Data Firebase (Firestore)

| Koleksi | Field Utama |
|---|---|
| `materi` | `judul`, `kategori`, `fase`, `emoji`, `deskripsi`, `konten` |
| `video` | `judul`, `url`, `emoji`, `durasi`, `deskripsi` |
| `soal` | `pertanyaan`, `a`, `b`, `c`, `d`, `jawaban`, `penjelasan` |
| `profil` | `nama`, `nim`, `prodi`, `peran`, `bio`, `warna` |

---

## ⚙️ Konfigurasi Firebase

Konfigurasi Firebase sudah tertanam di dalam `index.html`. Jika ingin menggunakan Firebase project sendiri, ganti nilai berikut di bagian `<script type="module">`:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.firebasestorage.app",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

---

## 👥 Tim Pengembang

Data tim pengembang dapat dilihat dan dikelola langsung melalui halaman **Profil Tim** di website.

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan akademik. Silakan digunakan dan dikembangkan sesuai kebutuhan.
