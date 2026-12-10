# Ciora AG Bridge

Bridge lokal untuk Antigravity IDE. Antigravity memakai model dari Ciora AI Gateway, bukan dari Google, tanpa modifikasi apa pun pada aplikasi Antigravity.

> Repo ini adalah **distribusi rilis, bukan open source**. Tidak ada source code di sini. Hanya binary, dokumentasi, dan panduan. Lisensi MIT pada repo hanya meliputi file dokumentasi; binary tetap milik pembuat.

## Download

Ambil `Ciora AG Bridge.exe` dari [halaman Releases](../../releases), simpan di mana saja, jalankan langsung. Tanpa install, tanpa dependensi.

## Bagaimana cara kerjanya (non teknis)

Bayangkan Antigravity IDE adalah pelanggan tetap yang selama ini telepon ke satu kantor pusat Google setiap kali butuh jawaban. Ciora AG Bridge bekerja seperti **operator telepon yang diam-diam mengalihkan panggilan**:

1. **Saat kamu klik Hubungkan**, bridge berdiri di tengah sebagai "sekring pembelok". Dari sisi Antigravity, tidak ada yang berubah: ia tetap merasa menelepon nomor yang biasa, format percakapannya pun sama persis. Yang Antigravity tidak tahu: panggilan itu kini dijawab oleh server Ciora.

2. **Selama terhubung**, setiap pertanyaan kamu di IDE diterjemahkan ke bahasa yang dipahami model Ciora, dijawab, lalu diterjemahkan balik ke format asli Antigravity. Antigravity tidak curiga karena semua jawaban datang dengan "amplop" yang persis seperti biasanya.

3. **Saat kamu klik Putuskan**, pengalihan dicabut. Antigravity kembali menelepon Google langsung, seperti bridge tidak pernah ada. Tidak ada sisa, tidak ada perubahan permanen.

**Kenapa aman untuk akun Google kamu?**

- Bridge **tidak mengubah file maupun program Antigravity sama sekali**. Yang dipakai adalah jalur pengaturan resmi yang disediakan Antigravity sendiri.
- Login Google kamu tidak tersentuh. Email, password, token Google: semuanya tetap berjalan lewat jalur asli Google. Bridge tidak membaca dan tidak mengirimkannya ke mana pun.
- Dari sudut pandang Google, akun kamu hanya terlihat membuka Antigravity lalu menganggur. Tidak ada aktivitas aneh yang bisa dibaca.
- Data pairing kamu (akun Ciora, API key) tersimpan hanya di komputer kamu sendiri, per akun Windows. Tidak ada di dalam exe yang kamu bagikan ke orang lain.

## Cara pakai

1. Pastikan **Antigravity IDE** sudah terinstall dan sudah login akun Google.
2. Jalankan `Ciora AG Bridge.exe`.
3. Klik **Hubungkan Akun Ciora AI Gateway**, browser terbuka, login ciora.id, setujui pairing.
4. Pilih API key dan model (default: Ciora AI Free), klik **Hubungkan**.
5. Klik **Buka Antigravity IDE**, chat seperti biasa.

## Membaca indikator

- Titik hijau **Layanan Ciora** berdenyut saat ada request nyata yang dilayani Ciora, redup saat diam.
- Titik biru **Layanan Google** saat bridge dalam keadaan putus.
- Saldo akun Ciora tampil di pojok atas, menyegarkan otomatis tiap 30 detik.

## Aturan main

- Bridge harus tetap berjalan selama status Terhubung. Kalau ditutup, chat di IDE akan error sampai bridge dibuka lagi atau kamu Putuskan.
- Ganti model atau API key boleh kapan saja tanpa putus sambungan; berlaku untuk request berikutnya.
- Kalau Windows memunculkan SmartScreen saat pertama menjalankan: **More info** lalu **Run anyway**. Exe belum ditandatangani sertifikat kode, wajar untuk aplikasi indie.

## Verifikasi integritas

Setiap rilis menyertakan SHA256 di halaman Releases. Bandingkan dengan hasil PowerShell:

```powershell
Get-FileHash "Ciora AG Bridge.exe" -Algorithm SHA256
```
