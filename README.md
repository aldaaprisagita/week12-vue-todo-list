# week12-vue-todo-list

# Assignment: Vue.js – Simple To-Do List

## Identitas

- Nama : Alda Dwi Aprisagita
- NIM : F1D022032

---

## Deskripsi Tugas

Pada tugas ini saya membuat aplikasi To-Do List sederhana menggunakan Vue.js.  
Aplikasi memiliki fitur:

- Menambah tugas
  Pengguna dapat mengetik tugas baru pada input form dan menambahkannya ke daftar dengan menekan tombol "Tambah". Aplikasi melakukan validasi input, sehingga tidak bisa menambahkan tugas kosong.

- Menghapus tugas
  Setiap tugas memiliki tombol "Hapus" yang dapat digunakan untuk menghapus tugas tersebut dari daftar. Sebelum dihapus, aplikasi menampilkan konfirmasi untuk mencegah penghapusan tidak sengaja.

- Menandai tugas selesai
  Pengguna dapat menandai tugas sebagai selesai dengan mencentang checkbox. Tugas selesai akan berubah warna dan teksnya dicoret (line-through) untuk membedakan dengan tugas yang belum selesai.

- Menampilkan pesan saat daftar kosong
  Jika tidak ada tugas di daftar, aplikasi menampilkan pesan "Tidak ada tugas" agar pengguna mengetahui bahwa daftar masih kosong.

- Reaktivitas dengan ref()
  State aplikasi (daftar tugas dan input tugas baru) menggunakan Vue ref() untuk reaktifitas. Setiap perubahan state secara otomatis merender ulang UI tanpa perlu manipulasi DOM secara manual.

- Animasi dan notifikasi
  Setiap tugas baru muncul dengan animasi masuk. Selain itu, aplikasi menggunakan popup toast untuk memberi notifikasi ketika tugas ditambahkan, dihapus, atau ditandai selesai, sehingga lebih interaktif.

---

## Hasil

### 1. Screenshot Hasil Program

- Tampilan awal (Tidak Ada Tugas)
  ![alt text](Screenshot/TampilanAwal.png)

- Tampilan Tambah Tugas
  ![alt text](Screenshot/IsiForm.png)

![alt text](Screenshot/BerhasilTambahTugas.png)

- Tampilkan List Tugas
  ![alt text](Screenshot/ListTugas.png)

- Tampilan Tugas Selesai
  ![alt text](Screenshot/TugasSelesai.png)

- Tampilan Hapus Tugas
  ![alt text](Screenshot/ValidasiHapus.png)

![alt text](Screenshot/HapusTugas.png)

### 2. Penjelasan Singkat

- Tambah Tugas
  Fungsi addTask() berperan untuk menambahkan tugas baru ke daftar. Ketika pengguna mengetik tugas pada input dan menekan tombol "Tambah", fungsi ini memeriksa apakah input tidak kosong. Jika valid, tugas baru ditambahkan ke array tasks sebagai objek dengan properti id, text, dan done. Setelah ditambahkan, sebuah toast notifikasi muncul untuk memberitahu pengguna bahwa tugas berhasil ditambahkan.

- Menampilkan Daftar Tugas
  Daftar tugas ditampilkan menggunakan directive v-for pada elemen <li>. Setiap item dalam array tasks dirender secara dinamis ke dalam UI, dan setiap elemen diberi :key unik berdasarkan id, sehingga Vue dapat memantau perubahan dengan efisien. Jika daftar kosong, aplikasi menampilkan pesan "Tidak ada tugas" menggunakan v-if.

- Menghapus Tugas
  Tombol "Hapus" pada tiap tugas bekerja dengan memanggil fungsi deleteTask(index). Fungsi ini menampilkan konfirmasi terlebih dahulu menggunakan confirm() sebelum menghapus tugas dari array tasks. Setelah penghapusan berhasil, toast notifikasi muncul untuk memberi feedback kepada pengguna.

- Menandai Tugas Selesai
  Checkbox di setiap tugas memungkinkan pengguna menandai tugas sebagai selesai. Saat dicentang, tugas akan berubah warna dan teksnya dicoret (line-through) secara otomatis. Fungsi taskDone() juga memicu toast notifikasi untuk memberi tahu pengguna bahwa tugas telah selesai. Dengan cara ini, seluruh interaksi seperti tambah, hapus, dan menandai selesai tercermin langsung di UI berkat reaktivitas Vue dengan ref().

### 3. Proses setup proyek Vue.js

D:\Pemrograman Web Lanjut\week12-vue-todo-list>npm create vue@latest

> npx
> create-vue

T Vue.js - The Progressive JavaScript Framework
|
o Project name (target directory):
| todoVue_F1D022032
|
o Package name:
| todovue-f1d022032
|
o Select features to include in your project: (↑/↓ to navigate, space to select, a to toggle all, enter to confirm)
| ESLint (error prevention), Prettier (code formatting)
|
o Select experimental features to include in your project: (↑/↓ to navigate, space to select, a to toggle all, enter to
confirm)
| none
|
o Skip all example code and start with a blank Vue project?
| Yes

Scaffolding project in D:\Pemrograman Web Lanjut\week12-vue-todo-list\todoVue_F1D022032...
|
— Done. Now run:

cd todoVue_F1D022032
npm install
npm run format
npm run dev

| Optional: Initialize Git in your project directory with:

git init && git add -A && git commit -m "initial commit"

npm notice
npm notice New major version of npm available! 10.9.3 -> 11.6.3
npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.6.3
npm notice To update run: npm install -g npm@11.6.3
npm notice

D:\Pemrograman Web Lanjut\week12-vue-todo-list>cd todoVue_F1D022032

D:\Pemrograman Web Lanjut\week12-vue-todo-list\todoVue_F1D022032>npm install

added 225 packages, and audited 226 packages in 1m

60 packages are looking for funding
run `npm fund` for details

found 0 vulnerabilities

D:\Pemrograman Web Lanjut\week12-vue-todo-list\todoVue_F1D022032>npm run format

> todovue-f1d022032@0.0.0 format
> prettier --write src/

src/App.vue 63ms (unchanged)
src/main.js 80ms (unchanged)

D:\Pemrograman Web Lanjut\week12-vue-todo-list\todoVue_F1D022032>npm run dev

> todovue-f1d022032@0.0.0 dev
> vite

VITE v7.2.4 ready in 1278 ms

➜ Local: http://localhost:5173/
➜ Network: use --host to expose
➜ Vue DevTools: Open http://localhost:5173/**devtools**/ as a separate window
➜ Vue DevTools: Press Alt(⌥)+Shift(⇧)+D in App to toggle the Vue DevTools
➜ press h + enter to show help
11:41:02 PM [vite] (client) hmr update /src/App.vue

---
