NAMA   : FARHAN ALJIHADILLAH
NIM    : 231011403639
KELAS  : 07TPLE017

===============================================================================================================================================================================================================
# BayarKita — Aplikasi Pembayaran Digital (Simulasi)

Project UAS Frontend Development (View Layer). Aplikasi ini dibuat menggunakan HTML5, CSS3, dan Vanilla JavaScript tanpa backend, database, atau API nyata.

## Cara menjalankan
1. Ekstrak folder project.
2. Buka `index.html` menggunakan browser (disarankan Google Chrome).
3. Tidak membutuhkan instalasi atau server lokal.

## Fitur
- Dashboard dengan ringkasan jumlah dan total transaksi.
- Pembayaran tagihan PLN, PDAM, Internet, dan Seminar/Event.
- Fitur SPP: pencarian NIM, daftar 8 tagihan, status lunas/belum lunas, pilihan beberapa cicilan, dan total otomatis.
- Isi pulsa dan paket data untuk Telkomsel, XL, Indosat, Tri, Smartfren, dan Axis.
- Tiga metode pembayaran simulasi: Virtual Account, QRIS, dan Teller/Kasir. QRIS dibuat menjadi kode QR dinamis menggunakan `qrcode.js` dan memiliki hitung mundur 5 menit (kode hanya berisi data simulasi).
- Loading state, validasi input, notifikasi, modal konfirmasi, dan bukti transaksi.
- Riwayat transaksi, filter kategori, hapus riwayat, grafik statistik pengeluaran berdasarkan kategori menggunakan Chart.js, dan cetak struk.
- Unduh bukti pembayaran dalam format PDF menggunakan jsPDF.
- Penyimpanan riwayat menggunakan LocalStorage.
- Layout desktop-first dan tetap responsif untuk tablet/mobile.
- Pusat bantuan/FAQ.

## Data demo untuk pengujian

### Tagihan PLN
- `123456789012`
- `123456789013`
- `123456789014`
- `123456789015`
- `123456789016`

### Tagihan PDAM
- `876543210001`
- `876543210002`
- `876543210003`

### Tagihan Internet
- `555666777001`
- `555666777002`
- `555666777003`

### Seminar / Event
- `SEM2026A01`

### NIM SPP
- `202310001`
- `202310002`
- `202310003`

Setiap NIM memiliki 8 item tagihan. Dua item pertama ditandai lunas, sisanya dapat dipilih untuk pembayaran.

## Catatan
- Semua data pelanggan dan transaksi adalah data dummy.
- Saldo tidak benar-benar dipotong dan tidak ada uang sungguhan yang diproses.
- Data riwayat disimpan di LocalStorage browser. Menghapus data situs/browser dapat menghapus riwayat tersebut.
- Font Google Fonts dan library CDN (`qrcode.js`, `jsPDF`, dan `Chart.js`) membutuhkan koneksi internet. Jika CDN tidak dapat dimuat, fitur terkait tidak akan berfungsi, tetapi fitur dasar aplikasi tetap dapat digunakan.
- Logo, QRIS, nomor VA, dan loket adalah representasi simulasi. QRIS tidak terhubung ke penyedia pembayaran dan tidak dapat digunakan untuk transaksi sungguhan.

## Struktur folder
- `index.html` — struktur halaman dan modal.
- `style.css` — tampilan, responsivitas, dan print stylesheet.
- `app.js` — data dummy, validasi, interaksi, pembayaran simulasi, dan LocalStorage.

## Screenshot
Tambahkan screenshot tampilan desktop dan mobile setelah aplikasi dijalankan untuk melengkapi pengumpulan UAS.
