# CTF Puzzler: The Noob Hacker

Game teka-teki web interaktif berbasis HTML5 Canvas, CSS, dan JavaScript murni (vanilla). Permainan ini mengusung tema Capturing The Flag (CTF) bertemakan peretas pemula (*noob hacker*) yang bernuansa retro arcade, penuh warna (*vibrant*), kocak, namun menantang logika berpikir.

## 📂 Struktur File
Seluruh kode game terintegrasi penuh ke dalam berkas tunggal yang sangat portabel:
* **[index.html](file:///data/data/com.termux/files/home/storage/downloads/ctfgame/index.html)**: Penggabungan struktur HTML, visual canvas, styling CSS cyberpunk/neon, log terminal fungsional, dan audio pensintesis (Web Audio API).

---

## 🎮 Mekanisme Kontrol Ganda (Double Control Mechanic)

Game ini menuntut keahlian koordinasi tangan secara bersamaan melalui dua jenis input berbeda:
1. **Fisik (Arrow/Keyboard)**: Gerakkan karakter "The Noob Hacker" (kotak hijau lucu dengan ikat kepala merah) menggunakan tombol arah **Panah** atau **W / A / S / D**. Lompat dengan Panah Atas / W.
2. **Perintah Teks (Command Line Console)**: Ketik perintah khusus pada terminal di sebelah kanan layar, lalu tekan **Enter** untuk memanipulasi kode logika level.
   * *Tekan **Esc** saat mengetik untuk menghilangkan fokus dari kotak input terminal.*

### Perintah Konsol yang Tersedia:
* `HELP` : Menampilkan petunjuk perintah darurat jika Anda tersesat.
* `nmap` : Memindai & memunculkan jalur tersembunyi (*hidden bridges*) di **Level 1**.
* `sudo su` : Membalik gravitasi karakter (jatuh ke atas/langit-langit) di **Level 2** (*hanya bekerja jika Anda berdiri di atas sakelar pad kuning / ROOT AUTH CELL*).
* `chmod 777 [angka]` : Memasukkan kode dekripsi angka rahasia untuk mematikan laser pagar keamanan di **Level 3**.

---

## 🧩 Tantangan Level

* **Level 1: "The Basic Bait"**
  * **Misi**: Berjalanlah untuk mengambil bendera pisang di kanan.
  * **Teka-teki**: Sebuah tembok besar menghalangi jalan lurus Anda. Anda harus mengetikkan perintah `nmap` di konsol terminal untuk memindai jaringan dan memunculkan pijakan platform hijau neon rahasia agar bisa melompati tembok.
* **Level 2: "Glitchy Physics"**
  * **Misi**: Ambil bendera pisang yang melayang sangat tinggi di atas platform langit-langit.
  * **Teka-teki**: Karakter tidak dapat melompat cukup tinggi. Cari tombol sakelar kuning (*Switch Plate / ROOT AUTH CELL*) di lantai kiri, lalu ketik `sudo su` untuk membalik gravitasi agar karakter jatuh ke atas langit-langit, berjalan ke kanan, dan jatuh mendarat ke platform bendera.
* **Level 3: "The Firewalled Maze"**
  * **Misi**: Lewati labirin berbahaya dan matikan laser merah penghalang bendera.
  * **Teka-teki**: Labirin dijaga oleh *Virus* (bola merah berduri) yang berpatroli secara vertikal. Anda juga harus memecahkan operasi matematika sederhana yang tertera di log terminal dan mengetik perintah dekripsi, contoh: `chmod 777 137` untuk mematikan laser merah pembatas bendera.

---

## 🚀 Cara Menjalankan Game

1. **Menjalankan Langsung via File Manager**:
   Navigasikan ke folder **Download** -> **ctfgame**, lalu klik dua kali file `index.html` untuk memainkannya secara offline di browser (Chrome/Firefox).
2. **Menjalankan Melalui Web Server Termux**:
   Jalankan perintah berikut di Termux:
   ```bash
   cd /data/data/com.termux/files/home/storage/downloads/ctfgame
   python -m http.server 8080
   ```
   Buka browser ponsel Anda dan ketikkan alamat: **`http://localhost:8080`**.
