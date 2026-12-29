# Modul 14 - Pemrograman Dasar Lanjutan

Kumpulan contoh dan latihan Python untuk mempelajari **class method**, **static method**, dan **instance method**. Materi disusun untuk membantu pemula memahami bagaimana metode dan atribut bekerja di dalam pemrograman berorientasi objek (OOP).

## Tujuan Pembelajaran

Setelah mempelajari berkas-berkas di dalam folder ini, diharapkan dapat:

- memahami hubungan antara class (cetakan) dan object (hasil dari cetakan);
- membedakan atribut object dan atribut class;
- memahami parameter `self` dan `cls`;
- memilih antara instance method, class method, dan static method;
- menerapkan metode tersebut pada contoh perhitungan, konfigurasi, dan katalog buku.

## Prasyarat dan Cara Menjalankan

- Python 3 terpasang di komputer.
- Tidak ada paket pihak ketiga yang perlu dipasang. `Latihan.py` menggunakan modul `math` yang sudah tersedia bersama Python.

Buka terminal di folder ini, lalu jalankan satu berkas menggunakan Python. Contohnya:

```powershell
python StaticMethod.py
```

Di Windows, jika perintah `python` tidak dikenali, coba:

```powershell
py StaticMethod.py
```

Beberapa berkas meminta masukan dari terminal. Ikuti petunjuk yang ditampilkan. Jalankan program dengan `Ctrl+C` jika ingin menghentikan program yang sedang menunggu input.

## Konsep Utama

### Class dan object

**Class** adalah cetakan yang mendefinisikan data dan perilaku. **Object** adalah satu benda yang dibuat dari class. Misalnya, `Person` dapat menjadi cetakan, sedangkan `Person("Adi")` membuat object orang dengan nama Adi.

### Atribut object dan atribut class

- Atribut seperti `self.name` adalah data milik masing-masing object. Dua object dari class yang sama dapat memiliki nama berbeda.
- Atribut yang ditulis langsung di dalam class, seperti `count = 0`, adalah atribut class. Atribut ini dapat digunakan bersama oleh object-object dari class tersebut.

### Jenis-jenis metode

| Jenis metode | Penanda dan parameter pertama | Kegunaan |
|---|---|---|
| Instance method | Tidak memakai dekorator khusus; menerima `self` | Mengakses atau mengubah data object tertentu |
| Class method | `@classmethod`; menerima `cls` | Mengakses atau mengubah data class, atau membuat object melalui class |
| Static method | `@staticmethod`; tidak menerima `self` atau `cls` otomatis | Menyediakan fungsi terkait class yang tidak membutuhkan data object/class |

Saat metode dipanggil melalui object, Python mengirim object itu sebagai `self`. Pada class method, Python mengirim class sebagai `cls`. Static method tidak mendapat parameter otomatis tersebut.

## Isi Folder

| Berkas | Materi dan fungsi |
|---|---|
| `PerbedaanStaticMethod_MetodeBiasa.py` | Perbandingan instance method dan static method serta cara memanggilnya. |
| `ClassmethodVSStaticmethod.py` | Contoh sederhana class method yang membaca atribut class dan static method tanpa akses otomatis ke class/object. |
| `StaticMethod.py` | Contoh static method untuk menjumlahkan dua angka. |
| `ClassMethod.py` | Menghitung jumlah object `Person` yang dibuat menggunakan atribut class dan class method. |
| `CLS_PenggantiSelf.py` | Menggunakan `cls` untuk mengubah atribut class dan membuat object dari class method. |
| `Case_StaticMethod.py` | Static method untuk memeriksa tahun kabisat dan menghitung jumlah hari dalam bulan. |
| `Latihan.py` | Menghitung luas dan keliling lingkaran serta persegi panjang; class method membaca dan mereset jumlah perhitungan. |
| `Tugas.py` | Class method mengubah dan menampilkan konfigurasi mode debug aplikasi. |
| `TUGAS2.py` | Studi kasus katalog buku menggunakan data contoh: validasi ISBN, tambah, cari, dan tampilkan buku. |
| `StudiKasus.py` | Katalog buku interaktif yang memakai menu dan meminta data melalui terminal. |

## Catatan pada Contoh

- `Case_StaticMethod.py` menganggap nomor bulan berada pada rentang 1 sampai 12. Validasi input bulan belum ditambahkan.
- Pemeriksaan ISBN pada contoh perpustakaan hanya memastikan bahwa ISBN terdiri dari 13 digit angka. Program belum memeriksa digit pemeriksa ISBN sesuai standar.
- Pada contoh perpustakaan, `books` adalah list atribut class, sehingga daftar buku dipakai bersama oleh semua object `Library`. Contoh ini berfokus pada penggunaan metode; jika ingin membuat beberapa perpustakaan dengan koleksi terpisah, desain atribut buku perlu disesuaikan.
- `StudiKasus.py` berjalan dalam loop menu sampai pilihan keluar dipilih. Masukan menu dibaca sebagai teks, misalnya `"1"`.

## Urutan Belajar yang Disarankan

1. Mulai dari `PerbedaanStaticMethod_MetodeBiasa.py` untuk melihat perbedaan metode yang menerima `self` dan static method.
2. Bandingkan `ClassmethodVSStaticmethod.py`, lalu coba `StaticMethod.py` dan `ClassMethod.py`.
3. Pelajari penggunaan `cls` di `CLS_PenggantiSelf.py` dan `Tugas.py`.
4. Lanjutkan ke contoh penerapan di `Case_StaticMethod.py` dan `Latihan.py`.
5. Terakhir, ikuti alur katalog buku di `TUGAS2.py`, lalu coba versi interaktif di `StudiKasus.py`.

Saat belajar, cobalah menebak output sebelum menjalankan program. Untuk memahami alur lebih dalam, ubah nilai input atau tambahkan beberapa pemanggilan metode, lalu amati perubahan hasilnya.
