## Daftar Isi
- Pengenalan Bahasa Python
> * Apa itu python?
> * Apa yang dapat dilakukan python?
> * Apa yang membedakan python dengan bahasa pemograman lain?
- Aturan Penulisan Python
> * Penulisan Statement
> * Penulisan String
> * Penulisan Case
> * Penulisan Blok Program
> * Penulisan Komentar
- Variabel dan Tipe Data
> * Format Penulisan Variabel
> * Aturan Penulisan Variabel
> * Menghapus Variabel
> * Tipe data
> * Jenis-Jenis Tipe Data
> * Konversi Tipe Data
- Input dan Output
> * Penulisan Input
> * Penulisan Output
- Operator
> * Operator Aritmatika
> * Operator Penugasan
> * Operator Logika
> * Operator Bitwise


## Pengenalan Bahasa Pemograman Python
### Apa itu Pyhon?
Python adalah bahasa pemrograman yang populer. Bahasa ini dibuat oleh Guido van Rossum, dan dirilis pada tahun 1991. Bahasa ini adalah bahasa yang interpretatif, multiguna, dan berorientasi objek yang dirancang untuk keterbacaan kode yang tinggi dan mudah dipelajari, sehingga cocok untuk pemula maupun ahli. Bahasa ini banyak digunakan di berbagai bidang seperti pengembangan web, ilmu data, analisis data, machine learning, otomatisasi, dan pengembangan perangkat lunak. 

### Apa yang dapat dilakukan Python?
* Python dapat digunakan di server untuk membuat aplikasi web.
* Python dapat digunakan bersama perangkat lunak untuk membuat alur kerja.
* Python dapat terhubung ke sistem basis data. Python juga dapat membaca dan memodifikasi file.
* Python dapat digunakan untuk menangani data besar dan melakukan matematika yang kompleks.
* Python dapat digunakan untuk pembuatan prototipe cepat, atau untuk pengembangan perangkat lunak yang siap produksi.

### Apa yang membedakan Python dengan bahasa pemrograman lain?
* Menggunakan indentasi untuk mendefinisikan blok kode, membuatnya lebih mudah dibaca dibandingkan bahasa lain yang menggunakan kurung kurawal. 
* Dieksekusi baris demi baris(interpreter), memungkinkan pengembang untuk dengan cepat mengidentifikasi dan memperbaiki kesalahan. 
* Python memiliki komunitas yang besar dan aktif, serta berbagai pustaka dan kerangka kerja yang mendukung berbagai jenis proyek. 


## Aturan Dasar Python 
Sebelum kita mulai ngoding ada beberapa aturan dalam bahasa pemrograman python yang perlu kita perhatikan.

### Penulisan Statement
Statement adalah sebuah instruksi atau kalimat perintah yang akan dieksekusi oleh komputer.

contoh:
```bash
print("Hello para Master Students")
print(“Selamat datang di Master Class”)
```

Penulisan satu statement tidak diakhiri dengan tanda titik-koma. Tetapi jika kita ingin menulis banyak statement kita harus mengakhirinya dengan tanda titik-koma.

contoh:
```bash
print("Halo"); print("teman-teman")
print("Halo", end=" "); print("teman-teman")
umur = 18; kelas=12; print(f"saya berumur {umur} tahun berada di kelas {kelas}")
```

Walaupun tidak dianjurkan untuk menulis lebih dari satu statement dalam satu baris. Karena akan sulit dibaca.

### Penulisan String
String adalah teks atau kumpulan dari karakter. String dalam pemrograman biasanya ditulis dengan dibungkus menggunakan tanda petik. Bisa menggunakan tanda petik tunggal maupun ganda.

contoh:
```bash
print("Halo"); print("teman-teman")
print("Halo", end=" "); print("teman-teman")
umur = 18; kelas=12; print(f"saya berumur {umur} tahun berada di kelas {kelas}")
```
judul = "Belajar Pemrograman Python"
bulan = 'Februari'

atau kita juga bisa menggunakan triple tanda petik contoh:
```bash
print("Halo"); print("teman-teman")
print("Halo", end=" "); print("teman-teman")
umur = 18; kelas=12; print(f"saya berumur {umur} tahun berada di kelas {kelas}")
```
judul = """Belajar Pemrograman Python"""
bulan = '''Februari'''

### Penulisan Case
Case adalah cara penulisan huruf besar dan huruf kecil dalam identifier seperti variabel, fungsi, atau nama file.

Penulisan sintaks dalam Python bersifat case sensitive, artinya huruf besar dan huruf kecil dianggap berbeda. contoh:
```bash
print("Halo"); print("teman-teman")
print("Halo", end=" "); print("teman-teman")
umur = 18; kelas=12; print(f"saya berumur {umur} tahun berada di kelas {kelas}")
```
judul = "Belajar Dasar-dasar Python"
Judul = “Tutor Membuat Program Python”
print(f'{judul}')
print(f'{Judul}')
dalam contoh diatas judul dianggap berbeda dengan Judul

Penulisan Blok Program
Blok program adalah kumpulan dari beberapa statement yang digabungkan dalam satu blok. Penulisan blok program harus ditambahkan indentasi (spasi 2x/4x atau tab).

contoh yang salah:
```bash
print("Halo"); print("teman-teman")
print("Halo", end=" "); print("teman-teman")
umur = 18; kelas=12; print(f"saya berumur {umur} tahun berada di kelas {kelas}")
```
## blok percabangan if
password = "admin123"
if password == "admin123":
print("Selamat Datang Admin")
## blok percabangan for
for i in range(10):
print(i)


contoh yang benar:
## blok percabangan if
password = "admin123"
if password == "admin123":
    print("Selamat Datang Admin")
## blok percabangan for
for i in range(10):
    print(i)

ada beberapa macam blok dalam python, yaitu
Blok Percabangan
Blok Perulangan
Blok Fungsi
Blok Class
Blok Exception
Blok With

Cara Penulisan Komentar
Komentar merupakan baris kode yang tidak akan dieksekusi. Komentar digunakan untuk memberikan informasi tambahan dan untuk menonaktifkan kode. Ada beberapa cara menulis komentar pada pemrograman Python.

Menggunakan Tanda Pagar (#) contoh:
# ini adalah komentar
# menggunakan tanda pagar

Menggunakan tanda petik Selain untuk mengapit teks (string), tanda petik juga dapat digunakan untuk membuat komentar. contoh:
" ini komentar menggunakan tanda petik ganda"
' yang ini menggunakan petik tunggal'

Penulisan komentar menggunakan tanda petik kurang direkomendasikan, biasanya orang lebih memilih meggunakan tanda petik tiga kali. Menggunakan Triple Tanda Petik Sedangkan triple tanda petik biasanya digunakan untuk menuliskan dokumentasi. contoh:

### masih belum ngerti iki piye
class Pagar:
    """kelas pagar digunakan untuk membuat objek pagar. Dibuat hanya sebagai contoh"""
    def __init__(self, warna, tinggi, bahan):
        self.warna = warna
        self.tinggi = tinggi
        self.bahan = bahan

## Mengakses dokumentasi kelas
print Pagar.__doc__
input('\ntekan [enter] untuk melihat bantuan (dokumentasi) kelas: ')
help(Pagar) # untuk melihat dokumentasi kelas

Namun tanda petik juga kurang direkomendasikan untuk selain dokumentasi karena baris yang dicomment dianggap sebagai data string. Hal ini berpengaruh ke penggunaan memori dan kadang membuat error ketika menggunakan workspace tertentu.

