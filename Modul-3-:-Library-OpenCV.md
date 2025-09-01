## Daftar Isi

- Library di python
> * TensorFlow
> * NumPy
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
> * Mengubah Warna Gambar (Color Conversion)
> * Canny Edge
> * Menyimpan Gambar
> * Mengakses Kamera
> * Menambahkan Teks
> * Menggambar Bentuk pada Gambar/Video


# Library/Pustaka
>Library adalah kumpulan kode siap pakai yang memudahkan pemrograman.
Di dunia pemrograman, library juga merupakan tempat penyimpanan, tapi bukan untuk buku, melainkan kumpulan kode yang sebelumnya sudah dikompilasi. Kumpulan kode ini nantinya bisa digunakan dalam sebuah program. Selain kode yang telah dikompilasi sebelumnya, library mungkin juga berisi dokumentasi, data konfigurasi, templat pesan, kelas, nilai, dan sebagainya.

## TensorFlow
>Platform open-source dari Google untuk machine learning dan deep learning.
TensorFlow adalah platform end-to-end open-source untuk membuat aplikasi machine learning atau komputasi numerik cepat yang dibuat dan dirilis oleh Google. Library dasar ini dapat dipakai untuk membuat model deep learning secara langsung atau menggunakan library wrapper untuk menyederhanakan proses yang dibangun di atas TensorFlow.

## NumPy
>Library untuk komputasi numerik, terutama operasi array, aljabar linier, dan transformasi Fourier.
NumPy (Numerical Python) adalah library python yang digunakan untuk bekerja dengan array dan juga memiliki fungsi yang bekerja dalam domain aljabar linier, transformasi fourier, dan matriks.

## Pandas
>Menyediakan struktur data (DataFrame) untuk analisis, manipulasi, dan pembersihan data.
Pandas adalah perpustakaan penting bagi para data scientist. Library untuk machine learning yang bersifat open source ini menyediakan struktur data tingkat tinggi yang fleksibel serta berbagai alat analisis. Penggunaannya memudahkan analisis data, manipulasi data, dan pembersihan data.

## Matplotlib
>Digunakan untuk visualisasi data, membuat grafik, histogram, pie chart, scatter plot, dll.
Jenis library ini bertanggung jawab untuk merencanakan data numerik. Itulah alasan Matplotlib digunakan dalam analisis data. Library python yang bersifat open source ini dapat memplot angka-angka berdefinisi tinggi seperti diagram lingkaran, histogram, scatterplot, grafik, dan lain-lain.

## Pytorch
>Library deep learning dari Facebook, fleksibel dengan dynamic computation graph, mendukung GPU.
PyTorch adalah library open-source untuk machine learning dan deep learning yang dikembangkan oleh Facebook AI Research. PyTorch populer karena mendukung dynamic computation graph sehingga lebih fleksibel dalam pengembangan model. Dengan PyTorch, kita bisa membangun, melatih, dan menguji model neural network dengan sintaks Python yang sederhana. PyTorch juga memiliki integrasi kuat dengan GPU untuk mempercepat komputasi.

## OpenCV
>Library open-source untuk computer vision, pengolahan gambar, dan video.
OpenCV-Python adalah pustaka pemrograman sumber terbuka untuk visi komputer dan pemrosesan gambar. Pustaka ini menyediakan berbagai fungsi untuk operasi gambar dan video, memungkinkan pengembang untuk memproses, menganalisis, dan memanipulasi data visual dalam berbagai aplikasi.




# Computer Vision dengan OpenCV

## Apa itu Computer Vision?
Computer Vision adalah cabang dari kecerdasan buatan (Artificial Intelligence) yang memungkinkan komputer dan sistem untuk mengekstrak informasi dari gambar, video, dan input visual lainnya, kemudian mengambil tindakan atau memberikan rekomendasi berdasarkan informasi yang diperoleh. Tujuan utama dari computer vision adalah untuk membuat komputer dapat "melihat" dan "memahami" dunia visual seperti manusia.

Kemampuan Computer Vision

* Deteksi Objek (Object Detection): Menemukan dan mengidentifikasi objek tertentu dalam gambar atau video. Misalnya, mengenali mobil, pejalan kaki, atau rambu lalu lintas dalam sebuah gambar.
![alt](https://b2633864.smushcdn.com/2633864/wp-content/uploads/2020/06/opencv_selective_search_hierarchical.png?lossy=2&strip=1&webp=1)

* Klasifikasi Gambar (Image Classification): Mengategorikan gambar berdasarkan kelas-kelas tertentu. Sebagai contoh, sistem bisa menentukan apakah sebuah gambar adalah gambar kucing atau anjing.
![alt](https://cdn.sanity.io/images/kuana2sp/production-main/9b53e58d0fcae8dc7ff424d9d15b4d5c02a644e5-1418x539.jpg?w=1080&fit=max&auto=format)

* Segmentasi Gambar (Image Segmentation): Memisahkan setiap piksel dalam gambar berdasarkan area atau objek yang berbeda. Ini bisa digunakan untuk menandai batas objek tertentu dalam gambar.
![alt](https://machinelearningknowledge.ai/wp-content/uploads/2021/03/semantic-segmentation.png)

* Pengenalan Wajah (Facial Recognition): Sistem mengenali wajah individu dalam gambar atau video, sering digunakan dalam aplikasi keamanan dan autentikasi.
![alt](https://machinelearningmastery.com/wp-content/uploads/2019/03/Pipeline-for-the-Multi-Task-Cascaded-Convolutional-Neural-Network-862x1024.png)

* Pelacakan Objek (Object Tracking): Mengikuti pergerakan objek di dalam video. Ini penting dalam aplikasi seperti sistem pengawasan atau pemantauan lalu lintas.
![alt](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*QOJ4KNBl_6bT6iAA9ByOiQ.png)

* Pengenalan Teks (Optical Character Recognition - OCR): Mengubah teks dalam gambar atau dokumen menjadi format yang bisa dibaca oleh komputer, seperti mengenali tulisan tangan atau teks cetak dalam gambar.
![alt](https://images.prismic.io/encord/a36ddfc8-a827-4724-a45d-d519ef96a241_Real+Time+Text+Detection+from+Webcam+Video+Stream+-+Encord.png?auto=compress,format)


## Apa itu OpenCV?
OpenCV adalah library yang dikembangkan sejak 1999 untuk computer vision. Mendukung ribuan algoritma pemrosesan gambar dan ML, digunakan luas di industri maupun riset.Pada tahun 2005, OpenCV digunakan pada Stanley, kendaraan yang memenangkan DARPA Grand Challenge 2005. Setelah itu, pengembangan aktif OpenCV dilanjutkan dengan dukungan dari Willow Garage, dengan Gary Bradsky dan Vadim Pisarevsky memimpin proyek ini. 


## OpenCV-Python
OpenCV Python adalah sebuah pustaka sumber terbuka yang digunakan untuk aplikasi visi komputer dan pemrosesan citra (gambar dan video) menggunakan bahasa pemrograman Python. Pustaka ini menyediakan berbagai fungsi untuk tugas-tugas seperti membaca dan menulis citra, deteksi objek (wajah, gerakan), pelacakan objek, pengenalan objek, hingga membangun lingkungan 3D dari gambar 2


# Memanipulasi Gambar dengan OpenCV

## Membaca dan Menampilkan Gambar
Salah satu tugas dasar dalam Computer Vision adalah membaca dan menampilkan gambar. Berikut adalah contoh kode sederhana untuk membaca dan menampilkan gambar menggunakan OpenCV:
```bash
import cv2

# Membaca gambar dari file
img = cv2.imread('images/images.jpg')

# Menampilkan gambar
cv2.imshow('Gambar', img)

# Menunggu tombol apapun untuk menutup jendela
cv2.waitKey(0)
cv2.destroyAllWindows()
```


## Mengubah Warna Gambar

Konversi gambar ke grayscale sering digunakan dalam OpenCV karena beberapa alasan utama. Menyederhanakan Komputasi Gambar berwarna biasanya terdiri dari tiga saluran (Red, Green, Blue - RGB), sehingga setiap piksel memiliki tiga nilai intensitas warna. Konversi ke grayscale mengubah gambar menjadi satu saluran saja, dengan satu nilai intensitas per piksel. Ini mengurangi kompleksitas data dan mempercepat komputasi dalam banyak algoritma.

```bash
import cv2

# Membaca gambar dari file
img = cv2.imread('images/images.jpg')

# Mengubah gambar menjadi abu abu
gray_img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Menampilkan gambar
cv2.imshow('Gambar', gray_img)

# Menunggu tombol apapun untuk menutup jendela
cv2.waitKey(0)
cv2.destroyAllWindows()
```

## Canny Edge
Canny edge detection adalah sebuah algoritma multi-tahap dalam pengolahan citra yang dikembangkan oleh John F. Canny pada tahun 1986 untuk mengidentifikasi dan mengekstraksi tepi (garis batas) suatu objek dalam gambar secara akurat dan efisien. Metode ini bekerja dengan mengurangi noise, menipiskan tepi menjadi satu piksel, dan mempertahankan piksel tepi yang kuat melalui ambang histeresis, menjadikannya salah satu standar dalam visi komputer untuk tugas-tugas seperti deteksi objek dan analisis citra. 

```bash
import cv2

# Membaca gambar dari file
img = cv2.imread('images/images.jpg')
gray_img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Melakukan deteksi tepi dengan algoritma Canny
edges = cv2.Canny(gray_img, 100, 200) #100 adalah treshold bawah, dan 200 adalah treshold atas

# Menampilkan hasil deteksi tepi
cv2.imshow('Deteksi Tepi', edges)
cv2.waitKey(0)
cv2.destroyAllWindows()
```


## Menyimpan Gambar
Anda dapat menyimpan hasil gambar setelah proses pengolahan dengan menggunakan cv2.imwrite().

```bash
import cv2

# Membaca gambar dari file
img = cv2.imread('images/images.jpg')
gray_img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Menyimpan gambar grayscale ke file baru
cv2.imwrite('gray_image.jpg', gray_img)

cv2.waitKey(0)
cv2.destroyAllWindows()
```


## Mengakses Kamera/Webcam
OpenCV memungkinkan kita untuk menggunakan kamera perangkat untuk melakukan streaming video secara real-time.
```bash
import cv2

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
    cv2.putText(frame, 'Hello Dunia', (10, 30), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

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