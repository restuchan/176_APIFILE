<div align="center">

# 📚 Comic Management API

**Backend API for Comic and Genre Management**

Dokumentasi visual pengujian endpoint — mulai dari autentikasi hingga operasi CRUD.

<br/>

`Node.js` · `Express.js` · `PostgreSQL` · `Sequelize`

</div>

---

## ✨ Tentang Project

**Comic Management API** merupakan backend API untuk mengelola data komik dan genre. API menyediakan proses registrasi dan login pengguna, autentikasi menggunakan **Bearer Token**, serta operasi **Create, Read, Update, dan Delete (CRUD)** untuk data komik dan genre.

README ini berisi dokumentasi visual hasil pengujian endpoint API.

## 🧭 Daftar Isi

- [Autentikasi](#-autentikasi)
  - [Registrasi](#1-registrasi)
  - [Login](#2-login)
  - [Bearer Token](#3-bearer-token)
- [Manajemen Komik](#-manajemen-komik)
  - [Tambah Komik](#1-post-komik)
  - [Perbarui Komik](#2-put-komik)
  - [Lihat Komik Setelah Update](#3-get-komik-setelah-update)
  - [Hapus Komik](#4-delete-komik)
  - [Lihat Komik Setelah Delete](#5-get-komik-setelah-delete)
- [Manajemen Genre](#-manajemen-genre)
  - [Lihat Genre Sebelum Diisi](#1-get-genre-sebelum-diisi)
  - [Tambah Genre](#2-post-genre)
  - [Perbarui Genre](#3-put-genre)
  - [Lihat Genre Setelah Update](#4-get-genre-setelah-isi-dan-update-data)
  - [Hapus Genre](#5-delete-genre)
  - [Lihat Genre Setelah Delete](#6-get-genre-setelah-hapus-data)

---

## 🔐 Autentikasi

Bagian ini mendokumentasikan proses pembuatan akun, login, dan penggunaan token untuk mengakses endpoint yang dilindungi.

### 1. Registrasi

Proses registrasi digunakan untuk mendaftarkan akun penulis baru agar dapat menggunakan API.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/630da7f0-2d9c-4b12-9e65-9bc6af17d5cb" />


### 2. Login

Pengguna yang sudah terdaftar dapat melakukan login untuk memperoleh akses autentikasi.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/67d12600-0f47-43b3-b967-4b157437acf6" />

### 3. Bearer Token

Bearer Token digunakan sebagai kredensial autentikasi ketika mengakses endpoint yang membutuhkan izin pengguna. Sertakan token pada bagian **Authorization** di request.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/3f159bd1-1c51-4c81-89e3-06ac6359a0c0" />

---

## 📖 Manajemen Komik

Bagian ini menunjukkan pengujian operasi CRUD pada data komik.

### 1. POST Komik

Menambahkan data komik baru melalui endpoint POST. Request ini juga menggunakan middleware upload untuk mengirim gambar komik.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/1dfc0021-f78a-448c-8c00-29c73531479a" />

### 2. PUT Komik

Memperbarui data komik yang sudah tersimpan.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/412774fb-538d-4b69-99b2-5dd6dcc3bc63" />

### 3. GET Komik Setelah Update

Menampilkan data komik setelah proses pembaruan untuk memeriksa hasil perubahan.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/0561148f-e82a-4397-a83e-90a65c6e2950" />

### 4. DELETE Komik

Menghapus data komik berdasarkan ID yang ditentukan.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/53fefeee-60e5-48f9-aa27-3e5d7c7ec5f3" />

### 5. GET Komik Setelah Delete

Menampilkan kembali data komik setelah proses penghapusan untuk memastikan data yang dihapus tidak lagi muncul pada hasil GET.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/834db1ee-a6a8-4dd5-98a4-0d5cf8d0a39d" />

---

## 🏷️ Manajemen Genre

Bagian ini menunjukkan pengujian operasi CRUD pada data genre komik.

### 1. GET Genre Sebelum Diisi

Memeriksa data genre sebelum terdapat data yang ditambahkan.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/ae2fe6b6-b823-4a7f-b63c-9c093f3b198b" />

### 2. POST Genre

Menambahkan genre baru ke dalam database.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/20108ed6-d255-4861-8c5a-7507a086747a" />

### 3. PUT Genre

Memperbarui informasi genre yang sudah tersimpan.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/369e29fe-cf37-4bd7-9ec6-04db602fc2d5" />

### 4. GET Genre Setelah Isi dan Update Data

Menampilkan data genre setelah penambahan dan pembaruan dilakukan.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/f0114eff-78ec-484e-95cd-b74559f94fb9" />

### 5. DELETE Genre

Menghapus data genre berdasarkan ID yang ditentukan.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/78ab8127-4386-4345-b5c2-ce34db2a6461" />

### 6. GET Genre Setelah Hapus Data

Memeriksa kembali daftar genre setelah proses penghapusan.

<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/c4353b8e-f8b9-45c1-ade3-5743b5431f53" />

---

<div align="center">

**Built with ☕ and JavaScript**

_Dokumentasi PWS Pertemuan 12_

</div>
