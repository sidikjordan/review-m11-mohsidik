Review Paper dan GitHub: Deteksi Objek Real-Time pada Citra Lini Produksi/Kamera
> **Catatan:** ini hanya contoh. Topik PlantVillage sudah dibahas di materi, jadi **jangan dipakai** untuk tugas Anda. Pilih permasalahan dan referensi Anda sendiri.

Nama: Moh Sidik 
NPM: 1052600033  
Mata kuliah: Implementasi AI – Pertemuan 11
---
1. Permasalahan
Inspeksi visual manual pada lini produksi—seperti mendeteksi cacat komponen, produk salah pasang, atau ketidakpatuhan APD pekerja berjalan lambat, mudah menimbulkan kelelahan fisik pada operator, dan rentan terlewat saat terjadi motion blur atau perubahan pencahayaan. Deteksi objek real-time berbasis kamera memungkinkan sistem memberi peringatan otomatis secara langsung di jalur produksi.
Jenis data: gambar

2. Referensi
Judul paper	YOLOv7: Trainable Bag-of-Freebies Sets New State-of-the-Art for Real-Time Object Detectors
Penulis & tahun	Chien-Yao Wang, Alexey Bochkovskiy, Hong-Yuan Mark Liao (2022/2023)
Jurnal / konferensi	CVPR / arXiv preprint
DOI / link paper	https://arxiv.org/abs/2207.02696
Repositori GitHub	https://github.com/WongKinYiu/yolov7

3. Metode
Pendekatan utamanya memakai Deep Learning berupa detektor objek satu tahap (single-stage object detector) YOLOv7, yang mengekstraksi fitur citra secara hierarkis (dari tepi/tekstur ke bagian objek hingga objek utuh) tanpa rekayasa fitur manual seperti HOG/histogram pada Machine Learning klasik. Strategi trainable bag-of-freebies meningkatkan akurasi pelatihan tanpa menambah beban inferensi saat real-time..

4. Alur Proses
Data: citra kamera lini produksi atau dataset inspeksi industri/komponen dengan anotasi bounding box (format YOLO/COCO), dipisah antar-frame/sesi agar tidak terjadi kebocoran data.
Pra-pemrosesan: resize dengan letterbox padding, normalisasi intensitas piksel, serta augmentasi pencahayaan (brightness/contrast), flip/rotation terbatas, dan mosaic ringan.
Pemodelan: melatih arsitektur YOLOv7 (varian ringan/standar sesuai kebutuhan latensi) dengan loss lokalisasi, objectness, dan klasifikasi.
Evaluasi: mengukur mAP@0.5, mAP@0.5:0.95, Precision, Recall, F1-score, confusion matrix, error analysis, serta kecepatan FPS/latency.

5. Kelebihan
Menyeimbangkan akurasi deteksi multi-objek/multi-skala dengan kecepatan inferensi real-time.
Mendukung transfer learning dan optimasi bobot untuk berbagai skenario kamera.
Repositori terbuka memudahkan replikasi eksperimen dan adaptasi ke custom dataset.

6. Keterbatasan
Sensitif terhadap domain shift (perubahan lampu pabrik, sudut kamera bergeser, oklusi, atau motion blur ekstrem).
Ketidakseimbangan kelas (cacat jauh lebih jarang dari produk normal) dapat menurunkan recall kelas minoritas jika tidak ditangani.
Pelatihan dan tuning membutuhkan komputasi GPU yang memadai.

7. Insight
Akurasi offline yang tinggi belum menjamin keandalan di jalur produksi. Untuk mini project, saya perlu menjaga split data bebas bocor, mengkaji trade-off precision–recall (karena false negative cacat kritis berisiko tinggi), dan merencanakan monitoring drift setelah deployment.

9. Uji Coba di Google Colab
Notebook yang dicoba: https://colab.research.google.com/drive/1lhwXJvX8F92qrjIZPop8wKGqUm7zFFn3?usp=sharing

<img width="423" height="307" alt="image" src="https://github.com/user-attachments/assets/96e65820-f232-4e0e-a1c5-23e465d97c80" />

Contoh jika error:
Pada awalnya muncul ERROR: Failed to build 'numpy' when getting requirements to build wheel.
Setelah saya cek, requirements.txt dari repo YOLOv7 meminta numpy versi lama (<1.24.0), sedangkan Google Colab sudah memakai Python 3.13. Versi NumPy lama tidak kompatibel dengan Python 3.13 sehingga gagal di-compile dari source code.
Solusi: Saya gunakan Patch torch.load agar kompatibel dengan PyTorch 2.6+, dan melewati pip install -r requirements.txt karena semua library utama seperti torch, numpy, opencv, dan matplotlib sudah terpasang di Colab. Setelah itu saya jalankan inferensi, kemudian dilanjutkan dengan menampilkan hasil deteksi.

9. Sumber
Wang, C.-Y., Bochkovskiy, A., & Liao, H.-Y. M. (2022/2023). YOLOv7: Trainable Bag-of-Freebies Sets New State-of-the-Art for Real-Time Object Detectors. https://arxiv.org/abs/2207.02696
Repositori GitHub YOLOv7: https://github.com/WongKinYiu/yolov7
