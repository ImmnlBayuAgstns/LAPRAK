# Klasifikasi Gambar Kucing dan Anjing dengan TensorFlow

Folder ini berisi notebook latihan untuk membuat model klasifikasi gambar kucing dan anjing, notebook untuk mencoba model pada gambar baru, serta dataset gambar yang dibagi menjadi data latih dan validasi.

## Isi Folder

- `Latihan_Tensorflow.ipynb` — notebook untuk memuat dan menyiapkan gambar, membangun serta melatih model CNN, lalu menyimpan model.
- `uji_model_tensorflow.ipynb` — notebook untuk memuat model tersimpan dan mencoba prediksi pada gambar yang diunggah.
- `images/train/` — gambar untuk pelatihan, dikelompokkan ke dalam folder `cat/` dan `dog/`.
- `images/val/` — gambar untuk validasi, dengan struktur kelas yang sama.
- `images/train.csv` dan `images/val.csv` — manifest gambar beserta kategori numeriknya.
- `images/train/classname.txt` dan `images/val/classname.txt` — nama kelas (`cat` dan `dog`).

Pada manifest, kategori `0` mewakili `cat` dan kategori `1` mewakili `dog`.

## Teknologi

- Python
- TensorFlow / Keras
- NumPy dan Matplotlib untuk notebook pengujian
- Google Colab

Google Colab dapat digunakan karena notebook saat ini menggunakan Google Drive dan fitur unggah berkas Colab. Jika dijalankan secara lokal, siapkan lingkungan Python dengan TensorFlow, NumPy, Matplotlib, dan Jupyter Notebook terpasang.

## Cara Menjalankan

### Melatih model

1. Buka `Latihan_Tensorflow.ipynb` di Google Colab.
2. Jalankan sel notebook secara berurutan.
3. Sesuaikan lokasi dataset pada notebook. Saat ini notebook mengharapkan arsip `cats&dog.zip` di Google Drive (`MyDrive/Colab Notebooks/`) dan mengekstraknya ke folder `images` di lokasi tersebut. Arsip tersebut tidak disertakan di folder ini; dataset yang tersedia sudah berada di `images/train/` dan `images/val/`. Untuk memakai dataset lokal ini, arahkan `train_dir` dan `validation_dir` ke folder tersebut.
4. Model memakai gambar berukuran `150 × 150` piksel, normalisasi nilai piksel, dan augmentasi pada data latih. Setelah pelatihan, model disimpan sebagai `model_kucing_anjing.h5` di Google Drive. Sesuaikan lokasi penyimpanan jika menjalankan notebook secara lokal.

### Menguji model

1. Pastikan pelatihan sudah menghasilkan `model_kucing_anjing.h5`.
2. Buka `uji_model_tensorflow.ipynb`.
3. Ubah path pada `load_model(...)` agar menunjuk ke file model yang dihasilkan.
4. Jalankan notebook dan unggah gambar yang ingin diuji.

## Catatan

- Kedua notebook berisi path Google Drive yang spesifik untuk lingkungan Colab. Path tersebut perlu disesuaikan bila lokasi berkas berbeda atau notebook dijalankan secara lokal.
- Notebook pengujian saat ini mencetak label `clean` atau `messy`, yang tidak sesuai dengan kelas dataset. Ubah label prediksi tersebut menjadi `cat` atau `dog` sebelum menginterpretasikan hasilnya. Pastikan juga sel pengujian berjalan tanpa kesalahan sintaks/indentasi di lingkungan yang digunakan.
- Akurasi model bergantung pada data dan pengaturan pelatihan; hasil notebook bukan jaminan prediksi benar untuk semua gambar.
