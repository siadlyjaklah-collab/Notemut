# Panduan upload Notemut ke GitHub

Akun GitHub kamu yang sudah ada: siadlyjaklah-collab
(akun yang sama dengan katalog karaoke Mp3-Player-Karaoke)

## Sekali saja di awal
1. Buka github.com, login.
2. Ketuk tombol + di kanan atas -> New repository.
3. Repository name: notemut
4. Pilih Public. Jangan centang apa pun lagi. Ketuk Create repository.
5. Di halaman repo kosong, ketuk "uploading an existing file".
6. Upload 3 file dari paket ini: index.html, version.json, README.md
   (PANDUAN-UPLOAD.md ini tidak perlu diupload.)
7. Ketuk Commit changes.
8. Buka tab Settings -> Pages (menu kiri).
9. Source: Deploy from a branch. Branch: main, folder: / (root). Save.
10. Tunggu 1-2 menit. Halaman download hidup di:
    https://siadlyjaklah-collab.github.io/notemut/

## Setiap rilis versi baru
1. Di repo, ketuk Releases (kanan) -> Draft a new release.
2. Tag: v3.1 (sesuaikan versi), Title: Notemut v3.1.
3. Lampirkan file APK-nya (nama file contoh: Notemut-v3.1.apk).
4. Publish release.
5. Edit version.json di repo: naikkan versionCode dan versionName,
   ganti apkUrl ke link APK rilis baru, tulis notes-nya. Commit.
6. Selesai. Halaman download dan notifikasi update di aplikasi
   otomatis menunjuk versi baru.

## Penting
- APK semua versi harus ditandatangani kunci yang sama,
  supaya update tidak menolak dan data pengguna aman.
- versionCode harus selalu naik, tidak boleh sama atau turun.
