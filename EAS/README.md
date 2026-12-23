# UAS Robotika - AI untuk Kendali: Robot BNU Gen 2 dengan YOLOv8 (Dataset Sendiri)

Robot ESP32 bergerak berdasarkan objek yang dideteksi kamera. Model YOLOv8n di-*fine-tune*
pada **dataset buatan sendiri**, bukan dataset COCO bawaan, sehingga datasetnya berbeda
dari anggota kelompok lain.

## Struktur folder
```
Robotika/UAS/
  Robot/Robot.ino            # firmware ESP32 (terima perintah serial 0-4)
  scripts/
    01_collect_images.py     # ambil foto dataset dari webcam
    02_train.py              # training YOLOv8n + ringkasan metrik
    03_robot_yolo.py         # kendali robot (atau --no-serial untuk tes tanpa robot)
    train_colab.ipynb        # training di Google Colab (GPU)
  dataset/data.yaml          # template konfigurasi dataset
  results/                   # taruh grafik, confusion matrix, metrics_summary.json, video demo
  requirements.txt
```

## Langkah (urutan kerja hari ini)
1. **Pilih 2-3 kelas objek** (lihat saran di chat). Contoh: `botol`, `kardus`.
2. **Ambil foto** (10-15 menit):
   `python scripts/01_collect_images.py botol kardus`
   Target 40-60 foto per kelas, variasikan jarak, sudut, cahaya, latar.
3. **Beri label** di Roboflow (gratis, lewat browser): buat project *Object Detection*,
   upload foto, gambar kotak per objek, *Generate version* (resize 640), lalu *Export* format **YOLOv8**
   dan unduh zip-nya.
4. **Training** (10-20 menit):
   - Disarankan di Colab: buka `scripts/train_colab.ipynb`, aktifkan GPU, upload zip dataset.
   - Atau lokal: `pip install -r requirements.txt` lalu `python scripts/02_train.py --data dataset/data.yaml --epochs 50`
5. **Salin `best.pt`** ke folder UAS, edit `RULES` di `scripts/03_robot_yolo.py` agar nama kelasnya sama
   dengan datasetmu, lalu tes dulu tanpa robot:
   `python scripts/03_robot_yolo.py --model best.pt --no-serial`
6. **Jalankan dengan robot** (upload `Robot/Robot.ino` ke ESP32 dulu, cek nomor COM):
   `python scripts/03_robot_yolo.py --model best.pt --port COM5 --record results/demo.mp4`
7. Simpan grafik training, `metrics_summary.json`, dan video demo di `results/`, lalu isi draft paper
   dan push seluruh folder ke GitHub.

## Logika kendali
| Kondisi | Perintah |
|---|---|
| Tidak ada objek | maju (mencari) |
| Objek terdeteksi, masih jauh | maju (mendekat) |
| Objek terdeteksi, sudah dekat (luas bbox >= `--near`) | sesuai `RULES` per kelas (stop / kiri / kanan / mundur) |

Perintah serial: `1` maju, `2` kiri, `3` kanan, `4` mundur, `0` berhenti. Robot selalu dihentikan saat program keluar
atau kamera gagal dibaca.

## Catatan
- Nilai `--near` (default 0.25) dan `--conf` (default 0.5) perlu disetel saat uji coba di lantai.
- Kalau robot terlalu "goyang", naikkan `STABLE_FRAMES` di `03_robot_yolo.py`.
