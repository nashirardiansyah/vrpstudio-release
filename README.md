# VRP Studio — unduhan

**VRP Studio** adalah aplikasi desktop untuk merencanakan rute kendaraan (VRP): pengiriman ke pelanggan di peta asli,
picking di gudang, dan uji algoritma. Repo ini hanya berisi **installer**; kode sumbernya tidak dibagikan.

🌐 **Situs:** https://nashirardiansyah.github.io/vrpstudio-release/ — apa itu VRP Studio, fitur, edisi, dan unduhan.

## Unduh

Buka **[Releases](../../releases/latest)** dan pilih berkas untuk komputer Anda:

| Sistem | Berkas |
|---|---|
| Windows 10/11 (64-bit) | `VRP_Studio_<versi>_setup.exe` |
| macOS (Apple Silicon M1–M4) | `VRP_Studio_<versi>_mac_arm64.dmg` |
| macOS (Intel) | `VRP_Studio_<versi>_mac_x64.dmg` |

Setiap rilis mencantumkan **SHA-256** berkasnya. Aplikasi juga memberi tahu bila ada versi baru.

### Windows: pertama kali membuka

Bila muncul **"Windows protected your PC"**, pilih **More info → Run anyway**, lalu ikuti langkah pemasangan.

### macOS: pertama kali membuka

VRP Studio belum terdaftar (notarisasi) di Apple, jadi macOS menahannya saat pertama dibuka. Cukup sekali:

1. Buka berkas `.dmg`, lalu seret **VRP Studio** ke folder **Applications**.
2. Buka **VRP Studio** dari Applications. macOS menampilkan pesan *"VRP Studio Not Opened"* atau
   *"Apple could not verify…"*. Tekan **Done**.
3. Buka **System Settings → Privacy & Security**, gulir ke bagian **Security**. Di sana tertulis
   *"VRP Studio was blocked…"*: tekan **Open Anyway**, masukkan kata sandi Mac, lalu **Open Anyway** sekali lagi.

Berikutnya VRP Studio terbuka seperti aplikasi biasa.

**Bila muncul "VRP Studio is damaged and can't be opened"** atau tombol *Open Anyway* tidak ada:
buka **Terminal** (Applications → Utilities), tempel perintah ini, tekan Enter, lalu buka VRP Studio lagi.

```
xattr -cr "/Applications/VRP Studio.app"
```

Perintah itu hanya menghapus tanda "diunduh dari internet" pada VRP Studio; pengaturan keamanan Mac tidak berubah.

## Lisensi

Tanpa kunci, aplikasi berjalan sebagai edisi **Demo** (gratis, dengan batas data dan tanda air laporan).
Edisi **Education** (gratis untuk mahasiswa, dosen, dan peneliti) dan **Komersial** diajukan lewat
**[portal lisensi VRP Studio](https://script.google.com/macros/s/AKfycbylTisCOSh4xI765LPgD5bo899VeACO_rBjnaGRdEMnlbtxq_4ss8jKtKVy7yusYw0oxQ/exec)**.
Ketentuan lengkap ada di aplikasi: menu **Tentang › Lisensi & Hak Cipta**.

Coba dulu tanpa memasang apa pun: [pratinjau web VRP Studio](https://claude.ai/artifact/98ttZzVP4Wmxf732jbERxE).

## Peta jalan

Aplikasi dapat mengunduh peta jalan per pulau (data © OpenStreetMap contributors, ODbL 1.0) untuk menghitung jarak
jalan secara offline.

---

© 2026 Muhammad Nashir Ardiansyah. Hak cipta dilindungi undang-undang.
