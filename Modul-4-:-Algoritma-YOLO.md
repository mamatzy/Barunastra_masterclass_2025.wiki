## Daftar Isi

- Pengenalan YOLO
> * Apa Itu YOLO?
> * Bagaimana YOLO Bekerja?
> * Kelebihan YOLO
> * Cara Kerja

- Kombinasi yolo dengan opencv & python
> * Contoh Program Simpel
> * Mendeteksi Jika Objek di Sebelah garis

# Pengenalan YOLO
## Object Detection dengan YOLO
YOLO (You Only Look Once) object detection adalah algoritma pembelajaran mendalam (deep learning) yang mendeteksi objek dalam gambar dan video dengan sangat cepat dan akurat dengan menggunakan satu jaringan saraf tunggal, dibandingkan dengan metode tradisional yang memerlukan beberapa langkah. Algoritma ini memproses seluruh gambar dalam satu lintasan untuk memprediksi kotak pembatas (bounding box) dan klasifikasi kelas objek secara serentak, menjadikannya ideal untuk aplikasi waktu nyata seperti mobil tanpa pengemudi dan pengawasan. 
![alt](https://lh5.googleusercontent.com/6qQuk3r8RMlw2_G98xRew1_09VvCLNmIyVSXcTwwe7YemALUbqshhQLLzd9TFnEnXpIMo0OXOI1cjlL4YVV9o9XvUXJ5M4apza9GjGP7LOjUbjXzls8z9VRMDE2jz1sRXkfF_Ezk=s0)


## Konsep Dasar
YOLO memecah gambar input menjadi grid. Setiap sel pada grid bertanggung jawab untuk mendeteksi objek tertentu yang berada dalam sel tersebut. Untuk setiap sel, model akan melakukan prediksi:

Koordinat bounding box (x, y, w, h) untuk objek.
Nilai keyakinan (confidence score) untuk prediksi objek tersebut.
Kategori kelas objek (probabilitas kelas). YOLO dilatih secara end-to-end, artinya seluruh jaringan saraf dilatih bersamaan dari input gambar sampai menghasilkan bounding box dan klasifikasi objek. Hal ini mempermudah model untuk belajar pola deteksi objek secara efisien. YOLO menggunakan fungsi kerugian (loss function) yang menggabungkan kesalahan dari lokasi bounding box (lokalisasi) dan kesalahan dalam klasifikasi objek.
![alt](https://media.geeksforgeeks.org/wp-content/uploads/20200305122535/final_result.jpg)

## Keunggulan
Kecepatan tinggi: Karena pendekatan satu tahap, YOLO jauh lebih cepat dibanding metode lain seperti Faster R-CNN.
Akurasi real-time: Cocok untuk aplikasi yang memerlukan deteksi objek secara real-time seperti autonomous driving, surveillance systems, dan robotics.
Generalisasi yang baik: YOLO dapat mengenali objek dari berbagai ukuran dan lokasi dalam gambar. 
![alt](https://lh5.googleusercontent.com/UMdf0t7xY2h-1Zw4CgqWnmiI7u_l0qzzIPBJzTZiiKOeaA1MqDpqZ1MKnmqpUceQ4S85YpDp98DKncHg0edH_yPhVjFN1-WaWoZUQqXPHQeCcxvW4E7lbjy2pMP56XvmaaPRU03x=s0)

## Cara Kerja
* Gambar dibagi menjadi grid dengan ukuran N x N.
![alt](https://images.datacamp.com/image/upload/v1664382699/Application_of_grid_cells_to_the_original_image_7d3c056d06.png)
* Setiap sel grid bertanggung jawab untuk mendeteksi objek yang berada di dalam area sel tersebut.
![alt](https://images.datacamp.com/image/upload/v1664382700/Identification_of_significant_and_insignificant_grids_d1e80c8bf4.png)
* Untuk setiap sel grid, YOLO akan memprediksi beberapa kotak pembatas (bounding boxes) dan menentukan kemungkinan adanya objek di setiap kotak tersebut.
![alt](https://images.datacamp.com/image/upload/v1664382698/Bounding_box_regression_identification_f530973d75.png)
* Model kemudian melakukan klasifikasi untuk menentukan objek apa yang terdeteksi di setiap bounding box.
![alt](https://images.datacamp.com/image/upload/v1664382698/Process_of_selecting_the_best_grids_for_prediction_393ee31f11.png)



# Kombinasi yolo dengan opencv & python
## Contoh Program menggunakan YOLOv8n
```bash
import cv2
from ultralytics import YOLO

# Load YOLOv8 model (YOLOv8n is the nano version, faster for real-time detection)
model = YOLO('yolov8n.pt')  # You can use other models like 'yolov8s.pt', 'yolov8m.pt', etc.

# Initialize the webcam
cap = cv2.VideoCapture(0)

# Check if the webcam opened correctly
if not cap.isOpened():
    print("Error: Could not open video.")
    exit()

while True:
    # Capture frame-by-frame
    ret, frame = cap.read()

    if not ret:
        print("Failed to grab frame")
        break

    # Perform object detection using YOLOv8
    results = model(frame)

    # Draw bounding boxes and labels on the frame
    annotated_frame = results[0].plot()

    # Display the resulting frame with bounding boxes and labels
    cv2.imshow('YOLOv8 Object Detection', annotated_frame)

    # Press 'q' to exit
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Release the webcam and close the window
cap.release()
cv2.destroyAllWindows()
```