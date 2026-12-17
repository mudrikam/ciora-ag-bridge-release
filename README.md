# Ciora AG Bridge

Alat pendamping untuk Antigravity IDE yang mendukung pemilihan penyedia model kustom. Build ini merupakan implementasi dari pendekatan custom model Antigravity yang dipublikasikan komunitas di GitHub, diarahkan ke Ciora AI Gateway.

Dengan alat ini kamu dapat memilih model sesuai kebutuhan, memakai akun dan saldo Ciora milikmu sendiri, serta kembali ke pengaturan standar Antigravity kapan pun dengan satu klik.

> Repo ini adalah **distribusi rilis, bukan open source**. Tidak ada source code di sini, hanya binary, dokumentasi, dan panduan. Lisensi MIT pada repo hanya meliputi file dokumentasi; binary tetap milik pembuat.

## Peringatan: risiko akun & tanpa jaminan

> [!WARNING]
> **Gunakan atas risiko sendiri.**
>
> - Cara kerja alat ini adalah mengarahkan trafik model Antigravity ke penyedia lain. Ini berada di luar penggunaan yang dimaksudkan oleh Google untuk layanannya dan **berpotensi melanggar Terms of Service Antigravity/Google**.
> - Laporan dari lapangan: sebagian akun Google pengguna **kena suspend** dengan alasan pelanggaran ToS, kemungkinan dari sweep anti-abuse otomatis. Akun Google kamu adalah taruhannya.
> - **Gunakan akun Google cadangan** (bukan akun utama) saat memakai alat ini. Kerugian saat suspend jadi nol: buat akun baru, login lagi, selesai.
> - Alat ini **tidak dimodifikasi, tidak memodifikasi**, dan tidak menyimpan kredensial Google. Risikonya murni pada sisi ToS penyedia, bukan keamanan kredensialmu.

> [!IMPORTANT]
> **TANPA JAMINAN.** Perangkat lunak ini disediakan "sebagaimana adanya", tanpa jaminan dalam bentuk apa pun, tersurat maupun tersirat, termasuk tanpa batasan jaminan kelayakan dagang, kesesuaian untuk tujuan tertentu, dan non-pelanggaran. Pembuat tidak bertanggung jawab atas klaim, kerusakan, atau kewajiban apa pun, termasuk suspend/pemblokiran akun Google, kehilangan akses, atau kerugian data, yang timbul dari penggunaan alat ini. Dengan menginstall dan menjalankan alat ini, kamu menyetujui ketentuan ini.

## Download

Ambil `Ciora AG Bridge.exe` dari [halaman Releases](../../releases), simpan di mana saja, jalankan langsung. Tanpa install, tanpa dependensi.

## Bagaimana cara kerjanya

Antigravity IDE mendukung pengaturan alamat server model kustom. Alat ini memakai jalur tersebut untuk menjembatani percakapan ke Ciora AI Gateway, dengan proses dua arah: permintaan diteruskan ke model pilihanmu, jawaban dikembalikan dalam format standar Antigravity.

1. **Hubungkan**: alamat server model dialihkan ke bridge yang berjalan di komputermu sendiri, lalu ke akun Ciora milikmu.
2. **Terhubung**: chat di IDE dilayani model Ciora pilihanmu. Indikator di aplikasi selalu menampilkan layanan yang sedang aktif.
3. **Putuskan**: alamat dikembalikan ke standar. Tidak ada perubahan permanen, tidak ada sisa.

**Soal keamanan:**

- Aplikasi Antigravity **tidak dimodifikasi sama sekali**. Tidak ada file yang diubah, tidak ada pembongkaran aplikasi.
- Proses berjalan sepenuhnya di komputermu, atas kendali dan persetujuanmu, dan dapat dibatalkan kapan saja.
- Data akun Ciora (pairing, API key) tersimpan hanya di komputer kamu sendiri, per akun Windows. Exe yang kamu terima tidak menyimpan data siapa pun.

## Cara pakai

1. Pastikan **Antigravity IDE** sudah terinstall dan sudah login.
2. Jalankan `Ciora AG Bridge.exe`.
3. Klik **Hubungkan Akun Ciora AI Gateway**, browser terbuka, login ciora.id, setujui pairing.
4. Pilih API key dan model (default: Ciora AI Free), klik **Hubungkan**.
5. Klik **Buka Antigravity IDE**, chat seperti biasa.

## Membaca indikator

- Titik hijau **Layanan Ciora** berdenyut saat ada request nyata yang dilayani Ciora, redup saat diam.
- Titik biru **Layanan Google** saat bridge dalam keadaan putus.
- Saldo akun Ciora tampil di pojok atas, menyegarkan otomatis tiap 30 detik.

## Kalau window muncul sebentar lalu tertutup sendiri

Beberapa user melaporkan window hitam muncul lalu tertutup. Penyebab paling umum dan cara mengatasinya:

1. **Kirim log crash ke developer**: saat app gagal jalan, ia menulis alasannya ke file `%APPDATA%\Ciora AG Bridge\crash.log` (buka File Explorer, tempel `%APPDATA%\Ciora AG Bridge` di address bar). Isinya menjelaskan persis kenapa gagal.
2. **WebView2 Runtime tidak ada**: Ciora AG Bridge butuh Microsoft Edge WebView2 Runtime, yang biasanya sudah ada di Windows 10/11. Cek di Settings > Apps. Kalau tidak ada, install dari situs resmi Microsoft (cari "WebView2 Runtime download").
3. **Antivirus memblok**: exe belum bertanda tangan sertifikat sehingga sebagian antivirus curiga. Kalau av menghapus atau menahannya, tambahkan pengecualian lalu unduh ulang file.
4. **Windows terlalu lama**: butuh Windows 10 (versi 1809 ke atas) atau Windows 11.

## Aturan main

- Bridge harus tetap berjalan selama status Terhubung. Kalau ditutup, chat di IDE akan error sampai bridge dibuka lagi atau kamu Putuskan.
- Ganti model atau API key boleh kapan saja tanpa putus sambungan; berlaku untuk request berikutnya.
- Kalau Windows memunculkan SmartScreen saat pertama menjalankan: **More info** lalu **Run anyway**. Exe belum ditandatangani sertifikat kode, wajar untuk aplikasi indie.

## Verifikasi integritas

Setiap rilis menyertakan SHA256 di halaman Releases. Bandingkan dengan hasil PowerShell:

```powershell
Get-FileHash "Ciora AG Bridge.exe" -Algorithm SHA256
```
