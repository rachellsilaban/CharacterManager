

# CHARACTER MANAGER — TP05 TUGAS

**Java Object-Oriented Programming | Character Management & Analytics**

## 1. Deskripsi Project

Character Manager merupakan aplikasi berbasis Java yang dikembangkan untuk mengelola data karakter menggunakan konsep *Object-Oriented Programming* (OOP). Program ini menyediakan mekanisme pengelolaan data karakter melalui operasi penambahan, pencarian, penghapusan, serta analisis data karakter.

Project ini dikembangkan dari implementasi sebelumnya pada TP03 dengan menambahkan kemampuan analisis data melalui perhitungan rata-rata level, pencarian karakter berdasarkan tipe, dan identifikasi karakter dengan nilai serangan tertinggi.

Dalam implementasinya, program menggunakan beberapa konsep penting Java, antara lain:

- **Encapsulation:** membatasi akses langsung terhadap atribut objek melalui access modifier `private`.
- **Object Reference:** memahami hubungan antara variabel referensi dan objek yang ditunjuk.
- **Collection:** menggunakan `ArrayList` untuk menyimpan dan mengelola kumpulan objek karakter.
- **Method:** memisahkan setiap operasi pengelolaan dan analisis data ke dalam method yang memiliki tanggung jawab tertentu.
- **Object Comparison:** menggunakan method `equals()` untuk menentukan kesetaraan objek berdasarkan nama karakter.

## 2. Teknologi dan Struktur Implementasi

Project dikembangkan menggunakan bahasa pemrograman Java dengan struktur package sebagai berikut:

| Komponen | Tanggung Jawab |
|---|---|
| `Character.java` | Merepresentasikan objek karakter beserta atribut dan perilakunya. |
| `CharacterType.java` | Mendefinisikan kategori karakter menggunakan enum. |
| `CharacterManager.java` | Mengelola kumpulan karakter dan menyediakan operasi CRUD serta analisis data. |
| `Main.java` | Menjalankan program dan menguji setiap fitur yang diimplementasikan. |

Data karakter disimpan menggunakan `ArrayList<Character>` sehingga program dapat mengelola objek karakter secara dinamis.

## 3. Implementasi Fitur

### 3.1 Bagian A — CRUD dan Encapsulation

Bagian A berfokus pada pengelolaan data karakter dan penerapan prinsip encapsulation.

Method yang diimplementasikan meliputi:

| Method | Fungsi |
|---|---|
| `addCharacter()` | Menambahkan karakter baru ke dalam daftar dan menolak nama yang sudah terdaftar. |
| `findByName()` | Mencari karakter berdasarkan nama. |
| `removeCharacter()` | Menghapus karakter berdasarkan nama. |
| `getTotalCharacters()` | Mengembalikan jumlah karakter yang tersimpan. |
| `getAllCharacters()` | Mengembalikan salinan struktur daftar karakter. |
| `equals()` | Membandingkan kesetaraan dua objek karakter berdasarkan nama. |

**Penerapan Encapsulation**

Atribut pada class `Character` menggunakan access modifier `private`, sehingga atribut tidak dapat diakses secara langsung dari luar class.

Akses terhadap atribut dilakukan melalui getter dan setter yang tersedia. Pendekatan ini membantu mengontrol perubahan data dan menjaga konsistensi kondisi objek.

**Pencegahan Data Duplikat**

Method `addCharacter()` menggunakan `findByName()` untuk memeriksa apakah nama karakter sudah terdapat di dalam daftar sebelum karakter baru ditambahkan.

Apabila karakter dengan nama yang sama ditemukan, penambahan ditolak sehingga data duplikat dapat dicegah.

**Perlindungan Struktur Data**

Method `getAllCharacters()` mengembalikan objek `ArrayList` baru melalui proses penyalinan daftar.

Dengan demikian, operasi penambahan atau penghapusan elemen pada daftar hasil pengembalian tidak mengubah struktur daftar asli yang dikelola oleh `CharacterManager`.

Namun, penyalinan tersebut merupakan *shallow copy*. Artinya, elemen-elemen di dalam daftar hasil salinan masih menunjuk ke objek `Character` yang sama dengan daftar asli.

### 3.2 Bagian B — Mini-Challenge

Bagian B mengembangkan kemampuan program dalam melakukan analisis sederhana terhadap kumpulan karakter.

#### A. Method `getAverageLevel()`

Method `getAverageLevel()` digunakan untuk menghitung rata-rata level seluruh karakter yang tersimpan dalam daftar.

Proses perhitungan dilakukan dengan menjumlahkan seluruh nilai level karakter, kemudian membaginya dengan jumlah karakter.

Secara konseptual:

\[
\text{Average Level} =
\frac{\text{Total Level}}{\text{Jumlah Karakter}}
\]

**Penanganan Daftar Kosong**

Sebelum melakukan pembagian, method memeriksa apakah daftar karakter kosong.

Jika tidak terdapat karakter, method mengembalikan nilai `0.0`. Hal ini mencegah terjadinya pembagian dengan nol.

Hasil perhitungan menggunakan tipe data `double` agar nilai rata-rata dapat direpresentasikan dalam bentuk desimal.

#### B. Method `findByType(CharacterType type)`

Method `findByType()` digunakan untuk mencari seluruh karakter berdasarkan kategori atau tipe tertentu.

Kategori karakter didefinisikan menggunakan enum `CharacterType`, yaitu:

- `WARRIOR`
- `MAGE`
- `ARCHER`
- `HEALER`

Proses pencarian dilakukan dengan memeriksa tipe setiap karakter dan membandingkannya dengan tipe yang diminta.

Karakter yang memiliki tipe sesuai akan dimasukkan ke dalam `ArrayList` hasil pencarian.

Method ini menghasilkan daftar tersendiri sehingga struktur daftar hasil pencarian tidak menjadi struktur daftar internal `CharacterManager`.

Jika tidak ditemukan karakter dengan tipe yang diminta, method mengembalikan daftar kosong.

### 3.3 Bagian C — Fitur Analitik

Bagian C menambahkan fitur analisis untuk mengidentifikasi karakter dengan kemampuan serangan tertinggi.

#### Method `findStrongest()`

**Tujuan dan Rasional Pemilihan Fitur**

Method `findStrongest()` digunakan untuk menemukan karakter dengan nilai `attackPower` tertinggi di antara seluruh karakter yang tersimpan.

Fitur ini dipilih karena pengguna dapat mengetahui karakter dengan daya serang tertinggi secara otomatis tanpa harus membandingkan setiap data karakter secara manual.

Selain itu, fitur ini menunjukkan penerapan proses pencarian dan perbandingan nilai numerik terhadap sekumpulan objek.

**Algoritma dan Cara Kerja**

Proses pencarian dilakukan dengan pendekatan perbandingan linear (*linear search*).

Tahapan kerjanya adalah:

1. Memeriksa apakah daftar karakter kosong.
2. Jika daftar kosong, method langsung mengembalikan `null`.
3. Jika terdapat karakter, karakter pertama digunakan sebagai kandidat terkuat sementara.
4. Program memeriksa karakter berikutnya satu per satu.
5. Setiap karakter dibandingkan berdasarkan nilai `attackPower`.
6. Jika ditemukan nilai serangan yang lebih tinggi, kandidat terkuat diperbarui.
7. Setelah seluruh karakter diperiksa, kandidat terakhir dikembalikan sebagai karakter terkuat.

Dengan pendekatan tersebut, karakter yang dikembalikan merupakan karakter dengan nilai `attackPower` tertinggi dalam daftar.

**Analisis Kompleksitas**

Misalkan jumlah karakter yang tersimpan adalah \(n\).

- **Kompleksitas waktu:** \(O(n)\), karena setiap karakter diperiksa paling banyak satu kali.
- **Kompleksitas ruang tambahan:** \(O(1)\), karena method hanya menggunakan satu variabel referensi untuk menyimpan kandidat terkuat.

**Penanganan Kondisi Khusus**

Apabila daftar karakter kosong, method mengembalikan `null` karena belum terdapat objek yang dapat dijadikan kandidat terkuat.

Apabila terdapat beberapa karakter dengan nilai `attackPower` tertinggi yang sama, implementasi akan mempertahankan karakter yang ditemukan lebih dahulu karena pembaruan kandidat hanya dilakukan ketika ditemukan nilai yang lebih besar.

**Penerapan Encapsulation dan Object Reference**

Method `findStrongest()` tidak mengembalikan `ArrayList` internal milik `CharacterManager`. Method hanya mengembalikan satu objek `Character` yang memenuhi kriteria nilai serangan tertinggi.

Namun, objek tersebut bukan salinan objek baru. Nilai yang dikembalikan merupakan referensi menuju objek `Character` asli yang tersimpan di dalam `CharacterManager`.

Artinya, perubahan atribut melalui referensi hasil pencarian dapat memengaruhi objek karakter yang tersimpan.

Hal ini perlu dibedakan dari `getAllCharacters()`, yang membuat salinan struktur `ArrayList`, tetapi tetap menggunakan referensi objek karakter yang sama di dalam daftar tersebut.

**Dokumentasi Javadoc**

Method `findStrongest()` dilengkapi dokumentasi Javadoc yang menjelaskan tujuan method, proses pencarian, serta nilai yang dikembalikan.

Dokumentasi juga menjelaskan kondisi ketika daftar karakter kosong dan method menghasilkan `null`.

**Hasil Pengujian**

Berdasarkan pengujian melalui `Main.java`, karakter Arjuna berhasil diidentifikasi sebagai karakter dengan nilai `attackPower` tertinggi setelah levelnya diubah menjadi 99 melalui eksperimen object reference.

Dengan aturan perhitungan attack power pada class `Character`, nilai serangan Arjuna menjadi 505.

Hasil tersebut menunjukkan bahwa perubahan level melalui referensi lain memengaruhi objek karakter asli, dan hasil pencarian `findStrongest()` menggunakan data karakter yang telah diperbarui.

## 4. Pengujian Program

Pengujian dilakukan melalui class `Main.java` untuk memastikan setiap fitur berjalan sesuai tujuan implementasinya.

Skenario pengujian meliputi:

| No. | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| 1 | Menambahkan karakter baru | Karakter berhasil ditambahkan. |
| 2 | Menambahkan nama duplikat | Penambahan karakter ditolak. |
| 3 | Mencari karakter yang tersedia | Data karakter berhasil ditemukan. |
| 4 | Mencari karakter yang tidak tersedia | Hasil pencarian menunjukkan data tidak ditemukan. |
| 5 | Menghapus karakter | Karakter berhasil dihapus dari daftar. |
| 6 | Menghitung jumlah karakter | Jumlah karakter sesuai data yang tersimpan. |
| 7 | Mengubah objek melalui referensi lain | Perubahan terlihat melalui referensi yang menunjuk objek sama. |
| 8 | Menambahkan elemen pada salinan daftar | Struktur daftar asli tidak bertambah. |
| 9 | Menghapus elemen dari salinan daftar | Struktur daftar asli tidak berkurang. |
| 10 | Menghitung rata-rata level | Rata-rata dihitung dengan benar. |
| 11 | Menghitung rata-rata pada daftar kosong | Method mengembalikan `0.0`. |
| 12 | Mencari karakter berdasarkan tipe | Karakter dengan tipe yang sesuai dikembalikan. |
| 13 | Mencari karakter terkuat | Karakter dengan `attackPower` tertinggi dikembalikan. |
| 14 | Mencari karakter terkuat pada daftar kosong | Method mengembalikan `null`. |

Pengujian tersebut membantu memeriksa fungsionalitas program sekaligus memahami perilaku object reference dan pengelolaan collection dalam Java.

## 5. Screenshot Output

Screenshot berikut merupakan dokumentasi hasil eksekusi program:

![Output Character Manager](screenshots/tp05.png)

## 6. Kesimpulan

Berdasarkan implementasi dan pengujian yang telah dilakukan, Character Manager berhasil menggabungkan pengelolaan data karakter dengan beberapa fitur analisis sederhana menggunakan bahasa pemrograman Java.

Pada Bagian A, program menerapkan operasi CRUD dan encapsulation untuk menjaga pengelolaan data karakter.

Pada Bagian B, program dikembangkan dengan fitur perhitungan rata-rata level dan pencarian karakter berdasarkan tipe.

Pada Bagian C, program menerapkan algoritma pencarian linear melalui method `findStrongest()` untuk menemukan karakter dengan nilai `attackPower` tertinggi.

Selain memahami implementasi fitur, project ini juga memberikan pemahaman mengenai hubungan antara object reference, shallow copy, collection, dan encapsulation dalam pemrograman berorientasi objek.

Dengan demikian, pengembangan TP05 tidak hanya berfokus pada program yang dapat berjalan, tetapi juga pada pemahaman terhadap desain, perilaku objek, dan proses analisis data dalam Java.

## 7. Pengembangan Project

Project Character Manager merupakan pengembangan dari implementasi sebelumnya pada TP03.

Pada TP05, pengembangan dilakukan dengan memperluas kemampuan program melalui pengelolaan data karakter, perhitungan rata-rata level, pencarian berdasarkan tipe, dan identifikasi karakter dengan nilai serangan tertinggi.

Pengembangan ini menjadi dasar untuk memahami penerapan konsep OOP dan pengolahan kumpulan objek secara lebih terstruktur.

## 8. Struktur Folder Project

```text
CharacterManager-Java/
├── src/
│   ├── Main.java
│   └── com/
│       └── unpri/
│           └── charactermanager/
│               └── model/
│                   ├── Character.java
│                   ├── CharacterManager.java
│                   └── CharacterType.java
├── screenshots/
│   ├── tp03.png
│   └── tp05.png
└── README.md
```

## 9. Identitas Mahasiswa

- **Nama Lengkap:** Rachel Clarita Oktaviana Br Silaban
- **NIM:** 253303621203
- **Kelas:** Sistem Informasi 3 Pagi A

## 10. Dokumen Analisis Desain (Bagian D)

Dokumen analisis desain TP05 yang membahas penerapan konsep pemrograman berorientasi objek, pengelolaan data karakter, serta analisis desain dan implementasi fitur pada program Character Manager dapat diakses melalui Google Docs berikut:

[**Buka Dokumen Analisis Desain TP05 – Google Docs**](https://docs.google.com/document/d/132wAUF1UZo3Xop3XXrZ4srWE_eiPlZ4v/edit?usp=sharing&ouid=103774947384616828774&rtpof=true&sd=true)

---

*Character Manager — TP05 TUGAS*

