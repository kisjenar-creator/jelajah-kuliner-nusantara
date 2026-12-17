JELAJAH KULINER NUSANTARA AI — PROTOTYPE 0.15

Isi paket:
- index.html: aplikasi utama.
- sw.js: service worker dengan cache baru jkn-v13.
- manifest.webmanifest: konfigurasi PWA.

Yang dipertahankan dari 0.12:
- Antrean episode dan prompt produksi.
- Studio yang menyusun tepat 6 klip video berurutan.
- Judul pembuka, audio narasi/musik opsional, dan transisi Slide horizontal 0,4 detik tanpa celah layar hitam.
- Ekspor WebM vertikal 540x960.
- Tombol Perbaiki Video dan Setujui Video.
- Metadata judul/deskripsi dan unduh metadata.

Perubahan 0.13 yang dipertahankan:
- Kolom OAuth Client ID Web application.
- Tombol Hubungkan akun YouTube menggunakan Google Identity Services token model.
- Upload video WebM melalui YouTube Data API videos.insert dengan uploadType=resumable.
- Upload hanya dapat dimulai jika video sudah disetujui dan tombol Upload video yang disetujui ditekan.
- Privasi default adalah Private; pengguna dapat memilih Unlisted atau Public secara sadar sebelum upload.
- Token akses hanya disimpan sementara di memori halaman; token tidak ditulis ke localStorage.
- Client ID disimpan lokal pada perangkat. Client Secret tidak digunakan dan tidak boleh dimasukkan ke halaman web.
- Jika klip, urutan, judul, atau audio berubah, hasil render lama dibatalkan dan perlu dibuat ulang serta disetujui lagi.

PENTING — konfigurasi Google Cloud:
1. YouTube Data API v3 harus Enabled pada project yang sama.
2. OAuth Client harus bertipe Web application.
3. Authorized JavaScript origins harus tepat: https://kisjenar-creator.github.io (tanpa path).
4. Audience masih Testing: akun Google yang dipakai untuk menghubungkan YouTube harus sudah tercantum di Test users.
5. Pada aplikasi, masukkan OAuth Client ID yang berakhiran .apps.googleusercontent.com.
6. Jangan pernah memasukkan Client Secret ke aplikasi statis, repository GitHub, atau chat.
7. Persetujuan Google OAuth untuk scope youtube.upload harus diberikan oleh pemilik akun/channel yang akan mengunggah video.

Cara memperbarui GitHub Pages:
1. Ekstrak ZIP.
2. Buka folder jkn05.
3. Unggah dan timpa index.html, sw.js, manifest.webmanifest di repository GitHub Pages.
4. Commit perubahan dan tunggu GitHub Pages menerbitkan.
5. Buka ulang situs dan muat ulang halaman. Jika masih versi lama, hapus cache/data situs lalu buka lagi.

Cara uji aman:
1. Buat satu video uji yang tidak sensitif.
2. Putar dan periksa hasilnya.
3. Tekan Setujui video.
4. Masukkan Client ID, lalu Hubungkan akun YouTube menggunakan akun pemilik channel yang terdaftar sebagai Test user.
5. Biarkan privasi Private untuk uji pertama.
6. Tekan Upload video yang disetujui hanya jika benar-benar siap.
7. Tunggu hasil dan buka tautan video. Video mungkin masih diproses oleh YouTube.

Perubahan 0.14:
- Mengganti dissolve menjadi Slide horizontal 0,4 detik. Dua klip saling menutupi saat bergeser agar tidak muncul celah kanvas hitam. Klip berikutnya mulai diputar saat transisi dimulai.
- Preview dan render final memakai mesin transisi yang sama.

Batasan:
- Integrasi ini menggunakan token browser sementara. Jika token kedaluwarsa atau halaman ditutup, hubungkan kembali akun.
- Upload satu permintaan media penuh menggunakan sesi resumable; pemulihan otomatis setelah koneksi putus belum disediakan pada versi ini. Jika gagal, coba upload ulang setelah memastikan tidak ada video duplikat.
- Ekspor tetap WebM 540x960; kualitas dan kompatibilitas dipengaruhi perangkat dan browser.
- Ini belum menyediakan penjadwalan, upload otomatis harian, atau render AI di cloud.
- Aplikasi belum diuji dengan akun/channel nyata. Keberhasilan akhir bergantung pada izin OAuth, konfigurasi Google Cloud, kuota, jaringan, dan respons YouTube.


Perubahan 0.15:
- Menambahkan Thumbnail Studio untuk menyusun gambar makanan dan teks judul menjadi JPG 1280 × 720 (16:9).
- Menyediakan preview, label kecil, judul, kalimat pendukung, dan unduh JPG.
- Menyediakan generator prompt gambar thumbnail AI yang dapat disalin; gambar dasar dibuat melalui layanan pembuat gambar pilihan pengguna, lalu diunggah ke Thumbnail Studio.
- Thumbnail dibuat lokal di browser dan tidak memerlukan API key.

Cara menggunakan Thumbnail Studio:
1. Buat gambar makanan 16:9 melalui layanan pembuat gambar AI atau gunakan foto yang memiliki izin.
2. Buka bagian 5 — AI Thumbnail Studio.
3. Unggah gambar JPG/PNG/WebP.
4. Atur judul dan kalimat pendukung.
5. Periksa preview, lalu tekan Unduh JPG 1280 × 720.

Catatan: Prototype 0.15 belum membuat gambar AI mentah secara otomatis. Fitur ini menyiapkan prompt gambar dan menyusun gambar yang diunggah menjadi thumbnail JPG.
