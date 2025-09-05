## Daftar Isi

- [Percabangan](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#percabangan)
> * [Percabangan If](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#percabangan)
> * [Cara Penulisan](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#percabangan-if)
> * [Flowchart](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#cara-penulisan)
> * [Percabangan If-Else](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#percabangan-if-else)
> * [Percabangan If-Elif-Else](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#percabangan-if-elif-else)
> * [Percabangan Bersarang](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#percabangan-bersarang)

- [Perulangan](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#perulangan)
> * [Perulangan For](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#perulangan-for)
> * [Perulangan While](https://github.com/mamatzy/Barunastra_masterclass_2025/wiki/Modul-2-:-Pengkondisian-dan-Perulangan#perulangan-while)




# Percabangan
Percabangan memungkinkan kita untuk menentukan kode manakah yang akan kita eksekusi berdasarkan suatu kondisi. Percabangan di bahasa python ada 3, yaitu if, else/if, if-elif-else.


## Percabangan if
Percabangan if digunakan saat terdapat satu pilihan keputusan.
Cara kerja percabangan if yaitu memeriksa dan mengevaluasi suatu kondisi untuk menentukan apakah instruksi selanjutnya dalam bracket akan dijalankan atau tidak oleh program.
Jika kondisi tersebut bernilai TRUE (1), kode yang di dalam bracket akan dieksekusi.
Sebaliknya jika kondisi tersebut bernilai FALSE (0), kode yang di dalam bracket tidak akan dieksekusi.


## Cara Penulisan
Penulisan blok if, harus diberikan indentasi tab atau spasi 2x.

syntax:
```bash
if condition:
    # body of if statement
```

❌ Contoh penulisan yang salah:
```bash
if lulus == "tidak":
print("Kamu harus ikut remidi")
```

✔️ Contoh penulisan yang benar:
```bash
if lulus == "tidak":
    print("kamu harus ikut remidi")
```


### Study Case #1
Kalau kita tidak lulus dalam ujian, maka kita ikut remidi. Sedangkan, kalau lulus akan naik kelas.

Code
```bash
lulus = input("Apakah kamu lulus? [ya/tidak]: ")
if lulus == "tidak":
   print("yahh.. kamu harus ikut remed")
```

Input #1
```bash
tidak
```

Output #1
```bash
Apakah kamu lulus? [ya/tidak]: yahh.. kamu harus ikut remed
```

namun jika kalian memasukkan selain kata "tidak" maka tidak akan ada yang tampil

Input #2
```bash
ya
```

Output #2
```bash
Apakah kamu lulus? [ya/tidak]: 
```



### Study Case #2

```bash
total_belanja = input("Total belanja: Rp ")
# jumlah yang harus dibayar adalah berapa total belanjaannya
# tapi kalau dapat diskon akan berkurang
bayar = total_belanja
# jika dia belanja di atas 100rb maka berikan bonus dan diskon
if total_belanja > 100000:
    print("Kamu mendapatkan bonus minuman dingin")
    print("dan diskon 5%")
    # hitung diskonnya
    diskon = total_belanja * 5/100 #5%
    bayar = total_belanja - diskon
# cetak struk
print("Total yang harus dibayar: Rp %s" % bayar)
print("Terima kasih sudah berbelanja")
print("Datang lagi yaa...")
```



## Percabangan If-Else
Percabangan if-else digunakan saat terdapat dua pilihan keputusan.

Syntax
```bash
if condition:
    # body of if statement
else:
    # body of else statement
```


Di sini, jika pernyataan condition dalam if bernilai:
True - body if dieksekusi, dan body else dilewati.
False - body else dieksekusi, dan body if dilewati


### Study Case #1
Kalau kita tidak lulus dalam ujian, maka kita ikut remidi. Sedangkan, kalau lulus akan naik kelas.
Flowchart

## Flowchart
![image](https://github.com/user-attachments/assets/1a567e98-a5cc-4ce9-ada8-bf05d5e4c7da)

Code
```bash
lulus = input("Apakah kamu lulus? [ya/tidak]: ")
if lulus == "tidak":
   print("yahh.. kamu harus ikut remed")
else:
   print("yipiyey kamu naik kelas :D")
```


Input #1
```bash
tidak
```


Output #1
```bash
Apakah kamu lulus? [ya/tidak]: yahh.. kamu harus ikut remed
```

Input #2
```bash
ya
```

Output #2
```bash
Apakah kamu lulus? [ya/tidak]: yipiyey kamu naik kelas :D
```

## Percabangan If-Elif-Else
Percabangan if-elif-else digunakan saat terdapat lebih dari dua pilihan keputusan.
Syntax
```bash
if condition1:
    # code block 1
elif condition2:
    # code block 2
else: 
    # code block 3
```

Di Sini,
if condition1 - Jika condition1 bernilai true, maka program akan mengeksekusi blok kode 1.
elif condition2 - Jika condition1 bernilai false, maka program akan memeriksa condition2. Jika condition2 bernilai true, maka program akan mengeksekusi blok kode 2.
else - Jika condition1 dan condition2 bernilai false, program secara default akan mengeksekusi blok kode 3.

### Study Case #1
```bash
lulus = input("Apakah kamu lulus? [ya/tidak]: ")
if lulus == "tidak":
   print("yahh.. kamu harus ikut remed")
elif lulus == "ya":
   print("yey selamat")
else :
   print("ngetik yang bener cu")
```

Input #1
```bash
tidak
```

Output #1
```bash
Apakah kamu lulus? [ya/tidak]: yahh.. kamu harus ikut remed
```

Input #2
```bash
ya
```

Output #2
```bash
Apakah kamu lulus? [ya/tidak]: yey selamat
```

Input #3
```bash
awikwok
```

Output #3
```bash
Apakah kamu lulus? [ya/tidak]: ngetik yang bener cu
```

## Percabangan Bersarang
flowchart
![image](https://github.com/user-attachments/assets/24d42f78-feb1-44fb-a71b-ea3176408091)

Syntax
```bash
if (condition1):
   # Executes when condition1 is true
   if (condition2): 
      # Executes when condition2 is true
   # if Block is end here
# if Block is end here
```

### Study Case #1
```bash
x = 41
if x > 10:
  print("Above ten,")
  if x > 20:
    print("and also above 20!")
  else:
    print("but not above 20.")
else:
   print("Under TEN!")
```

Output
```bash
Above ten,
and also above 20!
```

# Perulangan
Perulangan dalam bahasa pemrograman berfungsi menyuruh komputer melakukan sesuatu secara berulang-ulang. Terdapat dua jenis perualangan dalam bahasa pemrograman python, yaitu perulangan dengan for dan while.

Perulangan for disebut counted loop (perulangan yang terhitung), sementara perulangan while disebut uncounted loop (perulangan yang tak terhitung). Perbedaannya adalah perulangan for biasanya digunakan untuk mengulangi kode yang sudah diketahui banyak perulangannya. Sementara while untuk perulangan yang memiliki syarat dan tidak tentu berapa banyak perulangannya.

## Perulangan For

Syntax
```bash
for index in range(banyak_perulangan):
    # jalankan kode ini
    # jalankan juga kode ini
#kode ini tidak akan diulang karena berada di luar for
```

### Study Case #1
```bash
ulang = 10
for i in range(ulang):
    print(f"Perulangan ke-{i}")
```

Output
```bash
Perulangan ke-0
Perulangan ke-1
Perulangan ke-2
Perulangan ke-3
Perulangan ke-4
Perulangan ke-5
Perulangan ke-6
Perulangan ke-7
Perulangan ke-8
Perulangan ke-9
```


## Study Case #2
Pernyataan break dalam Python adalah sebuah instruksi kontrol perulangan yang digunakan untuk menghentikan perulangan (baik for maupun while) seketika saat kondisi tertentu terpenuhi. Ketika break dieksekusi, kontrol program langsung keluar dari loop dan dilanjutkan ke pernyataan berikutnya setelah blok loop tersebut. Berikut contohnya:
```bash
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  print(x) 
  if x == "banana":
    break
```


Output
```bash
apple
banana
```

### Study Case #3
Continue statement dalam Python adalah sebuah pernyataan kontrol perulangan yang menginterupsi iterasi saat ini dan langsung melanjutkan ke iterasi berikutnya dari sebuah loop for atau while. Ini berarti kode di bawah pernyataan continue dalam iterasi tersebut akan dilewati, dan eksekusi akan kembali ke awal loop untuk memulai iterasi selanjutnya.

```bash
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  if x == "banana":
    continue
  print(x)
```

Output
```bash
apple
cherry
```

## Perulangan While
Dengan perulangan while kita dapat mengeksekusi sekumpulan pernyataan selama kondisinya True (benar).

Syntax
```bash
while <condition>:
    # jalankan kode ini
# kode ini berada di luar perulangan while
```


### Study Case #1
```bash
i = 1
while i < 6:
  print(i)
  i += 1
```


Output
```bash
1
2
3
4
5
```

### Study Case #2
Pernyataan break dalam Python adalah sebuah instruksi kontrol perulangan yang digunakan untuk menghentikan perulangan (baik for maupun while) seketika saat kondisi tertentu terpenuhi. Ketika break dieksekusi, kontrol program langsung keluar dari loop dan dilanjutkan ke pernyataan berikutnya setelah blok loop tersebut. Berikut contohnya:
```bash
i = 1
while i < 6:
  print(i)
  if i == 3:
    break
  i += 1
```

Output
```bash
1
2
3
```

### Study Case #3
Continue statement dalam Python adalah sebuah pernyataan kontrol perulangan yang menginterupsi iterasi saat ini dan langsung melanjutkan ke iterasi berikutnya dari sebuah loop for atau while. Ini berarti kode di bawah pernyataan continue dalam iterasi tersebut akan dilewati, dan eksekusi akan kembali ke awal loop untuk memulai iterasi selanjutnya.
```bash
i = 0
while i < 6:
  i += 1
  if i == 3:
    continue
  print(i)
```

Output
```bash
1
2
4
5
6
```