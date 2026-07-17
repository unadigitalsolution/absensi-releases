# Absensi Sekolah — versi Electron (Server + Client)

Aplikasi absensi sekolah kamu sekarang dibungkus jadi aplikasi desktop
Electron dengan arsitektur **server + client**:

- **Server**: sebuah proses Node.js/Express kecil (`server/server.js`) yang
  menyimpan semua data (siswa, guru, log kehadiran, jadwal, pengaturan) di
  satu berkas `data/db.json`, dan menyediakan REST API di `/api/storage/...`.
- **Client**: halaman web yang sama seperti sebelumnya (`client/index.html`,
  tampilan/fitur TIDAK diubah sama sekali), tapi sekarang mengambil/menyimpan
  data lewat `fetch()` ke server, bukan lewat `window.storage` bawaan Claude.
- **main.js**: menjalankan server itu di dalam aplikasi Electron, lalu
  membuka jendela Electron yang memuat `https://localhost:4321` — jadi
  aplikasi Electron ini otomatis berperan sebagai server *sekaligus* salah
  satu client-nya.

## Kenapa ini penting: banyak perangkat, satu data

Karena server dijalankan di `0.0.0.0` (bukan cuma `localhost`), **komputer/
kiosk lain di jaringan WiFi/LAN yang sama** bisa membuka aplikasi ini lewat
browser biasa (Chrome/Edge) ke alamat:

```
https://<ip-komputer-server>:4321
```

Alamat IP ini akan tercetak otomatis di terminal saat server dijalankan,
misalnya:

```
- Device lain (LAN): https://192.168.1.10:4321
```

Server ini **hanya menyajikan HTTPS** (tidak ada lagi versi HTTP terpisah),
memakai sertifikat self-signed yang dibuat otomatis dan mencakup semua IP LAN
komputer ini. Ini sengaja dibuat begitu karena browser memblokir akses kamera
(untuk fitur verifikasi wajah / scan) di halaman yang dibuka lewat HTTP biasa
kecuali di `localhost` — dengan HTTPS di semua device, kamera bisa dipakai di
mana saja tanpa pengecualian.

Karena sertifikatnya self-signed (bukan dari otoritas resmi), **browser di
tiap perangkat client akan menampilkan peringatan "Not secure"/"Your
connection is not private" sekali saja di awal** — tinggal klik "Advanced" >
"Proceed anyway" (istilah beda-beda tiap browser/Smart TV), lalu halaman akan
terbuka normal dan tersimpan sebagai "dipercaya" untuk kunjungan berikutnya.

Jadi skenario yang cocok:
- 1 komputer (misalnya di ruang TU) menjalankan aplikasi Electron ini =
  **server** sekaligus panel admin.
- Beberapa kiosk/tablet lain (untuk scan QR di gerbang, di kelas, dsb) cukup
  buka browser ke alamat `https://<ip-server>:4321` tadi = **client**, tanpa
  install apa-apa, dan semua data (siswa, log absen, dsb.) otomatis sinkron
  karena sama-sama bicara ke satu server yang sama.

## Fitur WhatsApp: Konek Langsung + Sistem Kredit (seperti SIMTREN PRO)

Aplikasi ini sekarang punya koneksi WhatsApp langsung (tanpa gateway
berbayar pihak ketiga), dengan cara kerja yang sama seperti SIMTREN PRO:

- **Koneksi**: scan QR Code atau pakai Kode Pairing (tanpa kamera), dari
  menu **Pengaturan > Koneksi WhatsApp**. Sesi WA berjalan di **server**
  (bukan di tiap client), jadi satu koneksi WA yang sama dipakai bareng
  oleh jendela Electron maupun kiosk lain yang terhubung ke server ini.
  Status & QR disiarkan real-time ke semua client via Server-Sent Events.
- **Kredit WA**: setiap pesan yang *berhasil* terkirim memotong saldo
  (bonus dulu, baru saldo utama) sebesar tarif per pesan. Pemotongan
  dilakukan di server (bukan di browser) supaya akurat & tidak bisa
  dicurangi. Kredit awal default 1000, tarif default 1/pesan — atur
  sesuai kebutuhan di menu **Pengaturan > Kredit WA** (top up saldo/bonus
  manual, atau aktifkan mode Unlimited).
- **Wablas** (gateway berbayar pihak ketiga) masih tersedia sebagai
  opsi **cadangan**, tinggal centang "Aktifkan Wablas sebagai cadangan"
  di Pengaturan kalau suatu saat dibutuhkan.

Dependency baru yang dipakai: `@whiskeysockets/baileys` (koneksi WA),
`pino` (logger, dipakai Baileys), `qrcode` (render QR ke gambar).

## Perbaikan bug

File HTML asli yang diunggah punya bug: deklarasi `function
compressImage(file){...}` (dipakai untuk kompres logo sekolah) **hilang**,
sehingga seluruh script aplikasi gagal di-parse browser dan aplikasi tidak
pernah benar-benar berjalan. Sudah diperbaiki di `client/index.html`.

## Menu Jurnal Kelas

Menu sidebar baru **📔 Jurnal Kelas** — tabel jurnal kelas elektronik siap
pakai dengan 11 kolom: No, Hari/Tanggal, Mata Pelajaran, Jam Ke-,
Kelas/Fase, Materi Pokok, Target Capaian Pembelajaran, Kegiatan
Pembelajaran Singkat, Jumlah Siswa Absen (Nama & Alasan), Bentuk
Asesmen/Penilaian, Catatan Refleksi Guru.

- Sel tabel bisa langsung diklik & diketik (tersimpan otomatis).
- Atur jumlah baris sesuai kebutuhan (tombol "Terapkan").
- **📋 Salin sebagai Markdown** — menyalin tabel dalam format Markdown
  (`| kolom | kolom |`), juga tersedia di kotak teks di bagian bawah
  halaman untuk disalin manual.
- **📊 Salin untuk Excel/Sheets** — menyalin dalam format tab-separated;
  tinggal klik satu sel di Excel/Google Sheets lalu Ctrl+V, otomatis
  rapi per kolom.

## Cara menjalankan (mode pengembangan)

1. Pastikan Node.js sudah terinstal (v18 ke atas disarankan).
2. Install dependency:
   ```bash
   npm install
   ```
3. Jalankan aplikasi Electron (otomatis menyalakan server + membuka jendela):
   ```bash
   npm start
   ```
4. Untuk mengizinkan perangkat lain terhubung, pastikan komputer ini dan
   perangkat kiosk lain berada di jaringan WiFi/LAN yang sama, lalu buka
   alamat LAN yang tercetak di terminal dari browser di perangkat lain.

### Menjalankan server saja (tanpa Electron)

Berguna kalau kamu mau server jalan terus di satu komputer tanpa membuka
jendela desktop (misalnya di server kecil/mini PC), lalu semua orang akses
lewat browser:

```bash
npm run server
```

## Membuat installer (.exe/.dmg/.AppImage)

Proyek ini sudah disiapkan dengan `electron-builder`:

```bash
npm run dist
```

Hasil installer akan muncul di folder `dist/`.

## Struktur folder

```
absensi-elektron/
├── main.js                 # proses utama Electron (server + jendela)
├── package.json
├── server/
│   └── server.js            # Express: REST API + menyajikan file client
├── client/
│   ├── index.html            # UI aplikasi (sama seperti sebelumnya)
│   └── storage-client.js     # pengganti window.storage, via fetch() ke server
└── data/
    └── db.json               # "database" — semua data tersimpan di sini
```

## Apa yang diubah dari kode asli?

Hanya **dua hal**, tidak ada logika aplikasi yang diubah:

1. Ditambahkan `client/storage-client.js` yang mendefinisikan ulang
   `window.storage.get/set/delete/list` — persis API yang sama seperti
   sebelumnya — tapi mengambil/menyimpan data lewat `fetch()` ke server,
   bukan penyimpanan bawaan Claude.
2. Ditambahkan satu baris `<script src="storage-client.js"></script>` di
   `client/index.html`, tepat sebelum kode aplikasi utama dijalankan.

Karena `loadData()`/`saveData()` di kode asli kamu memang sudah dibungkus
rapi lewat `window.storage`, seluruh fitur (data siswa/guru, absensi QR,
absensi wajah, jadwal & panggilan guru, laporan, dsb.) tetap berjalan
seperti biasa — hanya lokasi penyimpanannya yang berubah, dari "server milik
Claude" menjadi "server milikmu sendiri" yang jalan di komputer kamu.

## Catatan

- Fitur scan QR (`html5-qrcode`), pembuat QR (`qrcodejs`), dan deteksi wajah
  (`face-api.js`) masih dimuat dari CDN saat aplikasi dibuka — jadi komputer
  yang menjalankan perlu koneksi internet minimal sekali (atau kamu bisa
  men-download pustaka tersebut dan menaruhnya di folder `client/vendor/`
  lalu mengubah `<script src>`-nya jika ingin sepenuhnya offline).
- Akses kamera (untuk scan QR / absen wajah) sudah diizinkan otomatis di
  `main.js` untuk jendela Electron. Di browser client lain (kiosk), izin
  kamera akan diminta oleh browser tersebut seperti biasa.
- Data tersimpan di `data/db.json` pada komputer yang menjalankan **server**
  (bukan di tiap kiosk). Cadangkan (backup) berkas ini secara berkala.
