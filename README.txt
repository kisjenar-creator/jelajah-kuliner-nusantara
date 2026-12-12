JELAJAH KULINER NUSANTARA AI — PROTOTYPE 0.10.1

Isi paket:
- index.html: aplikasi utama.
- sw.js: service worker dengan cache baru dan pembaruan halaman berbasis jaringan.
- manifest.webmanifest: konfigurasi PWA.

Perbaikan 0.10.1:
- Memperbarui identitas cache dari versi lama ke jkn-v10-1 agar service worker lama diganti.
- Halaman utama menggunakan strategi network-first saat online agar index.html terbaru tidak tertahan cache lama.
- Daftar klip menampilkan nama file dan tombol ↑/↓ untuk mengatur urutan secara manual.
- Urutan yang terlihat di daftar itulah urutan yang dipakai saat pratinjau dan ekspor video.

Cara memperbarui GitHub Pages:
1. Ekstrak ZIP.
2. Buka folder jkn05 di dalam ZIP.
3. Unggah dan timpa index.html, sw.js, manifest.webmanifest ke folder repository yang sama dengan file aplikasi lama.
4. Commit perubahan. Tunggu GitHub Pages selesai menerbitkan.
5. Buka situs di Chrome, muat ulang. Jika masih menampilkan versi lama, buka setelan situs Chrome lalu hapus data situs/cache untuk alamat GitHub Pages tersebut, kemudian buka ulang.
6. Pastikan tulisan di bagian atas menyebut Prototype 0.10.1 dan footer juga menyebut Prototype 0.10.1.
7. Pilih klip. Daftar bernomor ADEGAN 1, ADEGAN 2, dan seterusnya harus muncul di bawah pemilih file, masing-masing dengan tombol ↑ dan ↓. Atur urutan sebelum membuat video.

Catatan: perubahan ini memperbaiki pembaruan cache dan pengaturan urutan. Kinerja render video tetap bergantung pada kemampuan HP dan ukuran/codec klip. Ekspor masih WebM lokal, bukan MP4, dan aplikasi tidak menghasilkan video AI sendiri.
