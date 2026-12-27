# Profile Setup & Customization Guide

Panduan singkat untuk mengatur foto profil GitHub dan memperbarui isi repository `Arron-afk`.

## 1. Memasang Foto Profil Akun GitHub (Monogram `M`)

GitHub API tidak menyediakan endpoint untuk mengganti foto profil akun secara otomatis, sehingga langkah ini dilakukan sekali lewat halaman pengaturan GitHub:

1. Buka [github.com/settings/profile](https://github.com/settings/profile).
2. Di bagian **Profile picture**, klik **Edit** → **Upload a photo...**.
3. Pilih file [`assets/avatar.png`](../assets/avatar.png) (`800×800`, monogram `M` brushed titanium & aksen emas PCB yang sudah diposisikan pas untuk potongan lingkaran GitHub).
4. Klik **Set new profile picture**.

## 2. Mengatur Bio & Info Dasar Profil

Di halaman yang sama (`Settings → Profile`), kamu bisa menambahkan:

- **Name:** `Milan`
- **Bio:**
  ```text
  Software Engineer & Hardware Engineer · Designing clean software, embedded firmware, and reliable hardware systems.
  ```

## 3. Memperbarui `README.md`

1. **Tech Stack:** Tambah atau hapus slug pada URL `skillicons.dev` (contoh: `rust`, `ts`, `nodejs`, `docker`, `react`, dll.). Daftar lengkap ada di [skillicons.dev](https://skillicons.dev). Pastikan mengubah baris `dark` dan `light` secara bersamaan.
2. **Projects:** Tambahkan baris baru di tabel **Projects** setiap kali ada repository publik baru.
3. **Activity & Metrics:** Blok `github-readme-stats` sudah disiapkan dalam komentar HTML (`<!-- ... -->`) dan bisa diaktifkan setelah ada beberapa repository publik dan riwayat commit.
4. **Connect:** Hapus tanda komentar HTML pada badge LinkedIn/Email/Portfolio lalu isi tautanmu.

## 4. Banner Otomatis Light & Dark Mode

`README.md` memakai elemen `<picture>` agar GitHub otomatis menampilkan:

- [`assets/banner-dark.png`](../assets/banner-dark.png) saat pengunjung memakai **Dark mode**.
- [`assets/banner-light.png`](../assets/banner-light.png) saat pengunjung memakai **Light mode**.
