JELAJAH KULINER NUSANTARA AI — PROTOTYPE 0.3

PERBAIKAN UTAMA
- Tombol Buat prompt kini menampilkan hasil dan otomatis menggulir layar ke bagian 3.
- Tombol menggunakan event listener JavaScript yang terpusat, bukan onclick inline.
- Pesan status ditampilkan agar pengguna mengetahui hasil setiap tindakan.
- Data lokal dari versi 0.2 dibaca dan dimigrasikan ke penyimpanan versi 0.3.
- Service worker/cache dinaikkan ke v0.3 dan cache versi lama dibersihkan.

FITUR
- Antrean maksimal 6 topik, enam contoh topik.
- Generator prompt dokumenter per episode atau enam episode sekaligus.
- Status draf, perlu diperiksa, dan disetujui.
- Salin prompt, unduh TXT, dan ekspor cadangan JSON.

CARA PEMBARUAN
1. Cadangkan data dari aplikasi lama dengan tombol Ekspor cadangan JSON jika memungkinkan.
2. Unggah isi ZIP ini ke repositori GitHub Pages yang sama, timpa file lama (index.html, sw.js, manifest.webmanifest, README.txt).
3. Buka ulang alamat GitHub Pages di Chrome Android. Jika masih menampilkan tampilan lama, tutup tab aplikasi lalu buka kembali; pada Chrome, hapus data situs/cache untuk alamat GitHub Pages tersebut jika diperlukan.
4. Periksa tombol Buat prompt pada kartu Rendang. Layar seharusnya berpindah ke bagian 3 dan prompt tampil.

BATASAN
Aplikasi menyiapkan prompt untuk dikirim ke ChatGPT. Aplikasi ini belum membuat MP4, menjalankan AI di latar belakang, atau mengunggah video ke YouTube. Jangan menaruh password, token OAuth, atau API key di HTML/JavaScript publik.
