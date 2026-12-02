# Panduan dari HP: GitHub Pages + pasang sebagai aplikasi

Semua file ada di SATU folder (tanpa subfolder), jadi bisa diunggah dari HP.
Isi: index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png,
maskable-512.png, apple-touch-icon.png

## A. Siapkan file di HP
1. Ekstrak Soal_UAS_PWA_HP.zip memakai aplikasi File/Files (tekan lama file zip > Ekstrak).
2. Hasilnya satu folder berisi 7 file aplikasi di atas + file panduan ini (PANDUAN_HP.md).
   File panduan ini TIDAK perlu diunggah. Ingat lokasi folder.

## B. Buat akun dan repositori
1. Buka github.com di Chrome/Brave, ketuk menu > aktifkan "Situs desktop" (agar tampilan lengkap).
2. Daftar (Sign up) dan verifikasi email.
3. Ketuk tanda + di kanan atas > "New repository".
4. Repository name: soal-uas (huruf kecil, tanpa spasi). Pilih Public. Ketuk "Create repository".

## C. Unggah 7 file
1. Di halaman repositori kosong, ketuk "uploading an existing file".
2. Ketuk "choose your files", buka folder hasil ekstrak, lalu pilih 7 file aplikasi sekaligus (tanpa PANDUAN_HP.md)
   (ketuk lama satu file, lalu ketuk file lainnya). Tunggu semua muncul di daftar.
3. Gulir ke bawah, ketuk "Commit changes".
4. Periksa: halaman repositori harus menampilkan 7 file tadi.
   (index.html berukuran besar, ±1,5 MB; unggah bisa memakan waktu beberapa detik.)

## D. Aktifkan GitHub Pages
1. Ketuk tab "Settings" > menu "Pages" di kiri (gulir bila perlu).
2. Di "Build and deployment" > Source: "Deploy from a branch".
3. Branch: pilih "main", folder "/ (root)", ketuk Save.
4. Tunggu 1-3 menit, muat ulang halaman Pages. Muncul tulisan
   "Your site is live at https://USERNAME.github.io/soal-uas/"

## E. Pasang sebagai aplikasi
1. Buka alamat itu di Chrome/Brave dan tunggu soal tampil (buka sekali saat online).
2. Ketuk menu titik tiga > "Instal aplikasi" (atau "Tambahkan ke layar utama") > Instal.
3. Ikon "Soal UAS" muncul di layar utama. Setelah dibuka sekali, bisa dipakai offline.

## F. Pindahkan progres lama (jika ada)
1. Di versi lama: beranda > Cadangan progres > Simpan cadangan (file .json di Unduhan).
2. Di aplikasi baru: Cadangan progres > Pulihkan dari file > pilih file .json tadi.

## G. Memperbarui soal nanti
1. Di repositori GitHub: Add file > Upload files > pilih index.html baru dan sw.js yang
   angka VERSI-nya sudah dinaikkan (uas-v1 menjadi uas-v2) > Commit changes.
2. Buka aplikasi saat online; versi baru terambil otomatis (kadang perlu ditutup-buka sekali lagi).
   Mengedit sw.js bisa langsung di GitHub: ketuk file > ikon pensil > ubah angka > Commit.

## Masalah umum
- Tombol "Instal" tidak muncul: pastikan alamat diawali https:// dan halaman sudah dibuka sekali
  sampai soal tampil. Pakai menu "Tambahkan ke layar utama" sebagai gantinya.
- Halaman 404: tunggu beberapa menit, pastikan Pages sudah Save, dan alamat memakai nama repositori
  yang benar (huruf besar/kecil berpengaruh).
- Tampilan lama masih muncul setelah update: naikkan VERSI di sw.js (langkah G).
