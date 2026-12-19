# 🖐️ Hand Effects: Camera Party

Efek AR real-time yang dikontrol dengan **gesture tangan** lewat webcam. Kepalkan tangan dengan jempol ke bawah dan langit berubah jadi badai petir. Bentuk love dengan jari dan hati-hati imut melayang di belakangmu. Angkat gesture metal dan layar berubah jadi disko penuh laser.

Dibuat dengan **Python + OpenCV + MediaPipe**. Semua diproses **secara lokal di komputermu**, tidak ada video yang dikirim ke mana pun.

<!-- Ganti dengan GIF/screenshot demo kamu -->
<!-- ![Demo](docs/demo.gif) -->

---

## ✨ Fitur

| Gesture | Efek |
|---|---|
| 👎 **Jempol ke bawah** | Langit badai, hujan, dan petir di belakang badan (dua tangan = lebih deras) |
| 🤏 **Love jari** (jempol + telunjuk bertemu) | Latar pink-ungu dengan hati imut melayang + hati besar berdenyut di atas tangan |
| 🫶 **Love dua tangan** (kedua jempol & telunjuk bertemu) | Seperti love jari, tapi lebih ramai |
| 🤘 **Metal** (telunjuk + kelingking) | Disko, sorot lampu warna-warni, dan laser di belakang badan |

Fitur tambahan:
- **Segmentasi badan**: efek latar muncul *di belakang* badanmu, bukan menimpa wajah.
- **Pemilih kamera interaktif** dengan preview langsung (backend, format, dan resolusi bisa diganti).
- Label jumlah jari dan nama jari yang terangkat untuk tiap tangan.
- Mode layar penuh dan ukuran jendela bisa diatur saat berjalan.

---

## 📋 Persyaratan

- **Windows 10/11** (sudah diuji). Linux/macOS kemungkinan jalan, tapi backend kamera perlu disesuaikan.
- **Python 3.10 – 3.12** (disarankan 3.12)
- Webcam

> ⚠️ Kode ini memakai `mediapipe.solutions`, yang **sudah dihapus di MediaPipe versi baru**. Karena itu versi dikunci ke `0.10.21`. Lihat [Troubleshooting](#-troubleshooting) kalau ada masalah instalasi.

---

## 🚀 Instalasi

```bash
# 1. Clone repo
git clone https://github.com/USERNAME/hand-effects.git
cd hand-effects

# 2. Buat virtual environment (disarankan Python 3.12)
py -3.12 -m venv .venv

# 3. Aktifkan (PowerShell)
.venv\Scripts\activate
# Kalau diblokir:
#   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# 4. Install dependensi
pip install -r requirements.txt
```

Isi `requirements.txt`:

```
mediapipe==0.10.21
opencv-contrib-python==4.10.0.84
numpy<2
```

---

## ▶️ Cara Menjalankan

```bash
python hand_effects.py
```

1. Jendela **"Pilih Kamera"** muncul lebih dulu. Tekan `n` / `p` sampai gambar webcam tampil, lalu **ENTER** untuk mulai.
2. Di jendela **"Hand Effects"**, tunjukkan gesture ke kamera dan efek akan muncul.

### ⌨️ Kontrol keyboard

**Jendela Pilih Kamera**

| Tombol | Fungsi |
|---|---|
| `n` / `p` | Kamera berikutnya / sebelumnya |
| `b` | Ganti backend (MSMF / DSHOW / AUTO) |
| `f` | Ganti format (default / MJPG / YUY2) |
| `r` | Ganti resolusi |
| `ENTER` | Pakai kamera ini |
| `q` | Keluar |

**Jendela Hand Effects**

| Tombol | Fungsi |
|---|---|
| `f` | Layar penuh |
| `+` / `-` | Perbesar / perkecil jendela |
| `c` | Ganti kamera |
| `q` | Keluar |

---

## ⚙️ Konfigurasi

Atur di bagian atas `hand_effects.py`:

| Variabel | Fungsi | Default |
|---|---|---|
| `DISPLAY_WIDTH` | Lebar jendela tampilan | `700` |
| `PROCESS_WIDTH` | Lebar gambar untuk deteksi (makin kecil makin ringan) | `640` |
| `MODEL_COMPLEXITY` | `1` = lebih akurat, `0` = lebih ringan | `1` |
| `HOLD_TIME` | Lama efek bertahan setelah gesture hilang (detik) | `0.10` |
| `HEART_SPAWN_EVERY` | Hati muncul tiap N frame (makin besar makin jarang) | `2` |
| `HEART_MAX_PARTICLES` | Batas partikel hati di layar | `70` |

Untuk performa lebih ringan, ganti `model_selection=1` jadi `0` pada `SelfieSegmentation(...)`.

---

## 🧩 Menambah Gesture Sendiri

Semua gesture berbasis 21 titik landmark tangan MediaPipe.

1. Buat fungsi deteksi, misalnya:
   ```python
   def is_peace(lm, up):
       return up[1] and up[2] and not up[3] and not up[4]
   ```
   `up` adalah list `[jempol, telunjuk, tengah, manis, kelingking]` berisi `True/False`.
2. Buat class efeknya dengan method `update_draw(frame, active, power, mask, now)`.
3. Daftarkan di `main()`: tambahkan di `counts`, `last_seen`, `power`, cek gesture-nya di loop, lalu panggil efeknya.

---

## 🛠️ Troubleshooting

**`AttributeError: module 'mediapipe' has no attribute 'solutions'`**
MediaPipe terlalu baru. Pakai Python 3.10–3.12 dan pasang versi yang dikunci:
```bash
pip install mediapipe==0.10.21
```

**`AttributeError: module 'cv2' has no attribute 'CAP_MSMF'`**
Beberapa paket OpenCV terpasang bersamaan dan saling menimpa. Bersihkan lalu pasang satu saja:
```bash
pip uninstall -y opencv-python opencv-contrib-python opencv-python-headless opencv-contrib-python-headless
pip install opencv-contrib-python==4.10.0.84
```

**Layar hitam / `can't grab frame` / error MSMF `-1072875772`**
Di jendela Pilih Kamera, tekan `b` untuk ganti ke **DSHOW**, lalu `f` untuk **MJPG**. Pastikan kamera tidak dipakai aplikasi lain (Chrome, OBS, Zoom, Discord) dan akses kamera untuk aplikasi desktop aktif di *Settings → Privacy & security → Camera*.

**FPS rendah**
Turunkan `PROCESS_WIDTH`, set `MODEL_COMPLEXITY = 0`, kecilkan `DISPLAY_WIDTH`, atau ganti `model_selection` segmentasi ke `0`.

**Gesture tidak terdeteksi**
Pastikan tangan terlihat jelas dan pencahayaan cukup. Hindari latar yang terlalu mirip warna kulit.

---

## 📁 Struktur Proyek

```
hand-effects/
├── hand_effects.py     # program utama
├── requirements.txt    # dependensi
├── README.md
└── docs/               # (opsional) GIF / screenshot demo
```

---

## 🙏 Kredit

- [MediaPipe](https://github.com/google-ai-edge/mediapipe): deteksi tangan dan segmentasi badan
- [OpenCV](https://opencv.org/): pengambilan video dan rendering efek
- Terinspirasi tren efek gesture tangan ala iPhone di TikTok

---

## 📄 Lisensi

Dirilis di bawah lisensi [MIT](LICENSE). Silakan pakai, ubah, dan bagikan.

---

⭐ Kalau suka proyek ini, kasih bintang di GitHub ya!
