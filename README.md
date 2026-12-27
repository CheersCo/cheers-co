# Cheers.Co

**Simulator jaringan desktop untuk Arch Linux dan Windows** · Pratinjau 0.1.0 · [English guide](ENGLISH.md)

Bangun jaringan virtual, putuskan satu kabel, lalu lihat di mana paket berhenti. Cheers.Co menyediakan 11 latihan yang bisa dikerjakan tanpa internet. Perangkat dan lalu lintas lab berjalan di simulasi sehingga kamu bisa bereksperimen tanpa mengubah jaringan komputer.

| Platform | Unduhan | Panduan |
| --- | --- | --- |
| Arch Linux x86_64 | [**cheers-co-0.1.0-1-x86_64.pkg.tar.zst** · 1,07 MB](https://github.com/CheersCo/cheers-co/releases/download/v0.1.0/cheers-co-0.1.0-1-x86_64.pkg.tar.zst) | [Pasang lewat pacman](#instalasi-arch-linux) |
| Windows x64 | [**CheersCo-Setup.exe** · 45 MB](https://github.com/CheersCo/cheers-co/releases/download/v0.1.0/CheersCo-Setup.exe) | [Pasang lewat installer](#instalasi-windows) |

[Latihan pertama](#latihan-pertama) · [Catatan rilis](https://github.com/CheersCo/cheers-co/releases/tag/v0.1.0) · [Laporkan masalah](https://github.com/CheersCo/cheers-co/issues/new/choose)

> [!IMPORTANT]
> Versi pratinjau ini belum diuji langsung di Windows. Simpan salinan proyek penting sebelum mencoba versi baru.

![Lab dua LAN dengan dua router, dua switch, dua PC dan dua server di ruang kerja Cheers.Co](images/workspace.png)

## Spesifikasi

| Komponen | Panduan untuk versi 0.1.0 |
| --- | --- |
| Sistem operasi | Arch Linux x86_64 dengan desktop grafis, atau Windows 10/11 x64. |
| Memori | RAM 4 GB sebagai titik awal untuk mencoba lab kecil. Batas minimum belum diukur. |
| Penyimpanan | Linux membutuhkan sekitar 3,1 MB untuk aplikasi, di luar dependensi Qt. Di Windows, siapkan 250 MB ruang kosong untuk unduhan dan pemasangan. Aplikasi terpasang sekitar 111 MB. Sediakan ruang tambahan untuk proyek. |
| Layar | Disarankan 1366 × 768 atau lebih tinggi. Ukuran minimum jendela 820 × 540. |
| Internet | Installer Windows menyertakan runtime. Di Arch, pacman mengunduh dependensi yang belum terpasang. Latihan berjalan offline. |

Angka RAM dan ruang kosong adalah rekomendasi awal. Gambar di panduan ini berasal dari aplikasi desktop yang dijalankan di Linux.

## Instalasi Arch Linux

Gunakan paket ini pada **Arch Linux x86_64**. Cek arsitektur dengan `uname -m`. Paket ini dibuat untuk pacman. Ubuntu, Debian, Fedora dan ARM belum punya paket rilis.

### 1. Unduh paket

[Unduh cheers-co-0.1.0-1-x86_64.pkg.tar.zst](https://github.com/CheersCo/cheers-co/releases/download/v0.1.0/cheers-co-0.1.0-1-x86_64.pkg.tar.zst) lalu buka terminal di folder unduhan. Paket ini belum ditandatangani. Biarkan berkas dalam format `.pkg.tar.zst`. Kalau kamu menyimpannya di folder Downloads, jalankan

```bash
cd ~/Downloads
```

<details>
<summary>Verifikasi unduhan Linux (opsional)</summary>

Untuk mencocokkan isi berkas dengan rilis, jalankan

```bash
sha256sum cheers-co-0.1.0-1-x86_64.pkg.tar.zst
```

Hasil yang diharapkan adalah `c1e41097b0ad639be8f4925065eb6a6504886e0803bcd50370c07f1803a9896f`. Jika berbeda, hentikan pemasangan dan unduh ulang.

</details>

### 2. Pasang dengan pacman

```bash
sudo pacman -U ./cheers-co-0.1.0-1-x86_64.pkg.tar.zst
```

Periksa daftar paket dan total ukuran unduhan, lalu konfirmasi. Pacman akan memasang Qt 6.12 atau lebih baru (`qt6-base`, `qt6-declarative`, `qt6-svg`) jika diperlukan. Kamu tidak perlu memasang Rust atau mengompilasi aplikasi.

### 3. Buka aplikasi

Cari **Cheers.Co** di menu aplikasi atau jalankan perintah ini sebagai pengguna biasa dari sesi desktop.

```bash
cheers-co
```

Tekan **F4** dan pilih **Connect** untuk [mencoba lab pertama](#latihan-pertama). Jika pernah memasang versi lokal dengan perintah `cheers`, gunakan `/usr/bin/cheers-co` untuk membuka versi dari paket ini.

### Jika ada kendala

- **Dependensi Qt tidak ditemukan** — Periksa koneksi dan mirror Arch. Jika sistem tertinggal, lakukan pembaruan sistem penuh dengan `sudo pacman -Syu` saat siap, lalu ulangi langkah 2.
- **Menu belum menampilkan aplikasi** — Jalankan `pacman -Q cheers-co` untuk memeriksa versi yang terpasang. Buka langsung dengan `/usr/bin/cheers-co`.
- **Jendela kosong atau masalah grafis** — Coba `QT_QUICK_BACKEND=software cheers-co` dari terminal desktop.
- **Uji simulasi tanpa GUI** — Jalankan `cheers-co --demo` untuk menguji koneksi dua LAN virtual.

### Update dan uninstall di Arch

Simpan proyek `.chr` dan tutup aplikasi. Untuk memperbarui, unduh paket baru dari [Releases](https://github.com/CheersCo/cheers-co/releases) dan ulangi `sudo pacman -U` dengan nama berkas baru. Paket lokal ini tidak diperbarui otomatis lewat repositori Arch.

Untuk menghapus paket aplikasi, jalankan

```bash
sudo pacman -R cheers-co
```

Proyek yang kamu simpan di folder pribadi tetap ada.

## Instalasi Windows

1. Buka [rilis 0.1.0](https://github.com/CheersCo/cheers-co/releases/tag/v0.1.0). Kamu bisa mengunduh installer tanpa akun GitHub.
2. Di bagian **Assets**, unduh **CheersCo-Setup.exe** saja. Arsip **Source code** otomatis dari GitHub tidak berisi aplikasi.
3. Buka installer. Periksa lokasi pemasangan, lalu pilih **OK**. Installer memasang aplikasi untuk akun Windows yang sedang digunakan.
4. Saat muncul **Installed. Open Cheers.Co now?**, pilih **Yes**. Untuk membuka lagi, cari **Cheers.Co** di menu Start.
5. Tekan **F4**. Jika jendela **Practice and exams** muncul, kamu sudah bisa memilih latihan.

<details>
<summary>Periksa SHA-256 sebelum membuka installer</summary>

Buka PowerShell di folder unduhan dan jalankan

```powershell
(Get-FileHash -Algorithm SHA256 .\CheersCo-Setup.exe).Hash
```

Cocokkan hasilnya dengan nilai berikut. Huruf besar dan kecil setara.

```text
68033a9daf99134e5c1e532143aefef31a13afe43997253156527e4cbd363c6e
```

Jika nilainya berbeda, jangan jalankan berkas itu. Unduh ulang dari halaman rilis.

</details>

## Latihan pertama

Dalam latihan **Connect**, PC0 terputus dari jaringan. Tugasmu adalah menghubungkannya kembali supaya bisa menjangkau Server0.

1. Simpan proyek yang sedang dibuka. Tekan **F4** atau pilih **Help → Practice and exams**.
2. Biarkan **Exam mode** nonaktif, lalu pilih **Connect**.
3. Buka **Connections** di panel bawah dan pilih **Copper Straight-Through**.
4. Klik **PC0** dan pilih port **Fa0**. Klik **Switch0** dan pilih **Fa0/1**.
5. Pilih **Check my work**. Nilai **100** berarti koneksi aktif dan PC0 berhasil melakukan ping ke Server0.
6. Tekan **Ctrl + Shift + S** untuk menyimpan proyek sebagai berkas `.chr` di folder Documents. Tekan **Ctrl + O** untuk membukanya lagi.

![Pilihan latihan dengan Exam mode nonaktif dan Connect di urutan pertama](images/practice.png)

### Lanjutkan latihan

| Tujuan | Lab |
| --- | --- |
| Menghubungkan perangkat, memperoleh alamat IP, dan membuka situs virtual | Connect, DHCP, Wireless, Website |
| Memisahkan jaringan dan menangani loop antar-switch | VLAN, STP |
| Menghubungkan dua LAN dan mencoba pengalamatan ganda | Routing, OSPF, IPv6 |
| Menerjemahkan alamat dan membatasi lalu lintas | PAT, ACL |

Tekan **Ctrl + P** untuk mencoba ping atau traceroute. Buka **Simulation** dengan **F6** dan pilih event untuk melihat paket. **Replay** memutar rekaman lama. **Retry** mengirim ulang trafik dengan konfigurasi saat ini.

## Bantuan Windows

| Kendala | Langkah berikutnya |
| --- | --- |
| Tautan unduhan menampilkan 404 | Buka [daftar rilis](https://github.com/CheersCo/cheers-co/releases) dan pilih installer di bagian **Assets**. |
| Installer menampilkan *already exists* | Ikuti langkah pemasangan ulang di bawah. Installer tidak menimpa folder yang sudah ada. |
| *Could not complete setup* | Periksa ruang kosong dan akses tulis ke `%LOCALAPPDATA%\Programs`. Jika folder aplikasi sudah terbentuk, cek dulu apakah aplikasi bisa dibuka. |
| Pintasan Start tidak muncul | Tekan **Win + R**, masukkan `%LOCALAPPDATA%\Programs\CheersCo\CheersCo.exe`, lalu tekan **Enter**. |
| DLL hilang | Pastikan `CheersCo.exe` tetap bersama folder dan pustaka hasil instalasi. Pasang ulang dari installer resmi jika ada berkas yang hilang. |

### Memperbarui atau memasang ulang

Tutup aplikasi dan cadangkan berkas `.chr` di luar folder instalasi. Buka **Win + R** → `%LOCALAPPDATA%\Programs`. Ubah nama folder `CheersCo` menjadi `CheersCo-backup` atau nama lain yang belum digunakan, lalu jalankan installer. Pastikan proyek bisa dibuka sebelum menghapus salinan lama.

### Menghapus aplikasi

Versi ini belum menyertakan uninstaller otomatis. Setelah mencadangkan proyek dan menutup aplikasi, hapus hanya folder `%LOCALAPPDATA%\Programs\CheersCo`. Buka **Win + R** → `shell:programs` dan hapus pintasan **Cheers.Co** jika ada.

## Melaporkan masalah

[Buat laporan di GitHub Issues](https://github.com/CheersCo/cheers-co/issues/new/choose) dengan versi Cheers.Co dan sistem operasi, langkah untuk mengulang masalah, serta pesan kesalahan. Samarkan informasi pribadi pada tangkapan layar.
