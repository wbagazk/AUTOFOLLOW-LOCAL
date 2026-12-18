# AutoFollow Studio Local

Worker follow PR.Social milikmu sendiri, di komputermu sendiri.

[English](en.md) · [Bahasa Indonesia](id.md) · [Русский](ru.md) · [Español](es.md) · [Português](pt.md) · [Türkçe](tr.md) · [العربية](ar.md) · [हिन्दी](hi.md) · [اردو](ur.md) · [বাংলা](bn.md) · [Tiếng Việt](vi.md) · [ไทย](th.md)

## Apa program ini?

AutoFollow Studio Local berjalan di komputer atau servermu sendiri. Program mengambil tugas follow Instagram dari PR.Social, follow akunnya dengan cookies kamu, mengonfirmasi tugas, dan mengumpulkan reward. Tidak ada yang dikirim ke penjual: cookies tetap di mesinmu dan hanya berbicara ke pr.social dan instagram.com.

## Pasang dan jalankan

Kamu butuh Node.js 18 atau lebih baru. Ekstrak program, buka terminal di foldernya, lalu jalankan: node server.js — kemudian buka http://127.0.0.1:3000 di browser. Pengguna Windows bisa klik dua kali start-windows.bat. Instruksi Docker dan Android (Termux) ada di folder readme.

### Kebutuhan

Node.js 18 atau lebih baru. Tanpa npm install, tanpa database.

Windows: `start-windows.bat`

macOS / Linux:

```sh
./start.sh
```

```sh
node server.js
# http://127.0.0.1:3000
```

### Docker

Dengan Docker kamu tidak butuh Node.js di host:

```sh
docker compose up -d
# http://127.0.0.1:3000
```

### Android (Termux)

Pasang Termux, lalu:

```sh
pkg update && pkg install nodejs unzip
unzip autofollow-studio-local.zip
cd autofollow-studio-local
termux-wake-lock
node server.js
# http://127.0.0.1:3000
```

Biarkan Termux terbuka selama worker jalan. Jalankan termux-wake-lock dulu agar Android tidak membekukannya.

## Ambil cookies kamu

Login di pr.social dan instagram.com di browser. Pasang ekstensi ekspor cookies (misalnya Cookie-Editor), buka situsnya, ekspor cookies sebagai JSON, lalu tempel di sini. Kamu juga bisa menempel teks header Cookie mentah. Cookies PR.Social butuh “token”; Instagram butuh sessionid, ds_user_id, dan csrftoken.

## Masuk

Tempel cookies PR.Social di halaman masuk. Program memeriksanya hanya ke PR.Social dan menyimpannya lokal di data/config.json. Untuk mengganti akun PR.Social nanti, ganti cookies di halaman Cookies.

## Jalankan worker

Tambahkan cookies Instagram, nyalakan Auto, lalu tekan Mulai Auto-Pilot. Worker mengambil satu tugas, follow, menunggu jeda acak, mengonfirmasi ke PR.Social, lalu lanjut ke tugas berikutnya. Hentikan kapan saja dengan Hentikan worker.

## Pengaturan dengan bahasa sederhana

Kecepatan jeda adalah jeda antar aksi — Normal direkomendasikan. Batas Aksi / Siklus adalah jumlah follow sukses tiap platform sebelum istirahat. Istirahat Otomatis adalah durasi istirahat itu; sesudahnya worker lanjut sendiri. “Auto-Start lagi setelah cooldown selesai” melakukan hal yang sama per platform. Jika gagal: Hentikan membiarkan worker mati; Mulai lagi mencoba ulang sampai jumlah yang kamu pilih.

## Dompet dan penarikan

Halaman Dompet menampilkan saldo PR.Social, metode penarikan beserta minimumnya, alamat tersimpan, dan riwayat. Untuk menarik, isi nominal, pilih metode, periksa alamat dua kali, lalu konfirmasi. PR.Social mungkin menahan penarikan baru beberapa saat sebelum dicairkan.

## Tetap aman

Cookies seperti kata sandimu: jangan pernah membagikannya, dan jangan menempelnya ke situs yang tidak kamu percaya. Program ini secara bawaan hanya mendengarkan 127.0.0.1, jadi hanya komputermu yang bisa membukanya. Bila kamu menjalankannya di server sendiri dengan HOST=0.0.0.0, lindungi dengan firewall atau reverse proxy — siapa pun yang bisa membuka halaman bisa memakai cookies kamu. Pakai jeda dan istirahat yang wajar untuk melindungi akun Instagram kamu.

## Masalah umum

“Cookies kedaluwarsa”: login ulang di situsnya lalu tempel cookies terbaru. “Tidak ada tugas”: PR.Social kadang menjeda tugas atau membatasinya per jam — worker menunggu dan mencoba lagi sendiri. “Instagram membatasi”: istirahatkan akun beberapa jam dan pakai jeda lebih lambat. “Follow sedang diperiksa”: PR.Social sedang memeriksa daftar follow kamu; worker menunggu 5 menit lalu lanjut otomatis.

## Bahasa

Tampilan mengikuti bahasa browser kamu secara otomatis. Kamu juga bisa memilih bahasa manual di bagian atas halaman; pilihanmu diingat di komputer ini.

## Pembaruan

Unduh versi baru, ekstrak menimpa folder lama dan pertahankan folder data/ — cookies dan pengaturanmu tetap ada.
