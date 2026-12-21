# TP8 — MainWindow, Data Dinamis & Analisis MVC

## 1. Deskripsi Tugas

Pada TP8, aplikasi Character Manager dikembangkan dengan menambahkan antarmuka grafis menggunakan Java Swing melalui class `MainWindow`. Aplikasi menampilkan daftar karakter beserta informasi atributnya secara dinamis, serta menyajikan statistik berupa rata-rata level seluruh karakter.

Pengembangan ini menerapkan konsep pemisahan tanggung jawab antara pengelolaan data dan tampilan antarmuka berdasarkan prinsip Model-View-Controller (MVC).

## 2. Screenshot Hasil Implementasi

### A. Sebelum Perubahan Data

Tampilan awal aplikasi memperlihatkan tiga karakter, yaitu Arjuna, Merlin, dan Athena. Informasi yang ditampilkan mencakup nama, tipe, level, HP, dan attack power masing-masing karakter.

![Tampilan MainWindow sebelum perubahan](screenshots/tp08-sebelum.png)

### B. Sesudah Perubahan Data

Setelah menambahkan Leonidas dan Freya, aplikasi menampilkan lima karakter secara dinamis. Informasi setiap karakter ditampilkan berdasarkan data yang diterima oleh `MainWindow`. Statistik rata-rata level juga diperbarui menjadi **5.2**.

![Tampilan MainWindow setelah perubahan](screenshots/tp08-sesudah.png)

Kedua screenshot menunjukkan perubahan jumlah karakter dan statistik setelah penambahan data dilakukan.

## 3. Aliran Data dan Penerapan MVC

Implementasi aplikasi Character Manager pada TP8 menerapkan pemisahan tanggung jawab antara pengelolaan data dan tampilan antarmuka.

Aliran data aplikasi berlangsung sebagai berikut:

1. **Main.java — Pengatur Program**

   Main membuat objek `CharacterManager`, kemudian menambahkan lima karakter ke dalam pengelola data. Main selanjutnya mengambil daftar karakter melalui method `getAllCharacters()` dan menghitung rata-rata level menggunakan method `getAverageLevel()`.

2. **CharacterManager — Model**

   `CharacterManager` bertanggung jawab mengelola kumpulan objek karakter, menyediakan daftar karakter, serta menghitung statistik yang dibutuhkan aplikasi.

3. **Main.java — Penghubung Model dan View**

   Setelah memperoleh daftar karakter dan nilai rata-rata level, Main meneruskan kedua data tersebut ke `MainWindow` melalui constructor.

4. **MainWindow.java — View**

   `MainWindow` menerima data melalui constructor, kemudian menampilkannya menggunakan komponen `JLabel`. Perulangan `for-each` digunakan agar seluruh karakter dapat ditampilkan secara otomatis sesuai jumlah data yang diterima.

Pemisahan tersebut menunjukkan bahwa pengelolaan data dilakukan oleh Model, sedangkan penyajian informasi dilakukan oleh View. Main bertindak sebagai pengatur alur program sekaligus penghubung antara kedua bagian tersebut.

Selain itu, `SwingUtilities.invokeLater()` digunakan untuk menjalankan pembuatan dan pengoperasian GUI pada Event Dispatch Thread (EDT), sesuai mekanisme pengelolaan antarmuka pada Java Swing.

## 4. Data Karakter dan Alasan Pemilihan

Pada TP8, aplikasi menggunakan lima karakter yang terdiri dari tiga karakter awal dan dua karakter tambahan. Setiap karakter memiliki tipe dan level yang berbeda untuk memperlihatkan variasi data yang dapat dikelola dan ditampilkan oleh aplikasi.

| No. | Nama | Tipe | Level | Alasan Pemilihan |
|---:|---|---|---:|---|
| 1 | Arjuna | WARRIOR | 5 | Karakter awal yang digunakan sebagai representasi tipe petarung dengan level menengah. |
| 2 | Merlin | MAGE | 3 | Karakter awal bertipe penyihir dengan level lebih rendah sebagai variasi data. |
| 3 | Athena | ARCHER | 4 | Karakter awal bertipe pemanah untuk melengkapi variasi tipe karakter. |
| 4 | Leonidas | MAGE | 8 | Karakter tambahan dengan level tinggi untuk menguji perubahan statistik rata-rata level. |
| 5 | Freya | ARCHER | 6 | Karakter tambahan untuk menambah variasi data dan menguji tampilan dinamis. |

Penambahan Leonidas dan Freya dilakukan untuk menguji kemampuan aplikasi dalam menampilkan data secara dinamis ketika jumlah karakter bertambah. Ketiga karakter awal tetap dipertahankan sehingga seluruh data dapat ditampilkan dalam satu jendela aplikasi.

### Perhitungan Rata-Rata Level

Rata-rata level dihitung dengan menjumlahkan seluruh level karakter, kemudian membaginya dengan jumlah karakter.

**Perhitungan:**

Total level = 5 + 3 + 4 + 8 + 6 = 26

Jumlah karakter = 5

Rata-rata level = Total level / Jumlah karakter

Rata-rata level = 26 / 5 = **5.2**

Dengan demikian, hasil statistik yang ditampilkan oleh aplikasi adalah:

**Rata-rata Level: 5.2**

## 5. Struktur Folder Project

Berikut struktur folder project Character Manager setelah pengembangan TP8:

```text
CharacterManager-Java/
├── src/
│   ├── Main.java
│   └── com/
│       └── unpri/
│           └── charactermanager/
│               ├── model/
│               │   ├── Character.java
│               │   ├── CharacterManager.java
│               │   └── CharacterType.java
│               └── view/
│                   └── MainWindow.java
├── screenshots/
│   ├── tp03.png
│   ├── tp05.png
│   ├── tp08-sebelum.png
│   └── tp08-sesudah.png
└── README.md
```

## 6. Dokumen Analisis (Bagian D)

Dokumen analisis GUI dan penerapan MVC dibuat sebagai pelengkap implementasi TP8. Dokumen tersebut membahas konsep desain antarmuka, aliran data, serta pemisahan tanggung jawab antara Model dan View.

**Link Google Docs:** [Buka Dokumen Analisis TP8](https://docs.google.com/document/d/1iKgjU_pkWzkKG-GSDjak6HxObikwylRd/edit?usp=sharing&ouid=103774947384616828774&rtpof=true&sd=true)

## 7. Identitas Mahasiswa

- **Nama:** Rachel Clarita Oktaviana Br Silaban
- **NIM:** 253303621203
- **Kelas:** Sistem Informasi 3 Pagi A

---

*Character Manager — TP8 | Java Swing, Dynamic Data & MVC*