# TP10 — Character Manager Sprint #4
## Theming, Properti Komponen & Analisis MVC

### 1. Deskripsi Pengembangan

Pada TP10, aplikasi Character Manager dikembangkan dengan menerapkan konsep theming pada antarmuka Java Swing. Pengembangan ini mencakup pengaturan warna, font, dan border secara terpusat melalui class `AppTheme`, serta penambahan properti pada komponen Swing untuk meningkatkan informasi dan interaksi pada kartu karakter.

Selain itu, aplikasi memiliki fitur penanda karakter berdasarkan level. Karakter dengan level minimal 5 akan menggunakan teks berwarna emas dan font tebal. Batas level tersebut ditentukan melalui konstanta `GOLD_LEVEL_THRESHOLD` agar aturan tampilan lebih mudah dikelola.

### 2. Data Karakter

Aplikasi menggunakan tujuh karakter dengan tipe dan level yang bervariasi untuk menguji tampilan kartu berdasarkan role serta penerapan fitur Mini-Challenge.

| No. | Nama | Role | Level |
|---:|---|---|---:|
| 1 | Arjuna | WARRIOR | 5 |
| 2 | Gatotkaca | WARRIOR | 7 |
| 3 | Merlin | MAGE | 3 |
| 4 | Leonidas | MAGE | 8 |
| 5 | Morgana | MAGE | 1 |
| 6 | Athena | ARCHER | 4 |
| 7 | Freya | ARCHER | 6 |

Variasi tipe dan level tersebut digunakan untuk menguji perbedaan warna kartu berdasarkan role, sekaligus membedakan karakter dengan level tinggi dan rendah. Morgana dengan level 1 juga digunakan untuk menguji properti komponen nonaktif.

### 3. Penggunaan AppTheme dan Penerapan MVC

Seluruh pengaturan warna disimpan dalam class `AppTheme` yang berada di package `view`, bukan di dalam class `Character`. Hal ini karena warna merupakan bagian dari kebutuhan tampilan antarmuka, bukan atribut atau karakteristik utama objek karakter. Dengan memusatkan pengaturan warna di `AppTheme`, perubahan tema dapat dilakukan dari satu tempat sehingga lebih konsisten dan mudah dipelihara. Sementara itu, class `Character` tetap berfokus pada pengelolaan data karakter sehingga Model tidak bergantung pada pengaturan tampilan.

Class `AppTheme` juga menyediakan method `colorFor()` untuk menentukan warna kartu berdasarkan tipe karakter. Dengan demikian, `MainWindow` cukup menggunakan pengaturan yang disediakan oleh `AppTheme` tanpa menetapkan warna kartu secara langsung.

Penerapan ini mendukung prinsip MVC, yaitu Model bertanggung jawab terhadap data karakter, sedangkan View bertanggung jawab terhadap penyajian dan pengaturan tampilan aplikasi.

### 4. Properti Tambahan Komponen

Pada TP10, terdapat dua properti tambahan yang diterapkan pada kartu karakter.

**A. Tooltip Detail Karakter (`setToolTipText()`)**

Properti `setToolTipText()` digunakan untuk menampilkan informasi tambahan ketika kursor diarahkan ke kartu karakter. Informasi yang ditampilkan meliputi:

- Nama karakter.
- Role atau tipe karakter.
- Level.
- Hit Points (HP).
- Attack Power (ATK).

**Alasan pemilihan:**

Tooltip membantu pengguna memperoleh informasi karakter secara lebih lengkap tanpa harus menambahkan terlalu banyak teks pada tampilan utama. Dengan demikian, tampilan kartu tetap ringkas tetapi informasi tambahan tetap dapat diakses.

**B. Status Nonaktif (`setEnabled(false)`)**

Properti `setEnabled(false)` digunakan untuk membuat kartu karakter dengan level 1 berada dalam kondisi nonaktif. Penerapannya menggunakan kondisi:

`lbl.setEnabled(c.getLevel() != 1);`

**Alasan pemilihan:**

Properti ini memberikan pembeda visual terhadap karakter dengan level 1 sehingga pengguna dapat mengenali status karakter tersebut dengan lebih mudah. Pada implementasi TP10, Morgana menjadi karakter yang digunakan untuk menguji kondisi nonaktif.

### 5. Mini-Challenge: Penanda Karakter Berdasarkan Level

Fitur Mini-Challenge memberikan tampilan khusus kepada karakter yang memiliki level minimal 5.

Aturan yang diterapkan:

- Level 5 atau lebih: teks berwarna emas dan menggunakan font tebal.
- Level di bawah 5: teks menggunakan warna standar dan font biasa.

Batas level disimpan dalam konstanta `GOLD_LEVEL_THRESHOLD` dengan nilai 5. Penggunaan konstanta membuat aturan lebih mudah dipahami dan menghindari penulisan angka batas secara berulang.

### 6. Screenshot Hasil Implementasi

**A. Sebelum Theming — MainWindow v0.3**

Tampilan awal memperlihatkan lima karakter dengan antarmuka sederhana. Pada versi ini, tampilan kartu belum menggunakan penerapan tema dan pewarnaan berdasarkan role seperti pada pengembangan TP10.

![Screenshot sebelum TP10](screenshots/tp08-sesudah.png)

**B. Sesudah Theming — MainWindow v0.4**

Setelah pengembangan TP10, aplikasi menampilkan tujuh karakter dengan tampilan kartu yang telah menerapkan warna berdasarkan role. Pengaturan warna, font, dan border menggunakan class `AppTheme`. Fitur tooltip, status nonaktif, serta penanda level tinggi juga diterapkan pada kartu karakter.

![Screenshot sesudah TP10](screenshots/tp10.png)

### 7. Dokumen Analisis (Bagian D)

Dokumen analisis TP10 membahas JavaBeans, properti komponen Swing, pengaturan ukuran komponen, penggunaan logical font, serta penerapan pemisahan tanggung jawab antara Model dan View.

**Dokumen Analisis TP10 — Google Docs:**

[Klik di sini untuk membuka Dokumen Analisis TP10](https://docs.google.com/document/d/1Z4o7eEJTBU0oPQpBdlMccDZZlCc9VY7T/edit?usp=sharing&ouid=103774947384616828774&rtpof=true&sd=true)

### 8. Identitas Mahasiswa

- **Nama:** Rachel Clarita Oktaviana Br Silaban
- **NIM:** 253303621203
- **Kelas:** Sistem Informasi 3 Pagi A
- **Tugas:** TP10 — Character Manager Sprint #4

---

*Character Manager — TP10 | Theming, Component Properties & MVC*