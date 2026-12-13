JELAJAH KULINER NUSANTARA AI — PROTOTYPE 0.12

Isi paket:
- index.html: aplikasi utama.
- sw.js: service worker dengan cache baru jkn-v12.
- manifest.webmanifest: konfigurasi PWA.

Perubahan 0.11:
- Studio video menerima tepat 6 klip dan mempertahankan urutan manual.
- Durasi dasar 8 detik per klip (48 detik total).
- Judul pembuka tampil 7 detik dengan animasi masuk dan huruf tebal modern yang menyesuaikan lebar layar.
- Tidak ada subtitle yang dibakar ke dalam video.
- Transisi dissolve sederhana 0,4 detik pada sambungan klip.
- Audio narasi dan musik latar opsional; musik otomatis diturunkan volumenya.
- Jika narasi lebih panjang dari 48 detik, video menahan gambar akhir agar narasi tidak terpotong.
- Persetujuan video membuka akses ke persiapan metadata dan YouTube Studio. Metadata dapat diunduh/disalin.
- Upload satu klik dengan pengisian metadata otomatis BELUM aktif karena membutuhkan backend aman dan OAuth resmi YouTube; paket statis tidak menyimpan kredensial/token.
- Ekspor tetap WebM 540x960.

Cara memperbarui GitHub Pages:
1. Ekstrak ZIP.
2. Buka folder jkn05.
3. Unggah dan timpa index.html, sw.js, manifest.webmanifest di repository.
4. Commit perubahan dan tunggu GitHub Pages menerbitkan.
5. Buka ulang situs. Pastikan footer menunjukkan Prototype 0.11. Jika cache lama muncul, hapus data situs/cache GitHub Pages di Chrome.

Catatan: transisi 0,4 detik dibuat sebagai dissolve pada ujung slot klip, sehingga durasi dasar tetap 48 detik. Kinerja render bergantung pada kemampuan HP, ukuran file, codec, dan browser.


Perubahan Prototype 0.12:
- Tombol Perbaiki Video tersedia setelah video berhasil dibuat.
- Perbaiki Video membatalkan persetujuan dan mengembalikan pengguna ke pengaturan studio.
- Setujui Video mengaktifkan persiapan metadata dan tombol menuju YouTube Studio.
- Label tombol menjelaskan bahwa upload masih manual sementara.
- Upload otomatis satu klik belum aktif; memerlukan backend HTTPS, Google OAuth, dan YouTube Data API. Memiliki channel YouTube saja belum cukup untuk mengaktifkan integrasi.

Pemasangan: timpa index.html, sw.js, dan manifest.webmanifest dari folder jkn05 di repository GitHub Pages, lalu commit.
