# TP14 — Input & Validation

## A. Implementasi Form Input dan Validasi

Pada TP14, aplikasi Character Manager dikembangkan dengan menambahkan form input karakter menggunakan komponen Java Swing, yaitu `JTextField` untuk memasukkan nama karakter, `JComboBox<CharacterType>` untuk memilih role, dan `JSpinner` untuk menentukan level karakter.

Validasi nama dilakukan secara berurutan, mulai dari pemeriksaan nama kosong, panjang karakter, format nama, hingga pemeriksaan nama duplikat. Selain validasi pada View, Model juga menerapkan validasi menggunakan `IllegalArgumentException` untuk menjaga agar data yang masuk sesuai dengan aturan bisnis aplikasi, termasuk aturan khusus MAGE yang memiliki batas level maksimal 60.

Pesan kesalahan ditampilkan langsung pada form melalui `messageLabel` dan perubahan border komponen menjadi merah. Apabila seluruh input dinyatakan valid, karakter akan disimpan, form dikosongkan, dan daftar karakter diperbarui untuk menampilkan karakter yang baru ditambahkan.

## B. Screenshot Pengujian

Berikut merupakan dokumentasi hasil pengujian form input dan validasi pada aplikasi Character Manager.

**1. Pengujian Nama Kosong**

Menampilkan pesan kesalahan ketika pengguna mencoba menyimpan karakter tanpa mengisi nama.

![Error Nama Kosong](screenshots/tp14error-nama-kosong.png)

**2. Pengujian Nama Duplikat**

Menampilkan pesan kesalahan ketika pengguna memasukkan nama karakter yang sudah digunakan.

![Error Nama Duplikat](screenshots/tp14error-nama-duplikat.png)

**3. Pengujian Berhasil Menambahkan Karakter**

Menampilkan hasil ketika pengguna berhasil memasukkan karakter dengan data yang memenuhi aturan validasi.

![Berhasil Menambahkan Karakter](screenshots/tp14sukses-tambah-karakter.png)

## C. Tabel Pengujian

Pengujian dilakukan terhadap beberapa kondisi input untuk memastikan aturan validasi berjalan sesuai dengan ketentuan aplikasi.

| No. | Kasus Pengujian | Hasil yang Diharapkan | Hasil Aktual | Status |
|---|---|---|---|---|
| 1 | Nama kosong | Nama wajib diisi | Pesan error muncul | Berhasil |
| 2 | Nama duplikat (Arjuna) | Nama sudah dipakai | Pesan error muncul | Berhasil |
| 3 | Nama kurang dari 3 karakter (Al) | Nama harus 3–20 karakter | Pesan error muncul | Berhasil |
| 4 | Nama mengandung angka (Rachel123) | Nama hanya boleh mengandung huruf dan spasi | Pesan error muncul | Berhasil |
| 5 | Nama lebih dari 20 karakter | Nama harus 3–20 karakter | Pesan error muncul | Berhasil |
| 6 | MAGE level 61 | Input ditolak karena melebihi batas level | Pesan error muncul | Berhasil |
| 7 | MAGE level 60 | Karakter berhasil disimpan | Karakter berhasil ditambahkan | Berhasil |
| 8 | WARRIOR level 99 | Karakter berhasil disimpan | Karakter berhasil ditambahkan | Berhasil |

**Catatan Pengujian:**

Seluruh delapan kasus pengujian menghasilkan hasil sesuai dengan yang diharapkan. Tidak ditemukan perbedaan antara hasil aktual dan hasil yang diharapkan berdasarkan pengujian tersebut.

## D. Aturan Validasi Tambahan

Dua aturan validasi tambahan diterapkan pada aplikasi Character Manager, yaitu:

1. **Nama hanya boleh mengandung huruf dan spasi (View).** Aturan ini diterapkan melalui method `validateName()` untuk mencegah pengguna memasukkan nama yang mengandung angka atau simbol. Dengan demikian, format nama karakter dapat dijaga sesuai ketentuan aplikasi.

2. **Mana tidak boleh bernilai negatif (Model).** Aturan ini diterapkan pada method `setMana()` menggunakan `IllegalArgumentException`. Jika nilai mana yang diberikan kurang dari nol, Model akan menolak nilai tersebut sehingga data karakter tetap valid.

## E. Kompromi Sementara

Pada tahap pengembangan ini, `ActionListener` masih digunakan secara langsung pada View untuk menangani aksi tombol Simpan dan input Enter pada kolom nama. Selain itu, View masih memanggil `manager.addCharacter()` secara langsung untuk menambahkan karakter yang telah lolos validasi.

Kedua hal tersebut merupakan kompromi sementara agar proses input dapat berjalan dengan sederhana. Namun, cara ini membuat View masih memiliki tanggung jawab dalam menangani interaksi sekaligus menghubungkan input dengan pengelolaan data. Pada pengembangan selanjutnya, tanggung jawab tersebut dapat dipisahkan melalui penerapan Controller sesuai konsep Model-View-Controller (MVC).

## F. Analisis TP14 — Bagian D

Analisis lengkap mengenai prinsip pemilihan komponen input, validasi format dan makna, validasi dua lapis pada View dan Model, pesan error, serta casting dapat dibaca melalui Google Docs berikut:

**Link Dokumen Analisis:**
[TP14 — Input & Validation](https://docs.google.com/document/d/1J1dEGiYN9pYSTZwTPCA_9g7jZ7nl-C3t/edit?usp=sharing&ouid=103774947384616828774&rtpof=true&sd=true)

## Identitas Mahasiswa

- **Nama:** Rachel Clarita Oktaviana Br Silaban
- **NIM:** 253303621203
- **Kelas:** Sistem Informasi 3 Pagi A
- **Tugas:** TP14 — Input & Validation

---

<text color="secondary" size="xs">CHARACTER MANAGER · TP14 · SPRINT 6</text>


