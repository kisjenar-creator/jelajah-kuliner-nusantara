JELAJAH KULINER NUSANTARA AI — PROTOTYPE 0.5

Isi:
- index.html: aplikasi utama, antrean episode, generator prompt, studio video lokal.
- manifest.webmanifest: konfigurasi instalasi PWA.
- sw.js: cache offline.

Fitur Prototype 0.5:
- Mempertahankan alur episode dan prompt dari 0.4.
- Studio video lokal: pilih hingga 6 gambar/klip, opsional audio narasi, subtitle per adegan.
- Menyusun media menjadi video vertikal 720x1280 (9:16) dalam format WebM menggunakan browser.

Cara pakai:
1. Buka aplikasi melalui HTTPS di Chrome versi terbaru.
2. Buat prompt seperti biasa dan siapkan gambar/klip tiap adegan.
3. Di bagian Studio video, pilih media sesuai urutan adegan.
4. Tambahkan audio narasi opsional dan subtitle (satu baris per adegan).
5. Tekan Buat video, tunggu proses selesai, lalu Unduh video WebM.

Batasan penting:
- Tidak menghasilkan gambar/video AI sendiri dan tidak terhubung langsung ke Google Flow.
- Tidak mengunggah ke YouTube.
- Ekspor WebM, bukan MP4. Jika perlu MP4, gunakan editor video untuk konversi.
- Proses render berjalan di perangkat; file besar membutuhkan memori dan baterai.
- Semua fitur studio berjalan lokal tanpa API key atau biaya bulanan.
- Data antrean tersimpan di localStorage perangkat/browser. Ekspor cadangan JSON secara berkala.
