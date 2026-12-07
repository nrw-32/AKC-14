# AVSEC Knowledge Center — PWA

## Isi paket
- `index.html` — aplikasi AVSEC Knowledge Center dari file sumber, dengan logo baru.
- `manifest.webmanifest` — identitas dan konfigurasi instalasi PWA.
- `service-worker.js` — cache aplikasi dan dukungan akses offline setelah kunjungan pertama.
- `icons/` — ikon aplikasi 32, 96, 180, 192, dan 512 piksel.

## Publikasi ke GitHub Pages
1. Ekstrak ZIP ini.
2. Buat repository GitHub baru, lalu unggah seluruh isi folder ini (bukan folder ZIP-nya).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu hingga URL GitHub Pages aktif.

## Instal di Android
1. Buka URL GitHub Pages menggunakan Chrome Android.
2. Tunggu halaman selesai dimuat sekali dengan koneksi internet.
3. Buka menu Chrome (⋮), pilih **Install app** atau **Add to Home screen**.
4. Ikuti konfirmasi. Aplikasi akan tampil sebagai AVSEC Center.

PWA dan service worker memerlukan HTTPS (GitHub Pages sudah menggunakan HTTPS) atau localhost. Cache offline bekerja setelah file berhasil dimuat setidaknya sekali. Materi yang mengambil aset dari CDN eksternal mungkin memerlukan koneksi pada pemuatan pertama.

## Catatan keamanan
Aplikasi sumber menyimpan sebagian data dan logika admin di sisi browser. Mode admin berbasis HTML/JavaScript klien tidak boleh dianggap sebagai pengamanan kuat untuk dokumen rahasia atau data sensitif. Jangan mempublikasikan materi terbatas/rahasia pada repository publik.
