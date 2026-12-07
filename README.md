# Fashion POS — MVP Android

Aplikasi kasir web installable (PWA) yang dirancang untuk Android. Fitur: katalog produk, stok, keranjang, transaksi, hitung kembalian, laporan omzet/laba kotor, struk cetak, scan barcode, dan backup/restore JSON.

## Menjalankan
1. Unggah seluruh isi folder ini ke hosting HTTPS (misalnya GitHub Pages, Netlify, atau Vercel).
2. Buka alamat situs tersebut melalui Google Chrome di Android.
3. Pilih menu Chrome ⋮ → **Tambahkan ke layar utama** atau **Install app**.
4. Buka Fashion POS dari ikon layar utama. Setelah aset pertama kali termuat, aplikasi dapat dibuka offline.

Untuk pengujian lokal, jalankan server statis dari folder ini (service worker memerlukan localhost/HTTPS).

## Catatan penting
- Data MVP disimpan di localStorage browser pada perangkat yang sama. Jangan hapus data browser sebelum mengekspor backup.
- Mode offline berfungsi pada perangkat yang sama. Sinkronisasi online antar HP/kasir belum diaktifkan; tahap berikutnya memerlukan backend (misalnya Supabase), autentikasi pemilik/kasir, dan aturan konflik stok.
- Scan kamera memerlukan browser yang mendukung BarcodeDetector dan izin kamera melalui HTTPS. Scanner barcode Bluetooth USB/HID dapat dipakai dengan memfokuskan kolom kode.
- Cetak struk menggunakan dialog cetak browser; kompatibilitas printer thermal Bluetooth bergantung pada model printer dan aplikasi/driver Android.
- Laba yang ditampilkan adalah laba kotor berdasarkan harga jual dikurangi harga modal, belum termasuk biaya operasional, retur, pajak, atau diskon.
- Versi ini adalah MVP awal, bukan aplikasi Play Store atau APK native.

## Struktur
- index.html: antarmuka responsif
- app.js: logika produk, transaksi, laporan, scan, backup
- sw.js: cache offline
- manifest.json: metadata instalasi PWA
