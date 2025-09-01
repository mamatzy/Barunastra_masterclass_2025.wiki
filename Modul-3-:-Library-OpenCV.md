## Daftar Isi

- Library di python
> * TensorFlow
> * Numpy
> * Pandas
> * Matplotlib
> * Pytorch
> * OpenCV

- Computer Vision dengan OpenCV
> * Apa itu Computer Vision?
> * Apa itu OpenCV?
> * OpenCV di Python

- Memanipulasi Gambar dengan OpenCV
> * Membaca dan Menampilkan Gambar
> * Mengubah Warna
> * Canny Edge
> * Menyimpan Gambar
> * Mengakses Kamera
> * Menambahkan Teks
> * Menambahkan Bentuk


# Library/Pustaka

Di dunia pemrograman, library juga merupakan tempat penyimpanan, tapi bukan untuk buku, melainkan kumpulan kode yang sebelumnya sudah dikompilasi. Kumpulan kode ini nantinya bisa digunakan dalam sebuah program. Selain kode yang telah dikompilasi sebelumnya, library mungkin juga berisi dokumentasi, data konfigurasi, templat pesan, kelas, nilai, dan sebagainya.

## TensorFlow
TensorFlow adalah platform end-to-end open-source untuk membuat aplikasi machine learning atau komputasi numerik cepat yang dibuat dan dirilis oleh Google. Library dasar ini dapat dipakai untuk membuat model deep learning secara langsung atau menggunakan library wrapper untuk menyederhanakan proses yang dibangun di atas TensorFlow.

## Numpy
NumPy (Numerical Python) adalah library python yang digunakan untuk bekerja dengan array dan juga memiliki fungsi yang bekerja dalam domain aljabar linier, transformasi fourier, dan matriks.
Pandas
Pandas adalah perpustakaan penting bagi para data scientist. Library untuk machine learning yang bersifat open source ini menyediakan struktur data tingkat tinggi yang fleksibel serta berbagai alat analisis. Penggunaannya memudahkan analisis data, manipulasi data, dan pembersihan data.

## Matplotlib
Jenis library ini bertanggung jawab untuk merencanakan data numerik. Itulah alasan Matplotlib digunakan dalam analisis data. Library python yang bersifat open source ini dapat memplot angka-angka berdefinisi tinggi seperti diagram lingkaran, histogram, scatterplot, grafik, dan lain-lain.

## Pytorch
Jenis library ini bertanggung jawab untuk merencanakan data numerik. Itulah alasan Matplotlib digunakan dalam analisis data. Library python yang bersifat open source ini dapat memplot angka-angka berdefinisi tinggi seperti diagram lingkaran, histogram, scatterplot, grafik, dan lain-lain.

## OpenCV
OpenCV-Python adalah pustaka pemrograman sumber terbuka untuk visi komputer dan pemrosesan gambar. Pustaka ini menyediakan berbagai fungsi untuk operasi gambar dan video, memungkinkan pengembang untuk memproses, menganalisis, dan memanipulasi data visual dalam berbagai aplikasi.




# Computer Vision dengan OpenCV

## Apa itu Computer Vision?
Computer Vision adalah cabang dari kecerdasan buatan (Artificial Intelligence) yang memungkinkan komputer dan sistem untuk mengekstrak informasi dari gambar, video, dan input visual lainnya, kemudian mengambil tindakan atau memberikan rekomendasi berdasarkan informasi yang diperoleh. Tujuan utama dari computer vision adalah untuk membuat komputer dapat "melihat" dan "memahami" dunia visual seperti manusia.

Kemampuan Computer Vision

* Deteksi Objek (Object Detection): Menemukan dan mengidentifikasi objek tertentu dalam gambar atau video. Misalnya, mengenali mobil, pejalan kaki, atau rambu lalu lintas dalam sebuah gambar.


* Klasifikasi Gambar (Image Classification): Mengategorikan gambar berdasarkan kelas-kelas tertentu. Sebagai contoh, sistem bisa menentukan apakah sebuah gambar adalah gambar kucing atau anjing.

* Segmentasi Gambar (Image Segmentation): Memisahkan setiap piksel dalam gambar berdasarkan area atau objek yang berbeda. Ini bisa digunakan untuk menandai batas objek tertentu dalam gambar.

* Pengenalan Wajah (Facial Recognition): Sistem mengenali wajah individu dalam gambar atau video, sering digunakan dalam aplikasi keamanan dan autentikasi.

* Pelacakan Objek (Object Tracking): Mengikuti pergerakan objek di dalam video. Ini penting dalam aplikasi seperti sistem pengawasan atau pemantauan lalu lintas.

* Pengenalan Teks (Optical Character Recognition - OCR): Mengubah teks dalam gambar atau dokumen menjadi format yang bisa dibaca oleh komputer, seperti mengenali tulisan tangan atau teks cetak dalam gambar.


## Apa itu OpenCV?
OpenCV dibangun oleh Gary Bradski di Intel pada 1999, dan rilisan pertamanya keluar di tahun 2000. Vadim Pisarevsky bergabung dengan Gary Bradsky untuk memimpin tim perangkat lunak OpenCV Intel di Rusia. Pada tahun 2005, OpenCV digunakan pada Stanley, kendaraan yang memenangkan DARPA Grand Challenge 2005. Setelah itu, pengembangan aktif OpenCV dilanjutkan dengan dukungan dari Willow Garage, dengan Gary Bradsky dan Vadim Pisarevsky memimpin proyek ini. Saat ini, OpenCV mendukung berbagai algoritma terkait Computer Vision dan Pembelajaran Mesin (Machine Learning) yang terus berkembang setiap harinya. 


## OpenCV-Python
OpenCV-Python adalah library untuk Python yang dirancang untuk menyelesaikan masalah Computer Vision. Python adalah bahasa pemrograman umum yang dimulai oleh Guido van Rossum dan menjadi sangat populer dengan cepat, terutama karena kesederhanaan dan keterbacaan kodenya. Python memungkinkan pemrogram untuk mengekspresikan ide dalam baris kode yang lebih sedikit tanpa mengurangi keterbacaan. Dibandingkan dengan bahasa seperti C/C++, Python lebih lambat. Namun, Python dapat dengan mudah diperluas dengan C/C++, yang memungkinkan kita menulis kode yang membutuhkan komputasi intensif dalam C/C++ dan membuat pembungkus (wrapper) Python yang dapat digunakan sebagai modul Python. Ini memberikan dua keuntungan: pertama, kode secepat kode asli C/C++ (karena kode C++ asli yang bekerja di latar belakang), dan kedua, lebih mudah untuk menulis kode dalam Python dibandingkan C/C++.


# Memanipulasi Gambar dengan OpenCV

## Membaca dan Menampilkan Gambar
Salah satu tugas dasar dalam Computer Vision adalah membaca dan menampilkan gambar. Berikut adalah contoh kode sederhana untuk membaca dan menampilkan gambar menggunakan OpenCV:
```bash
import cv2

# Membaca gambar dari file
img = cv2.imread('path_to_image.jpg')

# Menampilkan gambar
cv2.imshow('Gambar', img)

# Menunggu tombol apapun untuk menutup jendela
cv2.waitKey(0)
cv2.destroyAllWindows()
```


## Mengubah Warna Gambar
OpenCV mendukung banyak konversi warna. Salah satu yang paling sering digunakan adalah konversi dari BGR ke Grayscale. Konversi gambar ke grayscale sering digunakan dalam OpenCV karena beberapa alasan utama:

Menyederhanakan Komputasi Gambar berwarna biasanya terdiri dari tiga saluran (Red, Green, Blue - RGB), sehingga setiap piksel memiliki tiga nilai intensitas warna. Konversi ke grayscale mengubah gambar menjadi satu saluran saja, dengan satu nilai intensitas per piksel. Ini mengurangi kompleksitas data dan mempercepat komputasi dalam banyak algoritma.
Lebih fokus pada Informasi Intensistas cahaya Banyak tugas dalam Computer Vision, seperti deteksi tepi atau segmentasi gambar, lebih bergantung pada informasi intensitas cahaya daripada warna. Dengan menggunakan gambar grayscale, kita dapat fokus pada perubahan intensitas cahaya yang lebih penting untuk beberapa aplikasi seperti deteksi objek. 


```bash
# Konversi gambar menjadi grayscale
gray_img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Menampilkan gambar grayscale
cv2.imshow('Gambar Grayscale', gray_img)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

## Canny Edge
Kebutuhan Algoritma Tertentu Banyak algoritma dalam pengolahan gambar, seperti deteksi wajah, deteksi tepi (Canny Edge Detection), dan pengenalan objek, bekerja lebih efektif dengan gambar grayscale. Penggunaan gambar berwarna sering kali tidak memberikan keuntungan tambahan pada algoritma ini.
Efisiensi Memory Gambar grayscale membutuhkan lebih sedikit ruang memori dibandingkan gambar berwarna. Ini berguna untuk aplikasi dengan batasan memori atau ketika bekerja dengan dataset besar.

Berikut adalah contoh dari program untuk mengubah warna gambar:
Deteksi Tepi dengan Canny Edge Detection
Deteksi tepi adalah teknik penting dalam Computer Vision. OpenCV menyediakan fungsi Canny() untuk mendeteksi tepi pada gambar. Fungsi ini berguna untuk mengurangi noise dan mengurangi data yang tidak perlu diproses.

```bash
# Melakukan deteksi tepi dengan algoritma Canny
edges = cv2.Canny(gray_img, 100, 200)

# Menampilkan hasil deteksi tepi
cv2.imshow('Deteksi Tepi', edges)
cv2.waitKey(0)
cv2.destroyAllWindows()
```


## Menyimpan Gambar
Anda dapat menyimpan hasil gambar setelah proses pengolahan dengan menggunakan cv2.imwrite().

# Menyimpan gambar grayscale ke file baru
```bash
cv2.imwrite('gray_image.jpg', gray_img)
```


## Mengakses Kamera/Webcam
OpenCV memungkinkan kita untuk menggunakan kamera perangkat untuk melakukan streaming video secara real-time.
```bash
# Mengakses kamera (0 adalah default kamera pertama)
cap = cv2.VideoCapture(0)

while True:
    # Membaca frame dari kamera
    ret, frame = cap.read()
    
    # Menampilkan frame
    cv2.imshow('Video Streaming', frame)
    
    # Keluar jika tombol 'q' ditekan
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Melepaskan objek kamera dan menutup jendela
cap.release()
cv2.destroyAllWindows()
```


## Menambahkan Teks pada Video
Untuk menambahkan teks di atas video atau gambar, kita dapat menggunakan fungsi cv2.putText(). Berikut adalah contoh menambahkan teks "Hello OpenCV" di sudut kiri atas frame video:
```bash
import cv2

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # Menambahkan teks pada video
    font = cv2.FONT_HERSHEY_SIMPLEX
    cv2.putText(frame, 'Hello OpenCV', (10, 30), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

    cv2.imshow('Video Streaming', frame)
    
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```
Parameter cv2.putText():


* frame: Gambar atau frame di mana teks akan ditambahkan.
* 'Hello OpenCV': Teks yang ingin ditampilkan.
* (10, 30): Koordinat posisi teks pada gambar (x, y).
* font: Jenis font untuk teks.
* 1: Ukuran teks.
* (255, 255, 255): Warna teks dalam format BGR (putih dalam contoh ini).
* 2: Ketebalan garis teks.
* cv2.LINE_AA: Jenis garis yang digunakan (Anti-Aliasing).


## Menggambar Bentuk 
OpenCV menyediakan fungsi untuk menggambar bentuk seperti garis, lingkaran, persegi panjang, dll. Berikut contohnya:
```bash
import cv2

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # Menggambar persegi panjang
    cv2.rectangle(frame, (50, 50), (200, 200), (0, 255, 0), 3)

    # Menggambar lingkaran
    cv2.circle(frame, (300, 300), 50, (0, 0, 255), -1)

    # Menggambar garis
    cv2.line(frame, (100, 100), (400, 400), (255, 0, 0), 5)

    # Menampilkan video dengan shape
    cv2.imshow('Video Streaming with Shapes', frame)
    
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break
cap.release()
cv2.destroyAllWindows()
```


Fungsi untuk menggambar shapes:
```bash
cv2.rectangle(frame, start_point, end_point, color, thickness) untuk menggambar persegi panjang.
cv2.circle(frame, center_point, radius, color, thickness) untuk menggambar lingkaran.
cv2.line(frame, start_point, end_point, color, thickness) untuk menggambar garis.
```