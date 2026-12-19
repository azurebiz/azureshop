# Azure Shop

Toko online sederhana untuk usaha kecil.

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
2. **Pengaturan:** isi nama usaha, nomor WhatsApp penjual, warna, logo, cara terima pesanan, dan **Pembayaran** (unggah gambar QRIS, rekening transfer, bayar di tempat, konfirmasi WhatsApp). Lalu klik **Simpan pengaturan**.
3. **Produk:** hapus 3 produk contoh, lalu tambahkan produkmu. Isi harga jual, **biaya produksi per unit** (bisa dihitung dari rincian bahan, kemasan, dan tenaga), stok, varian, dan foto.
4. **Akun → Tambah akun:** maksimal 2 admin dan staff sebanyak yang perlu.
5. Bagikan link toko ke pembeli.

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
- Kalau `index.html` atau `admin.html` diperbarui: cukup commit di repository ini.

## Masalah umum

| Masalah | Solusi |
|---|---|
| "Link Apps Script di config.js belum diisi dengan benar" | Isi `config.js` dengan URL yang berakhiran `/exec` (langkah B). |
| "Tidak bisa terhubung ke server toko" | Pastikan deployment **Who has access: Anyone** dan URL di `config.js` sesuai dengan deployment yang aktif. |
| Editor Apps Script "tidak dapat membuka file" | Pakai jendela privat dengan hanya satu akun Google. |
| Lupa password | Staff: klik **Lupa password?** di layar masuk, lalu admin membuat password baru di **Akun → Permintaan reset password**. Admin: pemilik Google Sheet membuat password baru lewat menu **Toko Online → Reset password akun**. |
| Halaman masih tampilan lama | GitHub Pages butuh sampai 10 menit. Muat ulang dengan Ctrl+F5. |
| Foto atau QRIS tidak muncul | Foto disimpan di Google Drive dan dibagikan "siapa saja yang memiliki link". Akun Google sekolah atau kantor bisa melarang berbagi publik, jadi pakai akun Gmail pribadi. |
