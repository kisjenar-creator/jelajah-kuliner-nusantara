JELAJAH KULINER NUSANTARA AI — PROTOTYPE 0.8

Isi:
- index.html: aplikasi utama, antrean episode, generator prompt, studio video lokal.
- manifest.webmanifest: konfigurasi instalasi PWA.
- sw.js: cache offline.

Fitur Prototype 0.8:
- Menunggu frame awal video siap dan menyelesaikan proses seek sebelum pemutaran klip, termasuk klip pertama.
- Memastikan perpindahan antar-klip menunggu kesiapan video.
- Pratinjau menghasilkan video bergerak, bukan hanya gambar diam.
- Menolak file gambar dan menampilkan nama file beserta jenis media.

- Mempertahankan antrean episode dan data versi sebelumnya pada penyimpanan browser yang sama.
- Menghasilkan paket 6 prompt gambar referensi dan 6 prompt video yang saling berkesinambungan, beserta storyboard, narasi, subtitle, dan metadata Shorts.
- Studio video lokal: pilih hingga 6 klip video, opsional audio narasi, subtitle satu kata besar bergantian di tengah layar.
- Menyusun media menjadi video vertikal 720x1280 (9:16) dalam format WebM menggunakan browser.

Cara pakai:
1. Buka aplikasi melalui HTTPS di Chrome versi terbaru.
2. Buat prompt seperti biasa dan siapkan gambar/klip tiap adegan.
3. Buat prompt Shorts untuk Rendang, lalu gunakan enam prompt gambar dan enam prompt video secara berurutan pada layanan pembuat media pilihan.
4. Simpan hasil enam adegan ke perangkat.
5. Di bagian Studio video, pilih KLIP VIDEO hasil image-to-video sesuai urutan adegan (bukan gambar referensi). Pastikan daftar file menunjukkan VIDEO.
6. Tambahkan audio narasi opsional dan tempel seluruh teks narasi/subtitle. Kata tampil satu per satu di tengah video; pembagian waktunya merata sepanjang durasi video.
7. Tekan Pratinjau video untuk membuat dan memeriksa hasil bergerak. Jika benar, tekan Buat video, tunggu proses selesai, lalu Unduh video WebM.

Batasan penting:
- Tidak menghasilkan gambar/video AI sendiri dan tidak terhubung langsung ke Google Flow; prompt digunakan pada layanan AI pilihan pengguna.
- Tidak mengunggah ke YouTube.
- Ekspor WebM, bukan MP4. Jika perlu MP4, gunakan editor video untuk konversi.
- Proses render berjalan di perangkat; file besar membutuhkan memori dan baterai.
- Semua fitur studio berjalan lokal tanpa API key atau biaya bulanan.
- Data antrean tersimpan di localStorage perangkat/browser. Ekspor cadangan JSON secara berkala.
