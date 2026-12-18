# AutoFollow Studio Local

Worker follow Instagram milik Anda sendiri untuk PR.Social, berjalan
sepenuhnya di komputer, ponsel, atau server Anda sendiri. Tanpa server
penjual, tanpa telemetri, tanpa database, tanpa API key, tanpa
pemeriksaan lisensi, tanpa `npm install` — cukup Node.js 18 atau lebih
baru dan cookies Anda sendiri.

**Guides / Panduan / Руководства:**
[English](en.md) · [Bahasa Indonesia](id.md) ·
[Русский](ru.md) · [Español](es.md) ·
[Português](pt.md) · [Türkçe](tr.md) ·
[العربية](ar.md) · [हिन्दी](hi.md) ·
[اردو](ur.md) · [বাংলা](bn.md) ·
[Tiếng Việt](vi.md) · [ไทย](th.md)

## Daftar isi

1. [Apa yang dilakukan program ini](#1-apa-yang-dilakukan-program-ini)
2. [Fitur](#2-fitur)
3. [Persyaratan](#3-persyaratan)
4. [Pohon file](#4-pohon-file)
5. [Instalasi](#5-instalasi)
6. [Menjalankan pertama kali, langkah demi langkah](#6-menjalankan-pertama-kali-langkah-demi-langkah)
7. [Cara mendapatkan cookies Anda](#7-cara-mendapatkan-cookies-anda)
8. [Penjelasan halaman](#8-penjelasan-halaman)
9. [Penjelasan pengaturan worker](#9-penjelasan-pengaturan-worker)
10. [Pesan status dan log](#10-pesan-status-dan-log)
11. [Dompet dan penarikan](#11-dompet-dan-penarikan)
12. [Beralih akun, menghapus cookies, keluar](#12-beralih-akun-menghapus-cookies-keluar)
13. [Bahasa](#13-bahasa)
14. [Cadangan dan pindah ke perangkat lain](#14-cadangan-dan-pindah-ke-perangkat-lain)
15. [Memperbarui ke versi baru](#15-memperbarui-ke-versi-baru)
16. [Menghentikan dan mencopot pemasangan](#16-menghentikan-dan-mencopot-pemasangan)
17. [Keamanan dan privasi](#17-keamanan-dan-privasi)
18. [Pemecahan masalah](#18-pemecahan-masalah)
19. [Pertanyaan yang sering diajukan (FAQ)](#19-pertanyaan-yang-sering-diajukan-faq)
20. [Lisensi](#20-lisensi)

## 1. Apa yang dilakukan program ini

AutoFollow Studio Local mengambil tugas follow Instagram dari PR.Social,
mengikuti akun tujuan memakai cookies Instagram Anda, menunggu jeda acak
yang wajar, mengonfirmasi tugas ke PR.Social, lalu mengumpulkan
hadiahnya ke saldo PR.Social Anda. Hal ini diulang secara otomatis
(Auto-Pilot) sampai Anda menghentikannya, tugasnya habis, atau batas
keamanan membuatnya beristirahat.

Semuanya berjalan di mesin Anda sendiri. Program hanya berbicara dengan
dua tempat: **pr.social** (tugas, saldo, penarikan) dan
**instagram.com** (aksi follow). Tidak ada server penjual, tidak ada
telemetri, tidak ada pemeriksaan versi, dan tidak ada API key. Instagram
adalah satu-satunya jaringan yang didukung.

## 2. Fitur

- Auto-Pilot untuk tugas follow Instagram, satu tugas dalam satu waktu
- Masuk dengan menempel cookies PR.Social Anda — tanpa akun tambahan
- Pengaturan worker: kecepatan jeda (5 preset), batas aksi per siklus,
  istirahat otomatis, penyegaran otomatis, penanganan kegagalan, mulai
  lagi setelah istirahat
- Saldo langsung, penghasilan hari ini, total dalam peninjauan dan yang
  sudah dibayarkan, jumlah tugas yang tersedia, log aktivitas berbahasa
  sederhana dengan pencarian
- Dompet: saldo, metode penarikan beserta minimumnya, alamat tersimpan,
  formulir penarikan, dan riwayat
- Halaman Akun: profil PR.Social dan akun Instagram yang terhubung
- Halaman Cookies: beralih akun PR.Social, menambah/menghapus cookies
  Instagram
- Halaman panduan publik yang bisa dibuka tanpa masuk
- Antarmuka dan log dalam 12 bahasa, mengikuti bahasa browser Anda
- Sangat ringan: tanpa dependensi, tanpa langkah build, berjalan di
  komputer lama dan ponsel Android (Termux)
- Desain responsif; navigasi bawah di ponsel

## 3. Persyaratan

- **Node.js 18 atau lebih baru** (gratis dari https://nodejs.org) — atau
  Docker, yang tidak membutuhkan Node.js di mesin utama
- Akun PR.Social dengan akun Instagram yang terhubung di pr.social
- Cookies Instagram dari akun Instagram yang sama dengan yang terhubung
- Ruang disk sekitar 1 MB; RAM dan CPU sangat sedikit

Tanpa `npm install`, tanpa database, tanpa file konfigurasi yang perlu
diubah.

## 4. Pohon file

Setelah diekstrak, folder program tampak seperti ini:

```text
autofollow-studio-local/
├── README.md               Panduan ini (Bahasa Inggris)
├── package.json            Nama program, versi, syarat Node.js
├── server.js               Seluruh server web lokal — jalankan file ini
├── start-windows.bat       Windows: klik dua kali untuk memulai
├── start.sh                macOS / Linux: jalankan ./start.sh untuk memulai
├── Dockerfile              Resep untuk membangun image Docker
├── docker-compose.yml      Memulai Docker satu perintah (data di ./data)
├── .gitignore              Menjaga folder data/ Anda di luar git
├── lib/                    Logika program (jangan diubah)
│   ├── core.js             Permintaan PR.Social + Instagram, pengurai cookies
│   ├── worker.js           Putaran Auto-Pilot, jeda, istirahat, batas aman
│   ├── store.js            Membaca/menulis data/config.json
│   ├── i18n.js             Deteksi bahasa dan pemuatan terjemahan
│   └── locales/            Teks antarmuka + log, satu file per bahasa
│       ├── en.json  id.json  ru.json  es.json  pt.json  tr.json
│       └── ar.json  hi.json  ur.json  bn.json  vi.json  th.json
├── public/                 Antarmuka web yang tampil di browser Anda
│   ├── index.html          Kerangka halaman
│   ├── app.js              Logika antarmuka (worker, dompet, akun, …)
│   └── style.css           Tampilan (tema gelap, responsif, navigasi bawah)
├── readme/                 Panduan ini diterjemahkan, satu file per bahasa
│   ├── en.md  id.md  ru.md  es.md  pt.md  tr.md
│   └── ar.md  hi.md  ur.md  bn.md  vi.md  th.md
├── tests/
│   └── app.test.js         Tes otomatis (node --test tests/app.test.js)
└── data/                   Dibuat otomatis saat pertama dijalankan
    └── config.json         Cookies, pengaturan, bahasa ANDA (mode 600)
```

Satu-satunya file yang berisi rahasia Anda adalah `data/config.json`.
Cadangkan untuk pindah ke perangkat lain; hapus untuk menghilangkan
semuanya (lihat bagian 14 dan 16). Jangan pernah membagikannya kepada
siapa pun.

## 5. Instalasi

### 5.1 Windows

1. Pasang Node.js 18+ (LTS) dari https://nodejs.org, terima pengaturan
   bawaannya.
2. Ekstrak program di mana saja, misalnya `C:\autofollow-studio-local`.
3. Klik dua kali **`start-windows.bat`**. Jendela hitam terbuka dan tetap
   terbuka — itulah program yang sedang berjalan. Jangan tutup selama
   bekerja.
4. Buka **http://127.0.0.1:3000** di browser Anda.

Jika Windows SmartScreen atau antivirus Anda bertanya, izinkan saja:
program ini hanya Node.js yang menjalankan `server.js` dari folder yang
Anda ekstrak.

### 5.2 macOS

1. Pasang Node.js 18+ (LTS) dari https://nodejs.org.
2. Ekstrak program, buka **Terminal**, dan masuk ke foldernya:
   `cd ~/Downloads/autofollow-studio-local` (sesuaikan jalurnya).
3. Jalankan `./start.sh` (atau `node server.js`).
4. Buka **http://127.0.0.1:3000** di browser Anda.

Jika macOS memblokir `start.sh` ("permission denied"), jalankan
`chmod +x start.sh` sekali, atau cukup gunakan `node server.js`.

### 5.3 Linux

1. Pasang Node.js 18+ dengan pengelola paket Anda atau dari nodejs.org.
   Periksa dengan `node --version` — harus mencetak v18 atau lebih
   tinggi.
2. Ekstrak, buka terminal di foldernya, jalankan `./start.sh` atau
   `node server.js`.
3. Buka **http://127.0.0.1:3000**.

Agar tetap berjalan setelah terminal ditutup, gunakan `screen`, `tmux`,
atau layanan systemd yang menjalankan `node server.js` di folder
program.

### 5.4 Android (Termux)

1. Pasang **Termux** (versi F-Droid disarankan).
2. Di Termux jalankan:

   ```sh
   pkg update && pkg install nodejs unzip
   unzip autofollow-studio-local.zip
   cd autofollow-studio-local
   termux-wake-lock
   node server.js
   ```

3. Buka **http://127.0.0.1:3000** di browser ponsel Anda.
4. Biarkan Termux tetap terbuka selama worker berjalan.
   `termux-wake-lock` mencegah Android membekukannya; matikan juga
   pengoptimalan baterai untuk Termux di pengaturan Android. Hentikan
   dengan **Ctrl+C** di Termux.

### 5.5 Docker

Dengan Docker Anda tidak membutuhkan Node.js di mesin utama:

```sh
docker compose up -d
# buka http://127.0.0.1:3000
```

Cookies dan pengaturan Anda berada di `./data` di mesin utama
(dipasang ke dalam kontainer), sehingga tetap ada setelah kontainer
dibangun ulang. Hentikan dengan `docker compose down`. File compose
secara bawaan hanya terikat ke `127.0.0.1`; menghapus awalan itu membuka
halaman ke jaringan Anda — lakukan hanya di belakang firewall atau
reverse proxy (lihat bagian 17).

### 5.6 Server Anda sendiri (VPS / cloud)

Pasang Node.js 18+, ekstrak, lalu jalankan:

```sh
HOST=0.0.0.0 PORT=3000 node server.js
```

`PORT` mengubah port (bawaan 3000). `HOST=0.0.0.0` membuat halaman bisa
dijangkau dari perangkat lain. **Peringatan:** siapa pun yang bisa
membuka halaman dapat memakai cookies Anda dan menarik saldo Anda.
Lindungi dengan firewall, reverse proxy dengan HTTPS dan autentikasi,
atau terowongan SSH (`ssh -L 3000:127.0.0.1:3000 user@server`, lalu
biarkan `HOST` bawaan). Terowongan SSH adalah pilihan paling aman.

## 6. Menjalankan pertama kali, langkah demi langkah

1. Mulai program (bagian 5) dan buka http://127.0.0.1:3000.
2. Anda tiba di **Masuk** (`/login`). Jika ingin membaca dulu, tekan
   tombol panduan — `/guide` bersifat publik dan tidak perlu masuk.
3. Tempel **cookies PR.Social** Anda (bagian 7) dan tekan **Masuk**.
   Program memeriksanya hanya ke PR.Social dan menyimpannya secara lokal
   di `data/config.json`.
4. Munculan bertuliskan **Hubungkan Instagram dulu** muncul jika cookies
   Instagram belum ada. Tekan **Tambah cookies Instagram** untuk pergi ke
   `/cookies`, atau tutup munculan dengan **×** / **Nanti** — spanduk
   lalu tetap ada di halaman Worker sampai Instagram terhubung.
5. Di `/cookies`, tempel **cookies Instagram** Anda dan simpan. Tidak ada
   pemeriksaan nama pengguna; hanya kunci cookies wajib yang harus ada.
6. Pergi ke **Worker** (`/worker`), pastikan **Auto** menyala untuk
   Instagram, dan tekan **Mulai Auto-Pilot**. Perhatikan log aktivitas:
   tugas diambil → diikuti → menunggu → mengonfirmasi → selesai, dengan
   hadiah yang terus bertambah.
7. Tekan **Hentikan worker** kapan saja. Program menyelesaikan langkah
   yang sedang berjalan dengan aman, bukan memotong tugas di tengah.

## 7. Cara mendapatkan cookies Anda

Cookies adalah sesi masuk yang sudah dimiliki browser Anda. Program ini
memakainya sebagai pengganti kata sandi Anda, sehingga Anda tidak pernah
mengetik kata sandi di sini.

### Di komputer

1. Pasang ekstensi pengekspor cookies di browser Anda, misalnya
   **Cookie-Editor** atau **EditThisCookie**.
2. Buka **pr.social**, masuk, dan pastikan itu akun yang benar.
3. Klik ikon ekstensi dan **Export** (format JSON). Cookies disalin ke
   papan klip Anda.
4. Tempel ke program ini (halaman Masuk untuk PR.Social).
5. Ulangi di **instagram.com** dengan akun Instagram yang terhubung di
   PR.Social, lalu tempel ke kotak Instagram di `/cookies`.

### Di ponsel

Gunakan browser yang mendukung ekstensi (misalnya Quetta, Kiwi, atau
Mises), masuk ke pr.social dan instagram.com di sana, ekspor dengan
ekstensi cookies, dan tempel dengan cara yang sama. Masuk di **aplikasi**
Instagram saja tidak cukup — cookies harus berasal dari sesi browser.

### Format yang diterima dan kunci wajib

- Ekspor JSON dari ekstensi cookies, **atau** teks header Cookie mentah
  (`name=value; name2=value2; …`). Keduanya bekerja untuk kedua situs.
- Cookies PR.Social harus berisi **`token`** (biasanya juga `kd`,
  `door`).
- Cookies Instagram harus berisi **`sessionid`**, **`csrftoken`**, dan
  **`ds_user_id`**.
- Tempel cookies tiap situs ke kotaknya sendiri — cookies Instagram
  tidak bekerja untuk PR.Social dan sebaliknya.

Cookies kedaluwarsa saat Anda keluar dari situs, mengganti kata sandi,
atau setelah beberapa minggu. Jika itu terjadi, ekspor cookies baru dan
tempel lagi (bagian 12). Jangan pernah membagikan cookies kepada siapa
pun: kekuatannya sama seperti kata sandi Anda.

## 8. Penjelasan halaman

- **`/login` — Masuk.** Tempel cookies PR.Social untuk masuk. Berisi
  tombol ke panduan publik. Jika cookies PR.Social sudah tersimpan, Anda
  langsung dibawa ke halaman Worker.
- **`/worker` — Worker.** Halaman utama. Saldo, penghasilan hari ini,
  total dalam peninjauan dan yang sudah dibayarkan; berapa tugas follow
  Instagram yang tersedia sekarang; kartu kontrol Auto-Pilot (Auto
  nyala/mati, Reset, mulai lagi setelah istirahat, Mulai/Henti); semua
  pengaturan worker; tugas terbaru; dan log aktivitas langsung dengan
  pencarian dan penghapusan. Jika Instagram belum terhubung, munculan
  (bisa ditutup dengan ×) dan spanduk permanen mengingatkan Anda.
- **`/wallet` — Dompet.** Saldo PR.Social, metode penarikan beserta
  minimum dan biayanya, alamat tersimpan Anda, formulir penarikan, dan
  riwayat transaksi. Lihat bagian 11.
- **`/account` — Akun.** Profil PR.Social Anda (nama pengguna, saldo,
  statistik) dan akun Instagram yang terhubung di PR.Social. Gunakan
  untuk memastikan Anda masuk dengan akun yang benar.
- **`/cookies` — Cookies.** Mengganti cookies PR.Social (ini mengalihkan
  akun yang dikerjakan program; worker berhenti lebih dulu), dan
  menambah/mengganti/menghapus cookies Instagram. Nilai cookies tersimpan
  tidak pernah ditampilkan kembali — hanya apakah sudah terpasang.
- **`/guide` — Panduan.** Bantuan langkah demi langkah di dalam program,
  dalam bahasa Anda. Publik: terbuka tanpa masuk.

Di ponsel, navigasi berupa bilah bawah; di desktop, bilah samping.
Pemilih bahasa dan Keluar ada di bagian atas.

## 9. Penjelasan pengaturan worker

Pengaturan tersimpan otomatis saat diubah. Kecepatan jeda hanya bisa
diubah saat worker berhenti.

- **Auto (kartu Instagram)** — sakelar nyala/mati untuk otomatisasi
  Instagram. Auto-Pilot hanya bisa dimulai saat Auto menyala.
  Mematikannya menghentikan pekerjaan Instagram.
- **Reset** — mengatur ulang penghitung aksi siklus saat ini ke 0,
  sehingga istirahat otomatis berikutnya datang lebih lambat. Gunakan
  seperlunya; istirahat melindungi akun Anda.
- **Mulai lagi otomatis setelah istirahat selesai** — saat istirahat
  atau masa tenang selesai, mulai worker lagi dengan sendirinya. Mati
  secara bawaan: setelah istirahat panjang worker tetap mati sampai Anda
  menekan Mulai.
- **Kecepatan jeda** — jeda acak yang dipakai dua kali per tugas
  (setelah follow, sebelum mengonfirmasi; dan sebelum tugas berikutnya):
  - Sangat lambat: 22–30 detik
  - Lambat: 15–22 detik
  - **Normal: 10–15 detik (disarankan)**
  - Cepat: 8–10 detik
  - Sangat cepat: 6–8 detik
  Lebih lambat lebih lembut bagi akun Instagram Anda. Akun baru atau
  lemah sebaiknya memakai Lambat atau Sangat lambat.
- **Batas aksi / siklus** (bawaan **50**, rentang 1–100) — berapa follow
  berhasil sebelum worker mengambil istirahat otomatis.
- **Istirahat otomatis, menit** (bawaan **60**, rentang 1–240) — berapa
  lama istirahat itu berlangsung. Setelahnya worker melanjutkan sendiri
  (atau menunggu Anda, jika mulai-lagi-setelah-istirahat mati dan
  istirahatnya adalah masa tenang).
- **Penyegaran otomatis daftar tugas** — saat menyala, jumlah tugas yang
  tersedia di halaman Worker disegarkan setiap 30 detik. Ini tidak
  memengaruhi worker itu sendiri, yang selalu memuat tugas baru.
- **Jika gagal?** — apa yang terjadi saat worker gagal berulang kali:
  **Berhenti** membiarkannya mati; **Mulai lagi** mencoba lagi secara
  otomatis.
- **Percobaan ulang maksimum** (1–10, bawaan 3) — berapa kali mulai ulang
  otomatis diizinkan saat "Mulai lagi" dipilih.

Titik awal yang disarankan: kecepatan Normal, batas 50, istirahat 60
menit, penyegaran otomatis menyala, Jika gagal = Berhenti. Turunkan
batas dan perlambat jika Instagram pernah memperingatkan akun Anda.

## 10. Pesan status dan log

Log memakai kata-kata sederhana. Pesan yang paling umum:

- **Tugas diambil / Diikuti / Mengonfirmasi / Tugas selesai** — siklus
  normal. "Hadiah sesi" adalah yang Anda peroleh sejak menekan Mulai.
- **Sudah diikuti** — Anda sudah mengikuti akun itu; tugas tetap
  dikonfirmasi dan dibayar.
- **Tidak ada tugas follow saat ini** — PR.Social tidak punya tugas
  untuk Anda saat ini. Worker menunggu dan memeriksa lagi sendiri.
- **PR.Social sedang menjeda tugas (paused)** — PR.Social sementara
  menjeda tugas Instagram. Bukan kesalahan akun; worker menunggu dan
  mencoba lagi.
- **Follow sedang diperiksa** — PR.Social sedang memeriksa daftar follow
  Anda. Worker menunggu 5 menit dan melanjutkan otomatis. Jangan
  unfollow akun selama waktu ini.
- **Batas per jam/harian tercapai** — batas PR.Social sendiri untuk akun
  Anda. Worker beristirahat sekitar menit yang disebutkan, lalu
  melanjutkan.
- **Diminta melambat (rate limit)** — Instagram atau PR.Social ingin
  tempo lebih lambat. Worker beristirahat dan melanjutkan; pertimbangkan
  kecepatan jeda yang lebih lambat.
- **Batas aksi tercapai / Beristirahat / Istirahat selesai** — batas
  siklus dan istirahat otomatis Anda sendiri (bagian 9) bekerja sesuai
  pengaturan.
- **Tidak bisa follow / melewati tugas ini** — satu tugas itu gagal
  (akun pribadi, terhapus, atau terblokir). Tugas dibatalkan dan worker
  lanjut; saldo Anda tidak dirugikan.
- **Tugas membutuhkan tangkapan layar** — tugas tangkapan layar tidak
  dikerjakan Auto-Pilot; tugas dibatalkan dan dilewati.
- **Sesi ditolak / cookies kedaluwarsa** — cookies berhenti bekerja.
  Ekspor cookies baru dan tempel di `/cookies`, lalu mulai lagi.
- **Aksi follow dibatasi sementara (soft block)** — Instagram membatasi
  akun Anda. Istirahatkan beberapa jam, lalu gunakan kecepatan lebih
  lambat dan batas aksi lebih rendah.
- **Dalam peninjauan** (Worker/Dompet) — hadiah yang masih diperiksa
  PR.Social sebelum menjadi saldo yang bisa ditarik. Ini normal.

## 11. Dompet dan penarikan

1. Buka **Dompet** dan biarkan tersinkron dengan PR.Social.
2. Periksa **saldo** dan tabel **metode**: tiap metode (misalnya USDT
   BEP-20, USDT TRC-20, TRX, TON, BTC, ETH, SOL — apa pun yang
   ditawarkan PR.Social untuk akun Anda) punya minimum dan biayanya
   sendiri.
3. Di formulir penarikan, masukkan **jumlah** (atau "tarik semua"),
   pilih **metode/jaringan**, dan periksa **alamat tujuan**. Alamat itu
   terisi lebih dulu dari alamat PR.Social tersimpan Anda bila tersedia.
4. **Periksa ulang alamat dan jaringan.** Kripto yang terkirim ke alamat
   salah atau jaringan salah tidak bisa dikembalikan oleh siapa pun.
5. Konfirmasi. Permintaan langsung pergi ke PR.Social; program ini tidak
   pernah menyentuh uang Anda.
6. PR.Social mungkin **menahan** penarikan baru untuk sementara (penahanan
   keamanan, konfirmasi email) sebelum membayar. Status dan riwayat di
   halaman Dompet menunjukkan apa yang dilaporkan PR.Social.

Tarik hanya ke alamat yang Anda kuasai, di jaringan persis yang disebut
metode. Jika saldo di bawah minimum suatu metode, terus kerjakan tugas
atau pilih metode dengan minimum lebih rendah.

## 12. Beralih akun, menghapus cookies, keluar

- **Beralih akun PR.Social:** buka `/cookies`, tempel cookies PR.Social
  akun lain, dan simpan. Worker berhenti lebih dulu; lalu masuk, saldo,
  dompet, dan tugas semuanya milik akun baru. Cookies Instagram tetap
  seperti semula — ganti juga jika akun PR.Social baru punya Instagram
  terhubung yang berbeda.
- **Mengganti cookies Instagram:** tempel yang baru di `/cookies` dan
  simpan. Lakukan ini setiap kali log mengatakan sesi Instagram ditolak.
- **Menghapus cookies Instagram:** gunakan tombol hapus di `/cookies`.
  Munculan/spanduk kembali dan worker tidak bisa dimulai sampai cookies
  baru ditambahkan.
- **Keluar:** gunakan **Keluar** di bagian atas. Ini menghapus cookies
  PR.Social tersimpan dari komputer ini dan menghentikan worker. Akun
  PR.Social Anda sendiri tidak tersentuh; masuk lagi kapan saja dengan
  menempel cookies.

## 13. Bahasa

Antarmuka, panduan, dan log mengikuti **bahasa browser** Anda secara
otomatis pada kunjungan pertama. Pilih bahasa lain secara manual di
bagian atas halaman mana pun; pilihan itu diingat di komputer ini.
Tersedia: English, Bahasa Indonesia, Русский, Español, Português,
Türkçe, العربية (kanan-ke-kiri), हिन्दी, اردو (kanan-ke-kiri), বাংলা,
Tiếng Việt, ไทย. Panduan ini diterjemahkan di folder `readme/`.

## 14. Cadangan dan pindah ke perangkat lain

Semua yang pribadi ada di **`data/config.json`** (cookies, pengaturan,
bahasa, metode/alamat penarikan terakhir).

- **Cadangan:** salin folder `data/` ke tempat yang aman dan pribadi.
  Isinya cookies yang masih hidup — perlakukan salinannya seperti kata
  sandi.
- **Pindah:** pasang program di perangkat baru, jalankan sekali,
  hentikan, ganti `data/config.json`-nya dengan salinan Anda, jalankan
  lagi. Anda masuk dengan akun dan pengaturan yang sama.
- Jangan menjalankan cookies yang sama di dua mesin pada waktu yang sama;
  tugas bisa bertabrakan dan PR.Social/Instagram dapat membatasi akun.

## 15. Memperbarui ke versi baru

1. Hentikan worker dan tutup program (Ctrl+C / tutup jendela /
   `docker compose down`).
2. Ekstrak versi baru **di atas** folder lama, mengganti file, tetapi
   **jaga folder `data/` Anda** tetap tidak tersentuh.
3. Mulai lagi. Cookies, pengaturan, dan bahasa masih ada.

Jika ada yang tampak salah setelah memperbarui, segarkan paksa halaman
browser (Ctrl+F5) agar memuat file antarmuka yang baru.

## 16. Menghentikan dan mencopot pemasangan

- **Menghentikan worker:** tombol Henti di `/worker`.
- **Menghentikan program:** Ctrl+C di terminalnya, tutup jendela hitam
  di Windows, atau `docker compose down` untuk Docker.
- **Mencopot pemasangan:** hapus folder program. Menghapus `data/` di
  dalamnya juga menghapus cookies tersimpan Anda dari komputer ini. Tidak
  ada hal lain yang terpasang di mana pun (tanpa entri registry, tanpa
  layanan latar belakang), selain Node.js/Docker itu sendiri, yang boleh
  Anda simpan.

## 17. Keamanan dan privasi

- Cookies hanya disimpan di `data/config.json` di mesin Anda (mode file
  600 bila didukung) dan hanya dikirim ke **pr.social** dan
  **instagram.com**. Tanpa server penjual, tanpa telemetri, tanpa
  analitik.
- Program secara bawaan terikat ke **127.0.0.1**: hanya komputer Anda
  sendiri yang bisa membukanya. `HOST=0.0.0.0` membukanya ke perangkat
  lain — siapa pun yang bisa membuka halaman dapat memakai cookies Anda
  dan menarik saldo Anda. Lindungi (firewall, reverse proxy HTTPS dengan
  masuk, terowongan SSH).
- Jangan pernah membagikan cookies, tangkapan layar yang menunjukkan
  cookies, atau `data/config.json` kepada siapa pun, termasuk orang yang
  mengaku sebagai dukungan. Dukungan asli tidak pernah membutuhkan
  cookies Anda.
- Otomatisasi selalu membawa sebagian risiko akun. Gunakan jeda dan
  istirahat yang wajar, jangan berjalan 24/7 dengan kecepatan sangat
  cepat, jaga profil Instagram Anda tetap lengkap (foto, unggahan), dan
  berhenti beberapa jam jika Instagram memperingatkan atau membatasi
  akun.
- Penghasilan bergantung pada pasokan tugas dan aturan PR.Social; tidak
  ada jumlah yang dijamin program ini.

## 18. Pemecahan masalah

- **"Node.js tidak terpasang" / `node: command not found`** — pasang
  Node.js 18+ dari https://nodejs.org, lalu buka terminal **baru** dan
  coba lagi. Periksa dengan `node --version`.
- **Versi Node terlalu lama (di bawah 18)** — perbarui Node.js; versi lama
  tidak punya `fetch` bawaan yang dipakai program ini.
- **Port 3000 sudah dipakai (EADDRINUSE)** — salinan lain mungkin masih
  berjalan; tutup, atau mulai di port lain:
  `PORT=3001 node server.js`, lalu buka http://127.0.0.1:3001.
- **Halaman tidak terbuka** — apakah jendela/terminal program masih
  terbuka? Apakah Anda memakai `http://127.0.0.1:3000` (bukan https)? Di
  server, periksa `HOST`/`PORT` dan firewall.
- **Masuk menolak cookies PR.Social** — ekspor lagi saat masuk di
  pr.social; pastikan tempelan berisi `token`; jangan tempel cookies
  Instagram ke kotak PR.Social. Keluar/masuk di pr.social dan ekspor
  cookies baru jika masih gagal.
- **Cookies Instagram ditolak saat menyimpan** — tempelan harus berisi
  `sessionid`, `csrftoken`, dan `ds_user_id`. Ekspor dari instagram.com
  di browser tempat akun itu masuk.
- **Munculan/spanduk "Hubungkan Instagram dulu" terus tampil** — cookies
  Instagram belum tersimpan. Tambahkan di `/cookies`; spanduk hilang
  begitu terpasang.
- **Worker tidak mau mulai** — Auto harus menyala, cookies Instagram
  harus terpasang, dan akun Instagram harus terhubung di PR.Social
  (periksa `/account`). Baca baris log pertama; di sana disebutkan apa
  yang kurang.
- **Tidak ada tugas untuk waktu lama** — pasokan tugas adalah keputusan
  PR.Social; keadaan terjeda/terbatas ditangani otomatis. Periksa
  pr.social langsung untuk melihat apakah ada tugas untuk akun Anda.
- **Tugas gagal atau Instagram membatasi akun** — istirahat beberapa jam,
  beralih ke Lambat/Sangat lambat, turunkan batas aksi, dan pastikan
  cookies Instagram milik akun yang terhubung di PR.Social.
- **Saldo tampak lama** — buka `/wallet` untuk menyinkronkan, atau tunggu
  konfirmasi tugas berikutnya; hadiah dalam peninjauan belum menjadi
  saldo.
- **Worker Termux berhenti saat layar mati** — jalankan
  `termux-wake-lock`, matikan pengoptimalan baterai untuk Termux, dan
  biarkan Termux terbuka. Sebagian ponsel juga butuh "izinkan aktivitas
  latar belakang".
- **Halaman Docker tidak terbuka** — `docker compose ps` untuk melihat
  apakah berjalan, `docker compose logs` untuk kesalahan; alamatnya
  http://127.0.0.1:3000 di mesin utama Docker.
- **Lupa akun mana yang masuk** — buka `/account`; di sana tampil nama
  pengguna PR.Social dan Instagram yang terhubung.

## 19. Pertanyaan yang sering diajukan (FAQ)

- **Apakah bekerja tanpa komputer saya menyala?** Tidak. Program berjalan
  di tempat Anda memulainya: komputer, ponsel (Termux), Docker, atau
  server Anda.
- **Bisakah saya menutup tab browser?** Bisa. Worker berjalan di program,
  bukan di tab. Biarkan programnya sendiri tetap berjalan.
- **Bisakah saya memakai beberapa akun PR.Social?** Satu dalam satu waktu
  per salinan. Beralih akun di `/cookies`, atau jalankan salinan terpisah
  di folder terpisah dengan nilai `PORT` berbeda (dan akun Instagram
  berbeda). Jangan pernah menjalankan cookies yang sama dua kali
  sekaligus.
- **Apakah mengerjakan suka, komentar, atau jaringan lain?** Tidak —
  hanya tugas follow Instagram. Tugas tangkapan layar dilewati otomatis.
- **Apakah kata sandi saya dibutuhkan?** Tidak pernah. Hanya cookies,
  disimpan secara lokal.
- **Mengapa hadiah masuk "dalam peninjauan"?** PR.Social memeriksa
  sebagian tugas sebelum membayar. Hadiah pindah ke saldo saat PR.Social
  menyetujuinya.
- **Bisakah saya mengganti port atau membukanya dari ponsel di Wi-Fi yang
  sama?** `PORT=8080 node server.js` mengganti port. `HOST=0.0.0.0`
  membukanya ke jaringan Anda — baca peringatan di bagian 17 dulu.
- **Apa yang dilakukan Reset?** Hanya menolkan penghitung siklus saat
  ini; tidak menghapus cookies, pengaturan, atau penghasilan.

## 20. Lisensi

Disediakan untuk pemakaian pembeli sendiri. Jangan disebarluaskan.
