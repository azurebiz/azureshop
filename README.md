# Sabrina Cake n Cookies (Azure Shop)

Toko online toko kue: katalog kue & cookies, nota pesanan lewat WhatsApp, dan pintu belakang untuk pemilik.

- **Toko (pembeli):** `https://azurebiz.github.io/azureshop/`
- **Pintu belakang (admin & staff):** `https://azurebiz.github.io/azureshop/admin.html`
- **Data:** Google Sheet di akun Google pemilik. Setiap pesanan langsung tercatat, bisa diekspor ke Excel (.xlsx) di Google Drive.

Pembeli, admin kedua, dan staff **tidak perlu** akun GitHub atau akun Google. Mereka cukup membuka link di atas.

## Isi repository

| File | Fungsi |
|---|---|
| `index.html` | Halaman toko: katalog, nota pesanan, pilihan bayar, kirim nota ke WhatsApp |
| `admin.html` | Pintu belakang: statistik penjualan & biaya produksi, pesanan, produk, akun, pengaturan |
| `config.js` | **Satu-satunya yang perlu diisi:** link mesin toko (Apps Script `/exec`) |
| `apps-script/Kode.gs` | Kode mesin toko. Ditempel ke Google Apps Script, **bukan** dijalankan di GitHub |
| `sw.js`, `manifest.webmanifest` | Menyimpan kerangka halaman di HP pembeli (cepat dibuka, tetap terbuka saat sinyal putus) dan ikon saat toko dipasang di layar utama HP |
| `fonts/` | Huruf Lora (judul) dan Plus Jakarta Sans (isi), disimpan di sini agar tidak bergantung server lain |
| `gambar/` | Logo bawaan Sabrina dan ikon |

## Pemasangan

### A. Mesin toko di Google (sekali saja)

Kerjakan di laptop, sebaiknya di **jendela privat** (Ctrl+Shift+N) dengan **hanya** akun Google pemilik toko. Kalau browser login beberapa akun Google sekaligus, editor Apps Script bisa error.

1. Buka drive.google.com dengan akun Google untuk toko, lalu buat **Google Spreadsheet** baru bernama `Azure Shop`.
2. Di spreadsheet itu, buka **Extensions → Apps Script** (Ekstensi → Apps Script).
3. Hapus semua isi `Code.gs`, lalu tempel **seluruh** isi `apps-script/Kode.gs`. Simpan dengan Ctrl+S.
   Cukup satu file ini. Tidak perlu membuat file HTML di Apps Script.
4. Di bilah atas, pilih fungsi **setup**, lalu klik **Run**.
   - Klik **Review permissions** dan pilih akun Google toko.
   - Muncul "Google hasn't verified this app". Klik **Advanced → Go to … (unsafe) → Allow**. Peringatan ini wajar karena skripnya buatanmu sendiri.
5. Buka **Execution log** dan catat **Username: admin** beserta **Password**-nya.
6. Klik **Deploy → New deployment**, klik ikon ⚙️, lalu pilih **Web app**.
   - **Execute as:** Me
   - **Who has access:** Anyone
   - Klik **Deploy**, lalu salin **Web app URL** (berakhiran `/exec`).

### B. Sambungkan GitHub ke mesin toko

1. Di repository ini, buka `config.js` dan klik ikon pensil (**Edit**).
2. Ganti `TEMPEL_LINK_EXEC_DI_SINI` dengan Web app URL dari langkah A6. Tanda kutipnya jangan dihapus.
3. Klik **Commit changes**.
4. Kalau GitHub Pages belum aktif, buka **Settings → Pages**, isi **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, lalu klik **Save**.
5. Tunggu hingga 10 menit, lalu buka link pintu belakang dan masuk dengan akun admin dari langkah A5.

### C. Isi toko dari pintu belakang

1. **Akun → Ganti password saya.**
2. **Pengaturan:** isi nama usaha, nomor WhatsApp penjual, Instagram, Facebook, bar pengumuman, cara terima pesanan, dan **Pembayaran** (unggah gambar QRIS, rekening transfer, bayar di tempat, konfirmasi WhatsApp). Lalu klik **Simpan pengaturan**. Logo Sabrina sudah terpasang; unggah logo lain hanya kalau ingin mengganti. Kontak di logo (WA 0812 4618 9898, Instagram Wahyudiana_82, Facebook Wahyu Diana) terisi otomatis bila kolomnya masih kosong, dan tampil di bagian bawah toko.
3. **Pengaturan → Testimoni pembeli:** salin ulasan asli pembeli (dari chat atau komentar), lalu **Simpan testimoni**.
4. **Produk:** hapus 3 produk contoh, lalu tambahkan produkmu. Isi harga jual, **biaya produksi per unit** (bisa dihitung dari rincian bahan, kemasan, dan tenaga), stok, varian, foto, dan label.
5. **Akun → Tambah akun:** maksimal 2 admin dan staff sebanyak yang perlu.
6. Bagikan link toko ke pembeli.

## Fitur toko kue

| Fitur | Cara kerja |
|---|---|
| **Terlaris bulan ini** | Otomatis. Maksimal 4 produk dengan jumlah terjual terbanyak dalam 30 hari terakhir (minimal 3 terjual, pesanan Batal tidak dihitung). Muncul di atas menu dan sebagai label ★ Terlaris. |
| **Favoritku** | Pembeli mengetuk ikon hati. Tersimpan di HP pembeli itu sendiri (tanpa akun), lalu muncul pilihan "Favoritku" di baris kategori. |
| **Label produk** | Dipilih admin di editor produk, maksimal 2: Andalan, Baru, Fresh Baked, Less Sugar, Pre-order. "Best Seller" sengaja tidak ada karena sudah diganti Terlaris yang dihitung dari penjualan sungguhan. |
| **Bar pengumuman** | Satu kalimat di paling atas toko, misalnya jam kirim atau promo. Kosongkan untuk menyembunyikan. |
| **Testimoni** | Bagian "Kata pembeli", maksimal 10, diisi admin. Toko tidak menampilkan rating bintang karena belum ada sistem ulasan. |
| **Custom order** | Tombol di bagian atas yang membuka WhatsApp penjual dengan pesan awal "saya mau pesan custom". |
| **Harga per ukuran** | Di editor produk, centang **Harga, biaya, dan stok berbeda per ukuran**, lalu isi tiap ukuran (misalnya 1/4 kg, 1/2 kg, 1 kg, atau diameter kue). Pembeli memilih ukuran, harga & stok mengikuti ukuran itu, dan laporan laba memakai biaya produksi ukuran yang dipesan. Kartu menu menampilkan "Mulai Rp…". Staff mengubah stok tiap ukuran. Tanpa centang, varian tetap berharga sama seperti biasa. |

## Cepat dibuka & hemat kuota

- **Kunjungan kedua langsung tampil.** Menu terakhir disimpan di HP pembeli dan langsung ditampilkan, lalu harga & stok diperbarui dalam beberapa detik. Kalau sinyal putus, toko tetap terbuka dengan menu tersimpan. Pesanan selalu dicek ulang ke server, jadi harga lama tidak bisa dipakai memesan.
- **Mesin toko lebih cepat menjawab.** Data toko disimpan sementara di server (maksimal 10 menit) dan otomatis diperbarui setiap kali produk, stok, pengaturan, atau pesanan berubah, termasuk saat pemilik mengedit Google Sheet langsung.
- **Foto mengikuti sinyal.** Satu foto disajikan Google Drive dalam 3 ukuran:

  | Kondisi | Foto di kartu | Foto di detail | Huruf web |
  |---|---|---|---|
  | Sinyal bagus (4G/Wi-Fi) | 600 px | 1000 px | diunduh |
  | Sinyal sedang (3G) atau belum terukur | 400 px | 800 px | diunduh |
  | Sinyal lemah (2G) atau mode hemat data | 240 px | 480 px | **tidak** diunduh, pakai huruf bawaan HP |

  Chrome dan browser Android memberi tahu jenis sinyal. Safari di iPhone tidak, jadi toko mengukur lama unduh foto pertama. Pembeli juga bisa memilih sendiri di bagian bawah halaman: **Otomatis, Hemat data, atau Tajam**. Gambar QRIS selalu ukuran penuh supaya bisa dipindai.
- **Pratinjau buram.** Saat foto produk diunggah, dibuat juga gambar mini ±1 KB yang langsung tampil buram selagi foto asli dimuat.

### Batas unggahan

Gambar dikecilkan dan dikompres di HP/laptop admin **sebelum** dikirim, jadi unggah tetap cepat walau sinyal lemah.

| Jenis | File asli yang diterima | Hasil setelah dikompres | Batas di server |
|---|---|---|---|
| Foto produk | JPG, PNG, WEBP sampai 15 MB, sisi terpendek min. 300 px | maks. 1080 px, di bawah 250 KB (WEBP) | 300 KB |
| Logo | sama, min. 120 px | maks. 512 px, di bawah 120 KB | 150 KB |
| Gambar QRIS | sama, min. 300 px | maks. 1200 px, di bawah 600 KB (PNG, tidak buram) | 800 KB |

Server juga memeriksa isi file (bukan hanya namanya), jadi file selain gambar ditolak. Foto yang diunggah sebelum pembaruan ini tetap tampil dan tetap ikut menyesuaikan sinyal; pratinjau buramnya muncul setelah fotonya diunggah ulang.

## Hak akses

| | Admin (maks. 2, setara) | Staff |
|---|---|---|
| Ringkasan: penjualan, biaya produksi, laba, margin | ✓ | – |
| Pesanan: lihat & ubah status | ✓ | ✓ |
| Tandai **Lunas / Belum bayar** | ✓ | hanya melihat |
| Produk: ubah stok, tampilkan/sembunyikan | ✓ | ✓ |
| Produk: harga, biaya produksi, foto, tambah, hapus | ✓ | – |
| Pengaturan, pembayaran, ekspor Excel | ✓ | – |
| Kelola akun staff | ✓ | – |

- Admin tidak bisa mengubah atau menghapus admin lain.
- Staff yang lupa password klik **Lupa password?** di layar masuk; permintaannya muncul di **Akun** milik admin (ada angka penanda di menu Akun).
- Pemilik Google Sheet tetap memegang kunci terakhir. Lewat menu **Toko Online → Reset password akun / Hapus akun** di Google Sheet, ia bisa mengatur semua akun, termasuk admin.
- Password disimpan ter-hash di Script Properties Apps Script, tidak di Google Sheet dan tidak di GitHub.

## Pembayaran

Cara bayar yang bisa ditawarkan ke pembeli: QRIS (gambar QRIS dari bank atau e-wallet merchant), transfer bank, bayar di tempat, dan konfirmasi via WhatsApp.

Gambar QRIS biasa (QRIS statis) dan transfer bank **tidak** memberi tahu web saat uang masuk. Jadi status **Lunas** ditandai manual oleh admin: cek dulu uang masuk di aplikasi bank atau merchant, lalu buka **Pesanan → Tandai lunas**.

## Memperbarui

- Mengubah produk, harga, QRIS, pengaturan, atau akun dilakukan di pintu belakang. Repository dan Apps Script tidak perlu disentuh.
- Kalau `Kode.gs` diperbarui: tempel ulang di Apps Script, lalu buka **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**. Link `/exec` tetap sama.
- Kalau `index.html` atau `admin.html` diperbarui: cukup commit di repository ini. Pengunjung mendapat versi baru di kunjungan berikutnya.
- Kalau mengganti file di folder `fonts/` atau `gambar/` **dengan nama yang sama**, ubah juga tulisan `VERSI` di `sw.js` (misalnya tambah huruf di belakangnya) supaya HP pembeli tidak memakai salinan lama.

## Masalah umum

| Masalah | Solusi |
|---|---|
| "Link Apps Script di config.js belum diisi dengan benar" | Isi `config.js` dengan URL yang berakhiran `/exec` (langkah B). |
| "Tidak bisa terhubung ke server toko" | Pastikan deployment **Who has access: Anyone** dan URL di `config.js` sesuai dengan deployment yang aktif. |
| Editor Apps Script "tidak dapat membuka file" | Pakai jendela privat dengan hanya satu akun Google. |
| Lupa password | Staff: klik **Lupa password?** di layar masuk, lalu admin membuat password baru di **Akun → Permintaan reset password**. Admin: pemilik Google Sheet membuat password baru lewat menu **Toko Online → Reset password akun**. |
| Halaman masih tampilan lama | GitHub Pages butuh sampai 10 menit. Muat ulang dengan Ctrl+F5. |
| Toko menampilkan "Sinyal terputus" | Pembeli sedang offline; menu yang tampil adalah salinan terakhir. Tombol **Coba lagi** memuat ulang. |
| Menu di toko belum berubah setelah mengedit Google Sheet langsung | Tunggu sebentar lalu muat ulang. Data server disimpan maksimal 10 menit; perubahan lewat pintu belakang langsung terlihat. |
| "Gambar tidak bisa dibuka" saat unggah | Pakai JPG, PNG, atau WEBP. Foto HEIC dari iPhone yang dipindah ke laptop/Android: kirim dulu lewat WhatsApp ke diri sendiri, lalu simpan dan unggah. |
| Foto atau QRIS tidak muncul | Foto disimpan di Google Drive dan dibagikan "siapa saja yang memiliki link". Akun Google sekolah atau kantor bisa melarang berbagi publik, jadi pakai akun Gmail pribadi. |
