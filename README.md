# 🎮 Game Gunting Batu Kertas - Room Mode (Multiplayer)

![Status Proyek](https://img.shields.io/badge/status-active-success.svg)
![Teknologi](https://img.shields.io/badge/tech-HTML5--CSS3--Socket.io-blue.svg)

Aplikasi game Suwit (Gunting, Batu, Kertas) berbasis web interaktif yang memungkinkan dua pemain bertanding secara *real-time* di dalam ruangan (Room) yang sama menggunakan teknologi WebSocket. Game ini dilengkapi dengan efek visual modern, animasi bentrokan (clash screen), dan papan skor langsung (*live scoreboard*).

---

## 🚀 Fitur Utama

- **Room Multiplayer Mode:** Pemain dapat membuat atau masuk ke kode room yang sama menggunakan nickname bebas untuk bertanding.
- **Real-time Gameplay:** Sinkronisasi pilihan senjata secara instan menggunakan `Socket.io`.
- **Sistem Timer Otomatis:** Batas waktu memilih selama 5 detik, jika waktu habis pemain otomatis keluar arena jika belum menentukan pilihan.
- **Epic VS Clash Screen:** Animasi bentrokan penuh layar yang dramatis saat kedua pemain telah menentukan pilihan mereka (Batu 🪨, Gunting ✂️, Kertas 📄).
- **Live Scoreboard:** Papan skor dinamis yang melacak perolehan poin setiap pemain di pojok kanan atas secara *real-time*.
- **Efek Suara Terintegrasi:** Audio imersif saat menekan tombol pilihan dan saat pengumuman hasil ronde.
- **Efek Background Partikel:** Tampilan estetik dengan background canvas partikel 3D yang modern.

---

## 🛠️ Teknologi yang Digunakan

- **Frontend:** HTML5, CSS3 (Custom Styling & Keyframe Animations), Vanilla JavaScript.
- **Real-time Engine:** `Socket.io` Client (v4.7.2).
- **Backend Environment:** Menggunakan sistem template engine (seperti Python-Flask atau Node.js) untuk passing data session room dan user.

---

## 💻 Cara Instalasi & Menjalankan Proyek

### Prasyarat
Pastikan lingkungan server lokal kamu sudah terinstal:
- Node.js atau Python (tergantung backend yang kamu gunakan untuk script servernya).
- Koneksi internet (untuk memuat library `Socket.io` dan aset audio eksternal via CDN).

### Langkah-Langkah

1. **Clone atau Ekstrak Repositori**
   ```bash
   git clone [https://github.com/username/nama-repositori.git](https://github.com/username/nama-repositori.git)
   # Atau ekstrak file Cloud.zip ke folder project kamu
