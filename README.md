# Real-Time YOLOv8 Hand-Sign Lock System

Sistem autentikasi kata sandi berbasis gestur tangan (angka 0–9) secara *real-time* yang di-deploy pada **Raspberry Pi 4** dengan webcam, *servo lock*, dan antarmuka registrasi berbasis web.

## Features
- Deteksi gestur tangan angka 0–9 secara *real-time* menggunakan **YOLOv8** dan **OpenCV**.
- Mekanisme penguncian fisik otomatis menggunakan motor servo.
- Antarmuka web untuk pendaftaran dan pengelolaan kata sandi gestur.
- Dilatih pada dataset teraugmentasi sebanyak 9.000 gambar (Roboflow).

## Tech Stack
- **Hardware:** Raspberry Pi 4, USB Webcam, Servo Motor
- **AI & Vision:** Python, YOLOv8, OpenCV, Roboflow
- **Web Interface:** HTML/CSS/JS, Flask/Python Backend *(sesuaikan dengan yang kamu pakai)*

## How to Run
1. Install dependensi: `pip install -r requirements.txt`
2. Jalankan skrip deteksi & kontrol servo: `python main.py` *(sesuaikan nama file)*
