# Profile Setup & Customization Guide

Panduan singkat untuk mengatur foto profil GitHub dan memperbarui isi repository `Arron-afk`.

## 1. Memasang Foto Profil Akun GitHub

GitHub API tidak menyediakan endpoint untuk mengganti foto profil akun secara otomatis, sehingga langkah ini dilakukan sekali lewat halaman pengaturan GitHub:

1. Buka [github.com/settings/profile](https://github.com/settings/profile).
2. Di bagian **Profile picture**, klik **Edit** → **Upload a photo...**.
3. Pilih file [`assets/avatar.png`](../assets/avatar.png) (sudah berukuran `640×640` dan diposisikan agar rapi di potongan lingkaran GitHub).
4. Klik **Set new profile picture**.

> **Catatan:** File [`assets/character.png`](../assets/character.png) adalah gambar asli berlatar transparan yang disimpan jika suatu saat kamu ingin membuat banner atau avatar versi baru.

## 2. Mengubah Bio Singkat di Profil GitHub

Di halaman yang sama (`Settings → Profile`), kamu bisa menambahkan **Bio**, misalnya:

```text
Software Engineer & Hardware Engineer · Building clean code, embedded firmware, and reliable systems.
```

## 3. Memperbarui `README.md`

Bagian yang paling sering diperbarui seiring bertambahnya proyek:

1. **Skills & Tooling** — Sesuaikan badge dengan bahasa pemrograman, framework, mikrokontroler (mis. Arduino, ESP32, STM32), atau CAD PCB (mis. KiCad) yang paling sering kamu pakai.
2. **Projects** — Tambahkan baris baru ke tabel **Projects** setiap kali ada repository publik baru.
3. **Connect** — Hapus tanda komentar HTML (`<!-- ... -->`) dan isi tautan portofolio, LinkedIn, atau email jika ingin ditampilkan secara publik.

## 4. Memperbarui Tampilan Banner

Banner utama di [`assets/banner.png`](../assets/banner.png) menggunakan resolusi `1280×380` dengan sudut membulat agar tetap rapi di tema GitHub Light maupun Dark. Jika mengganti banner, cukup timpa file tersebut dengan nama yang sama agar tautan di `README.md` tidak perlu diubah.
