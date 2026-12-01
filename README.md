# Weekly7

Dokumen ini menjelaskan konsep dasar Linux, SSH, HTTP/HTTPS, dan Docker dengan contoh.

## Daftar Isi

1. [Linux Kernel dan Distro](#a-perbedaan-linux-kernel-dan-distro)
2. [Linux FHS](#b-linux-fhs-filesystem-hierarchy-standard)
3. [Permission dan Owner](#c-sistem-permission-dan-owner-pada-linux)
4. [Bash, SH, dan Shell Lain](#d-perbedaan-bash-sh-dan-jenis-jenis-shell-lain)
5. [Enkripsi pada SSH](#e-prinsip-enkripsi-pada-ssh)
6. [HTTP dan HTTPS](#f-perbedaan-http-dan-https)
7. [OCI Compliance Standard](#g-docker-oci-compliance-standard)
8. [Container dan VM](#h-perbedaan-container-dan-vm)
9. [Image Layer](#i-definisi-dan-manfaat-image-layer-pada-docker)
10. [Docker Volume dan Network](#j-kegunaan-docker-volume-dan-network)
11. [Web Server dan Reverse Proxy](#k-web-server-dan-reverse-proxy)

---

## A. Perbedaan Linux Kernel dan Distro

### Linux Kernel

**Kernel** adalah inti dari sistem operasi. Tugasnya menjadi penghubung antara **perangkat keras** (CPU, RAM, disk, jaringan) dan **program** yang berjalan.

Tugas utama kernel:

- Mengatur penggunaan **CPU** (proses mana yang jalan lebih dulu).
- Mengatur **memori (RAM)**.
- Mengatur **perangkat** lewat driver (keyboard, disk, kartu jaringan).
- Mengatur **sistem file** dan **jaringan**.
- Menjaga **keamanan** dan pembagian hak akses.

Kernel Linux dibuat oleh **Linus Torvalds** pada tahun 1991 dan sampai sekarang dikembangkan banyak orang secara terbuka (open source).

> Kernel saja **tidak cukup** untuk dipakai sehari-hari. Tidak ada terminal, tidak ada aplikasi, dan tidak ada cara memasang program.

### Distro (Distribusi Linux)

**Distro** adalah paket lengkap yang berisi:

| Komponen                       | Contoh                     |
| ------------------------------ | -------------------------- |
| Kernel Linux                   | `linux 6.x`                |
| Perkakas dasar (GNU tools)     | `ls`, `cp`, `grep`, `bash` |
| Package manager                | `apt`, `dnf`, `pacman`     |
| Init/service manager           | `systemd`                  |
| Desktop environment (opsional) | GNOME, KDE, XFCE           |
| Aplikasi bawaan                | browser, editor teks       |
| Konfigurasi bawaan             | pengaturan awal sistem     |

### Perbandingan

| Aspek                 | Kernel                  | Distro                            |
| --------------------- | ----------------------- | --------------------------------- |
| Fungsi                | Inti pengelola hardware | Sistem operasi lengkap siap pakai |
| Bisa dipakai sendiri? | Tidak                   | Ya                                |
| Jumlah                | Satu (Linux)            | Ratusan                           |
| Contoh                | Linux 6.x               | Ubuntu, Debian, Fedora, Arch      |

### Analogi Sederhana

Kernel itu seperti **mesin mobil**. Distro itu seperti **mobil lengkap** (mesin, bodi, kursi, setir). Satu jenis mesin bisa dipakai di banyak model mobil.

### Contoh Distro Populer

- **Debian / Ubuntu** : memakai `apt`, cocok untuk pemula dan server.
- **Fedora / RHEL / Rocky Linux** : memakai `dnf`, banyak dipakai di perusahaan.
- **Arch Linux** : memakai `pacman`, untuk pengguna yang ingin mengatur sendiri.
- **Alpine Linux** : sangat kecil, populer untuk image Docker.

Cek kernel dan distro di terminal:

```bash
uname -r              # versi kernel
cat /etc/os-release   # info distro
```

---

## B. Linux FHS (Filesystem Hierarchy Standard)

**FHS** adalah aturan standar untuk **susunan folder** di Linux. Dengan standar ini, di distro apa pun kita tahu di mana mencari file konfigurasi, log, atau program.

Semua folder berawal dari satu akar yang disebut **root** (`/`).

### Daftar Direktori Penting

| Direktori        | Penjelasan                                   | Contoh Kegunaan                       |
| ---------------- | -------------------------------------------- | ------------------------------------- |
| `/`              | Akar dari seluruh sistem file                | Titik awal semua folder               |
| `/bin`           | Program dasar untuk semua pengguna           | `ls`, `cp`, `cat`                     |
| `/sbin`          | Program dasar untuk administrasi sistem      | `fdisk`, `reboot`                     |
| `/etc`           | **File konfigurasi** sistem                  | `/etc/ssh/sshd_config`, `/etc/passwd` |
| `/home`          | Folder pribadi pengguna biasa                | `/home/budi/Documents`                |
| `/root`          | Folder pribadi user **root**                 | Skrip admin                           |
| `/var`           | Data yang **sering berubah**                 | Log di `/var/log`, web di `/var/www`  |
| `/tmp`           | File sementara (sering terhapus saat reboot) | File cache sementara                  |
| `/usr`           | Program dan pustaka aplikasi pengguna        | `/usr/bin/python3`, `/usr/share`      |
| `/opt`           | Aplikasi tambahan dari pihak ketiga          | `/opt/google/chrome`                  |
| `/dev`           | File yang mewakili perangkat                 | `/dev/sda`, `/dev/null`               |
| `/proc`          | Info proses dan kernel (virtual)             | `/proc/cpuinfo`, `/proc/meminfo`      |
| `/sys`           | Info perangkat keras dan driver (virtual)    | `/sys/class/net`                      |
| `/boot`          | File untuk proses booting                    | Kernel `vmlinuz`, GRUB                |
| `/lib`, `/lib64` | Pustaka (library) yang dibutuhkan program    | `libc.so`                             |
| `/mnt`           | Tempat mount sementara secara manual         | Mount flashdisk manual                |
| `/media`         | Mount otomatis media removable               | Flashdisk, DVD                        |
| `/srv`           | Data layanan yang disediakan server          | Data FTP atau web                     |
| `/run`           | Data runtime sejak sistem menyala            | File PID, socket                      |

### Contoh Penggunaan

**Mengedit konfigurasi SSH** (ada di `/etc`):

```bash
sudo nano /etc/ssh/sshd_config
```

**Melihat log sistem** (ada di `/var/log`):

```bash
sudo tail -f /var/log/syslog
```

**Melihat info CPU** (ada di `/proc`):

```bash
cat /proc/cpuinfo
```

**Membuang output yang tidak diperlukan** (`/dev/null` adalah "tempat sampah"):

```bash
perintah_yang_berisik > /dev/null 2>&1
```

**Menaruh website** (umum di `/var/www`):

```bash
ls /var/www/html
```

### Catatan

- Linux **tidak memakai huruf drive** seperti `C:` atau `D:`. Semua disk digabung (di-_mount_) ke dalam satu pohon folder.
- Linux membedakan huruf besar dan kecil: `File.txt` berbeda dengan `file.txt`.

---

## C. Sistem Permission dan Owner pada Linux

Setiap file dan folder di Linux punya **pemilik (owner)** dan **hak akses (permission)**. Ini cara Linux menjaga agar tidak sembarang orang bisa membaca, mengubah, atau menjalankan file.

### Tiga Jenis Pemilik

| Kelompok | Singkatan | Arti                              |
| -------- | --------- | --------------------------------- |
| User     | `u`       | Pemilik file                      |
| Group    | `g`       | Kelompok yang terdaftar pada file |
| Others   | `o`       | Semua orang lain                  |

### Tiga Jenis Hak Akses

| Hak     | Simbol | Angka | Pada File                        | Pada Folder                                   |
| ------- | ------ | ----- | -------------------------------- | --------------------------------------------- |
| Read    | `r`    | 4     | Boleh membaca isi                | Boleh melihat daftar isi                      |
| Write   | `w`    | 2     | Boleh mengubah isi               | Boleh membuat atau menghapus file di dalamnya |
| Execute | `x`    | 1     | Boleh dijalankan sebagai program | Boleh masuk (`cd`) ke folder                  |

### Cara Membaca Hasil `ls -l`

```bash
ls -l laporan.txt
```

```text
-rw-r--r-- 1 budi staff 1200 Jan 10 09:00 laporan.txt
```

Bagian `-rw-r--r--` dibaca seperti ini:

```text
-    rw-    r--    r--
│    │      │      │
│    │      │      └── Others : hanya baca (r--)
│    │      └───────── Group  : hanya baca (r--)
│    └──────────────── User   : baca dan tulis (rw-)
└───────────────────── Tipe   : - = file, d = folder, l = link
```

Pemilik file adalah `budi` dan grupnya `staff`.

### Mengubah Permission dengan `chmod`

**Cara angka (numerik)**. Jumlahkan nilainya: r=4, w=2, x=1.

| Angka | Arti      | Simbol |
| ----- | --------- | ------ |
| 7     | 4+2+1     | `rwx`  |
| 6     | 4+2       | `rw-`  |
| 5     | 4+1       | `r-x`  |
| 4     | 4         | `r--`  |
| 0     | tidak ada | `---`  |

```bash
chmod 755 skrip.sh    # user: rwx, group: r-x, others: r-x
chmod 644 laporan.txt # user: rw-, group: r--, others: r--
chmod 600 rahasia.txt # hanya pemilik yang bisa baca dan tulis
```

**Cara simbol**:

```bash
chmod u+x skrip.sh     # tambah hak execute untuk user
chmod g-w data.txt     # cabut hak write dari group
chmod o-rwx rahasia    # cabut semua hak dari others
chmod a+r info.txt     # beri hak baca untuk semua (a = all)
```

### Mengubah Owner dengan `chown` dan `chgrp`

```bash
sudo chown andi file.txt            # ganti pemilik jadi andi
sudo chown andi:developer file.txt  # ganti pemilik dan grup sekaligus
sudo chgrp developer file.txt       # ganti grup saja
sudo chown -R www-data:www-data /var/www/html   # untuk seluruh isi folder (rekursif)
```

### Contoh Kasus

**Membuat skrip bisa dijalankan:**

```bash
echo 'echo "Halo"' > halo.sh
./halo.sh              # gagal: Permission denied
chmod +x halo.sh
./halo.sh              # berhasil: Halo
```

**Mengamankan kunci SSH** (SSH menolak kunci yang terlalu terbuka):

```bash
chmod 600 ~/.ssh/id_ed25519
```

### Permission Khusus

| Nama       | Angka | Fungsi                                           | Contoh            |
| ---------- | ----- | ------------------------------------------------ | ----------------- |
| SUID       | 4000  | Program dijalankan dengan hak pemiliknya         | `/usr/bin/passwd` |
| SGID       | 2000  | File baru di folder mewarisi grup folder         | Folder kerja tim  |
| Sticky bit | 1000  | Hanya pemilik file yang boleh menghapus file-nya | `/tmp`            |

```bash
chmod 1777 /tmp/folder_bersama   # sticky bit
```

### umask

`umask` menentukan permission **default** untuk file baru. Dengan `umask 022`, file baru berizin `644` dan folder baru `755`.

### Root dan sudo

- **root** adalah superuser yang bisa melakukan apa saja (UID 0).
- **sudo** memberi hak root sementara untuk satu perintah: `sudo apt update`.

---

## D. Perbedaan Bash, SH, dan Jenis-Jenis Shell Lain

**Shell** adalah program yang menerima perintah yang kita ketik, lalu meminta kernel menjalankannya. Shell juga bisa menjalankan **skrip** (kumpulan perintah dalam file).

### Jenis-Jenis Shell

| Shell        | Nama Lengkap               | Ciri Utama                                                                      |
| ------------ | -------------------------- | ------------------------------------------------------------------------------- |
| **sh**       | Bourne Shell               | Shell klasik dan standar **POSIX**. Sederhana, sangat portabel.                 |
| **bash**     | Bourne Again Shell         | Pengembangan dari sh. Fitur banyak, default di banyak distro.                   |
| **dash**     | Debian Almquist Shell      | Sangat ringan dan cepat. Di Ubuntu/Debian, `/bin/sh` biasanya mengarah ke dash. |
| **zsh**      | Z Shell                    | Autocomplete pintar, tema, plugin (Oh My Zsh). Default di macOS.                |
| **fish**     | Friendly Interactive Shell | Ramah pemula, saran otomatis, sintaks berbeda dari sh.                          |
| **ksh**      | Korn Shell                 | Gabungan fitur sh dan csh, umum di Unix lama.                                   |
| **csh/tcsh** | C Shell                    | Sintaks mirip bahasa C. Jarang dipakai untuk skrip.                             |

### Perbedaan Bash dan SH

| Aspek                  | sh                | bash                      |
| ---------------------- | ----------------- | ------------------------- |
| Standar                | POSIX, minimal    | POSIX plus fitur tambahan |
| Array                  | Tidak ada         | Ada                       |
| `[[ ... ]]`            | Tidak ada         | Ada                       |
| History dan edit baris | Terbatas          | Lengkap                   |
| Kecepatan skrip        | Cepat (jika dash) | Sedikit lebih berat       |
| Portabilitas           | Sangat tinggi     | Perlu bash terpasang      |

Fitur yang hanya ada di bash disebut **bashism**.

### Contoh Bashism

Skrip ini jalan di **bash** tetapi gagal di **sh/dash**:

```bash
#!/bin/bash
buah=("apel" "jeruk" "mangga")   # array (bashism)
echo "${buah[1]}"                # jeruk

if [[ $nama == "budi" ]]; then   # [[ ]] (bashism)
  echo "Halo Budi"
fi
```

Versi yang aman untuk **sh**:

```sh
#!/bin/sh
if [ "$nama" = "budi" ]; then
  echo "Halo Budi"
fi
```

### Shebang

Baris pertama skrip menentukan shell yang dipakai:

```bash
#!/bin/bash     # dijalankan dengan bash
#!/bin/sh       # dijalankan dengan sh
#!/usr/bin/env python3
```

### Cek dan Ganti Shell

```bash
echo $SHELL            # shell login saat ini
cat /etc/shells        # daftar shell yang tersedia
chsh -s /bin/zsh       # ganti shell default
```

### Kapan Memakai Apa?

- **Pakai bash**: pekerjaan sehari-hari dan skrip umum di Linux.
- **Pakai sh**: skrip yang harus jalan di mana saja (misalnya di container Alpine yang hanya punya `sh`).
- **Pakai zsh/fish**: kenyamanan saat mengetik interaktif.

---

## E. Prinsip Enkripsi pada SSH

**SSH (Secure Shell)** dipakai untuk mengakses komputer lain lewat jaringan secara **aman**. Semua data (password, perintah, hasil) dienkripsi sehingga tidak bisa dibaca penyadap.

SSH memakai gabungan dua jenis enkripsi.

### Dua Jenis Enkripsi

| Jenis         | Cara Kerja                                      | Kelebihan                   | Kekurangan                        | Dipakai Untuk                    |
| ------------- | ----------------------------------------------- | --------------------------- | --------------------------------- | -------------------------------- |
| **Simetris**  | Satu kunci yang sama untuk mengunci dan membuka | Sangat cepat                | Kunci harus dibagikan dengan aman | Mengenkripsi data sesi           |
| **Asimetris** | Sepasang kunci: **publik** dan **privat**       | Aman untuk bertukar rahasia | Lebih lambat                      | Autentikasi dan pertukaran kunci |

Analogi asimetris: **gembok (kunci publik)** boleh dibagikan ke siapa saja. Hanya pemilik **kunci pribadi (privat)** yang bisa membukanya.

### Langkah Kerja Koneksi SSH

```text
Client                                         Server
  │                                               │
  │ 1. Negosiasi versi dan algoritma ───────────► │
  │ ◄───────── 2. Server kirim host key ───────── │
  │ 3. Pertukaran kunci (Diffie-Hellman) ◄──────► │
  │    → kedua pihak punya session key yang sama  │
  │ ═══════ 4. Mulai terenkripsi (simetris) ═════ │
  │ 5. Autentikasi user (password / key) ───────► │
  │ ◄══════════ 6. Sesi shell aman ═════════════► │
```

**Penjelasan tiap langkah:**

1. **Negosiasi**: client dan server sepakat memakai algoritma yang sama.
2. **Verifikasi server**: server mengirim _host key_ (kunci publik server). Client mengecek apakah server ini benar-benar server yang dituju. Fingerprint-nya disimpan di `~/.ssh/known_hosts`. Ini mencegah serangan penyamaran (_man-in-the-middle_).
3. **Pertukaran kunci** (misalnya Diffie-Hellman atau Curve25519): client dan server menghasilkan **session key** yang sama **tanpa mengirimkannya** lewat jaringan.
4. **Enkripsi simetris** dimulai dengan session key tadi (misalnya AES atau ChaCha20). Setiap paket juga diberi tanda pengaman (**MAC**) agar ketahuan jika data diubah di tengah jalan.
5. **Autentikasi pengguna**: login dengan password atau dengan **kunci publik**.
6. **Sesi** berjalan dan semua lalu lintas terlindungi.

### Autentikasi dengan Kunci Publik

Cara ini lebih aman daripada password.

```bash
ssh-keygen -t ed25519 -C "budi@laptop"      # membuat pasangan kunci
ssh-copy-id budi@192.168.1.10               # kirim kunci publik ke server
ssh budi@192.168.1.10                       # login tanpa password
```

- **Kunci privat** (`~/.ssh/id_ed25519`) tetap di komputer kita dan **tidak boleh dibagikan**.
- **Kunci publik** (`~/.ssh/id_ed25519.pub`) ditaruh di server pada file `~/.ssh/authorized_keys`.
- Saat login, server memberi tantangan. Client membuktikan memiliki kunci privat dengan menandatangani tantangan itu. **Kunci privat tidak pernah dikirim.**

### Ringkasan

| Tahap                  | Teknik                        |
| ---------------------- | ----------------------------- |
| Cek identitas server   | Host key (asimetris)          |
| Menyepakati kunci sesi | Key exchange (Diffie-Hellman) |
| Mengenkripsi data      | Simetris (AES / ChaCha20)     |
| Menjaga keaslian data  | MAC / HMAC                    |
| Login pengguna         | Password atau kunci publik    |

---

## F. Perbedaan HTTP dan HTTPS

**HTTP (HyperText Transfer Protocol)** adalah aturan komunikasi antara browser dan web server. **HTTPS** adalah HTTP yang dibungkus enkripsi **TLS** (dulu SSL).

### Perbandingan

| Aspek                       | HTTP                    | HTTPS                                           |
| --------------------------- | ----------------------- | ----------------------------------------------- |
| Enkripsi                    | Tidak ada (teks biasa)  | Ada (TLS)                                       |
| Port default                | **80**                  | **443**                                         |
| Awalan URL                  | `http://`               | `https://`                                      |
| Sertifikat                  | Tidak perlu             | Perlu sertifikat digital                        |
| Keamanan data               | Bisa disadap dan diubah | Terlindungi                                     |
| Verifikasi identitas server | Tidak ada               | Ada lewat sertifikat                            |
| Tanda di browser            | "Not secure"            | Ikon gembok                                     |
| Kecepatan                   | Sedikit lebih ringan    | Sedikit lebih berat, tetapi hampir tidak terasa |

### Masalah HTTP

Data dikirim sebagai teks biasa. Orang di jaringan yang sama (misalnya Wi-Fi publik) bisa membaca password yang kita kirim.

```text
POST /login HTTP/1.1
Host: contoh.com

username=budi&password=rahasia123     ← bisa terbaca penyadap
```

Pada HTTPS, isi yang sama terlihat penyadap sebagai data acak seperti `a8F3k9...`.

### Tiga Perlindungan HTTPS

1. **Kerahasiaan** : data dienkripsi.
2. **Integritas** : data tidak bisa diubah diam-diam.
3. **Autentikasi** : memastikan kita benar-benar terhubung ke server yang asli.

### Cara Kerja Singkat TLS Handshake

1. Browser menghubungi server dan mengirim daftar enkripsi yang didukung.
2. Server mengirim **sertifikat digital** yang ditandatangani oleh **CA** (Certificate Authority) terpercaya.
3. Browser memeriksa sertifikat (masih berlaku, nama domain cocok, ditandatangani CA terpercaya).
4. Browser dan server menyepakati **kunci sesi**.
5. Data dikirim dengan enkripsi simetris memakai kunci sesi itu.

### Contoh Praktik

Mengecek sertifikat sebuah situs:

```bash
curl -vI https://example.com 2>&1 | grep -i "SSL\|subject\|expire"
```

Mendapat sertifikat gratis dengan Let's Encrypt:

```bash
sudo certbot --nginx -d contoh.com
```

> Saat ini hampir semua situs sebaiknya memakai HTTPS, terutama jika ada login, formulir, atau pembayaran.

---

## G. Docker OCI Compliance Standard

### Apa Itu OCI?

**OCI (Open Container Initiative)** adalah proyek di bawah Linux Foundation yang membuat **standar terbuka** untuk container. Docker dan perusahaan lain (Red Hat, Google, Microsoft, dan lainnya) ikut mendirikannya pada 2015.

**Tujuan:** agar container tidak terkunci pada satu produk. Image yang dibuat dengan satu alat bisa dijalankan oleh alat lain yang mengikuti standar yang sama.

### Tiga Spesifikasi OCI

| Spesifikasi           | Mengatur                   | Penjelasan                                                                                  |
| --------------------- | -------------------------- | ------------------------------------------------------------------------------------------- |
| **Runtime Spec**      | Cara menjalankan container | Format konfigurasi (`config.json`) dan siklus hidup container (create, start, stop, delete) |
| **Image Spec**        | Format image               | Struktur image: manifest, config, dan layer                                                 |
| **Distribution Spec** | Cara berbagi image         | API untuk mengunggah dan mengunduh image dari registry                                      |

### Komponen yang Terkait

```text
Docker CLI  →  Docker Engine (dockerd)  →  containerd  →  runc
 (perintah)       (pengelola)             (runtime tingkat tinggi)  (runtime OCI)
```

- **runc** adalah implementasi acuan (_reference implementation_) dari OCI Runtime Spec. Inilah yang benar-benar membuat container.
- **containerd** mengelola image dan siklus hidup container, lalu memanggil runc.

### Arti "OCI Compliant"

Sebuah alat disebut **OCI compliant** jika mengikuti spesifikasi OCI. Hasilnya:

- Image yang dibuat dengan **Docker** bisa dijalankan dengan **Podman**, **containerd**, atau **CRI-O**.
- Image bisa disimpan di registry mana pun yang mendukung OCI (Docker Hub, GitHub Container Registry, Harbor).
- Kubernetes bisa menjalankan container dari berbagai runtime.

### Contoh

Image dibuat dengan Docker:

```bash
docker build -t myapp:1.0 .
```

Lalu dijalankan dengan Podman, tanpa perubahan:

```bash
podman run myapp:1.0
```

Struktur sebuah image OCI:

```text
image/
├── oci-layout        # penanda format OCI
├── index.json        # daftar manifest
└── blobs/sha256/     # layer dan config disimpan berdasarkan hash
```

### Manfaat

- **Portabel**: berpindah alat tanpa membangun ulang.
- **Tidak terkunci vendor**.
- **Ekosistem luas**: banyak alat saling kompatibel.
- **Stabil**: standar jelas bagi pengembang alat.

---

## H. Perbedaan Container dan VM

### Pengertian

- **VM (Virtual Machine)**: komputer virtual lengkap. Setiap VM punya **sistem operasi sendiri (guest OS)** dan berjalan di atas **hypervisor**.
- **Container**: proses yang dibungkus dan diisolasi, tetapi **berbagi kernel** dengan sistem operasi tuan rumah (host).

### Gambaran Arsitektur

```text
   MESIN VIRTUAL (VM)                       CONTAINER
┌────────┐ ┌────────┐ ┌────────┐      ┌────────┐ ┌────────┐ ┌────────┐
│ App A  │ │ App B  │ │ App C  │      │ App A  │ │ App B  │ │ App C  │
│ Libs   │ │ Libs   │ │ Libs   │      │ Libs   │ │ Libs   │ │ Libs   │
│Guest OS│ │Guest OS│ │Guest OS│      └────────┘ └────────┘ └────────┘
└────────┘ └────────┘ └────────┘      ┌──────────────────────────────┐
┌──────────────────────────────┐      │  Container Runtime (Docker)  │
│         Hypervisor           │      ├──────────────────────────────┤
├──────────────────────────────┤      │   Host OS (kernel dipakai    │
│      Hardware / Host OS      │      │   bersama)                   │
└──────────────────────────────┘      ├──────────────────────────────┤
                                      │          Hardware            │
                                      └──────────────────────────────┘
```

### Tabel Perbandingan

| Aspek                 | Container                          | VM                                    |
| --------------------- | ---------------------------------- | ------------------------------------- |
| Kernel                | **Berbagi** dengan host            | **Punya sendiri** per VM              |
| Ukuran                | Kecil (MB)                         | Besar (GB)                            |
| Waktu start           | Detik atau kurang                  | Menit                                 |
| Pemakaian sumber daya | Hemat                              | Boros                                 |
| Isolasi               | Tingkat proses (lebih ringan)      | Tingkat hardware virtual (lebih kuat) |
| Jumlah per server     | Banyak (puluhan sampai ratusan)    | Lebih sedikit                         |
| Portabilitas          | Sangat tinggi                      | Sedang                                |
| OS yang berbeda       | Harus kernel yang sama dengan host | Bebas (Linux, Windows, dan lain-lain) |
| Alat                  | Docker, Podman                     | VirtualBox, VMware, KVM               |

### Bagaimana Container Terisolasi?

Container memakai fitur kernel Linux:

- **Namespaces**: membatasi apa yang bisa _dilihat_ (proses, jaringan, file).
- **cgroups**: membatasi apa yang bisa _dipakai_ (CPU, RAM).

### Contoh Penggunaan

**Container** cocok untuk:

- Menjalankan aplikasi web, API, dan microservice.
- Lingkungan pengembangan yang sama di semua laptop tim.
- Deploy cepat dan skala otomatis.

```bash
docker run -d -p 8080:80 nginx      # web server siap dalam beberapa detik
```

**VM** cocok untuk:

- Menjalankan OS berbeda (misalnya Windows di atas Linux).
- Isolasi ketat antar pelanggan atau sistem yang sensitif.
- Aplikasi lama yang butuh OS tertentu.

> Keduanya bisa digabung: container dijalankan **di dalam VM** (umum di cloud).

---

## I. Definisi dan Manfaat Image Layer pada Docker

### Definisi

**Docker image** adalah template read-only untuk membuat container. Image tersusun dari **layer (lapisan)** yang ditumpuk. Setiap instruksi di Dockerfile yang mengubah file sistem biasanya membuat satu layer baru.

### Contoh Dockerfile dan Layer-nya

```dockerfile
FROM ubuntu:24.04                      # Layer 1: sistem dasar
RUN apt-get update && apt-get install -y python3   # Layer 2: pasang Python
COPY app.py /app/app.py                # Layer 3: salin kode
CMD ["python3", "/app/app.py"]         # Metadata (perintah awal)
```

Susunannya:

```text
┌─────────────────────────────┐
│ Container Layer (read-write)│  ← lapisan tipis, dibuat saat container jalan
├─────────────────────────────┤
│ Layer 3: COPY app.py        │  ┐
├─────────────────────────────┤  │ Lapisan image
│ Layer 2: install python3    │  │ (read-only)
├─────────────────────────────┤  │
│ Layer 1: ubuntu:24.04       │  ┘
└─────────────────────────────┘
```

Melihat layer sebuah image:

```bash
docker history myapp:1.0
```

### Cara Kerja: Copy-on-Write

- Layer image bersifat **hanya baca**.
- Saat container berjalan, Docker menambahkan satu layer **bisa tulis** di paling atas.
- Jika container mengubah file dari layer bawah, file itu **disalin ke layer atas** lalu diubah di sana. Layer asli tidak berubah.
- Jika container dihapus, layer tulis ikut hilang. Karena itu data penting disimpan di **volume** (lihat bagian j).

### Manfaat Image Layer

| Manfaat                 | Penjelasan                                    | Contoh                                                                        |
| ----------------------- | --------------------------------------------- | ----------------------------------------------------------------------------- |
| **Hemat ruang**         | Layer yang sama dipakai bersama banyak image  | Lima image berbasis `ubuntu:24.04` hanya menyimpan layer Ubuntu **satu kali** |
| **Build cepat (cache)** | Layer yang tidak berubah dipakai ulang        | Jika hanya `app.py` berubah, hanya layer 3 yang dibuat ulang                  |
| **Unduh cepat**         | Hanya layer yang belum ada yang diunduh       | `docker pull` melewati layer yang sudah dimiliki                              |
| **Pembaruan efisien**   | Upload dan download hanya bagian yang berubah | Update kode kecil tidak mengirim seluruh image                                |
| **Mudah dilacak**       | Setiap perubahan tercatat per layer           | Bisa dilihat dengan `docker history`                                          |

### Tips Menulis Dockerfile yang Baik

**Urutan penting.** Taruh yang jarang berubah di atas, yang sering berubah di bawah agar cache efektif.

```dockerfile
FROM node:20-alpine
WORKDIR /app

COPY package*.json ./     # jarang berubah → di atas
RUN npm install           # layer ini bisa di-cache

COPY . .                  # kode sering berubah → di bawah
CMD ["node", "server.js"]
```

**Gabungkan perintah** supaya layer tidak terlalu banyak:

```dockerfile
# Kurang baik (3 layer)
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*

# Lebih baik (1 layer)
RUN apt-get update && apt-get install -y curl \
    && rm -rf /var/lib/apt/lists/*
```

> Menghapus file di layer berikutnya **tidak mengecilkan** image, karena file lama tetap ada di layer sebelumnya. Hapus dalam perintah `RUN` yang sama.

Gunakan **base image kecil** seperti `alpine` agar image ringan.

---

## J. Kegunaan Docker Volume dan Network

## Docker Volume

### Masalah yang Diselesaikan

Data di dalam container bersifat **sementara**. Jika container dihapus, datanya hilang. **Volume** menyimpan data di luar container sehingga tetap ada.

### Jenis Penyimpanan

| Jenis          | Penjelasan                                      | Cocok Untuk                           |
| -------------- | ----------------------------------------------- | ------------------------------------- |
| **Volume**     | Dikelola Docker (`/var/lib/docker/volumes/`)    | Data database, data aplikasi          |
| **Bind mount** | Menghubungkan folder tertentu di host           | Pengembangan (kode langsung terlihat) |
| **tmpfs**      | Disimpan di RAM, hilang saat container berhenti | Data sementara atau sensitif          |

### Kegunaan Volume

- **Data tetap ada** walau container dihapus atau dibuat ulang.
- **Berbagi data** antar beberapa container.
- **Backup dan migrasi** lebih mudah.
- **Performa baik** untuk operasi baca tulis.

### Contoh Volume

Membuat volume dan memakainya untuk database:

```bash
docker volume create data-mysql

docker run -d --name db \
  -e MYSQL_ROOT_PASSWORD=rahasia \
  -v data-mysql:/var/lib/mysql \
  mysql:8
```

Hapus container, lalu buat lagi. Data tetap aman:

```bash
docker rm -f db
docker run -d --name db2 \
  -e MYSQL_ROOT_PASSWORD=rahasia \
  -v data-mysql:/var/lib/mysql \
  mysql:8                          # data lama masih ada
```

Contoh bind mount untuk pengembangan:

```bash
docker run -d -p 8080:80 \
  -v $(pwd)/website:/usr/share/nginx/html \
  nginx
```

Perubahan file di folder `website` langsung terlihat di container.

Perintah volume lain:

```bash
docker volume ls               # daftar volume
docker volume inspect data-mysql
docker volume rm data-mysql    # hapus volume
```

## Docker Network

### Masalah yang Diselesaikan

Container perlu **saling berkomunikasi** (misalnya aplikasi dengan database) dan perlu **diisolasi** dari container lain.

### Jenis Network

| Driver      | Penjelasan                               | Contoh Kegunaan                      |
| ----------- | ---------------------------------------- | ------------------------------------ |
| **bridge**  | Jaringan privat di host (default)        | Aplikasi dan database di satu server |
| **host**    | Container memakai jaringan host langsung | Butuh performa jaringan maksimal     |
| **none**    | Tanpa jaringan                           | Proses yang harus terisolasi total   |
| **overlay** | Menghubungkan container di banyak host   | Docker Swarm / cluster               |

### Kegunaan Network

- **Komunikasi antar container memakai nama** (DNS bawaan). Tidak perlu mengingat IP.
- **Isolasi**: container di network berbeda tidak bisa saling akses.
- **Keamanan**: database tidak perlu dibuka ke luar, cukup bisa diakses aplikasi.

### Contoh Network

```bash
# 1. Buat network
docker network create jaringan-app

# 2. Jalankan database di network tersebut (tanpa membuka port ke luar)
docker run -d --name db --network jaringan-app \
  -e MYSQL_ROOT_PASSWORD=rahasia mysql:8

# 3. Jalankan aplikasi di network yang sama
docker run -d --name web --network jaringan-app \
  -e DB_HOST=db -p 8080:80 myapp:1.0
```

Aplikasi `web` mengakses database cukup dengan alamat `db` (nama container). Dari luar server, database tidak bisa diakses.

Perintah lain:

```bash
docker network ls
docker network inspect jaringan-app
docker network rm jaringan-app
```

## Contoh Gabungan dengan Docker Compose

```yaml
services:
  web:
    image: myapp:1.0
    ports:
      - "8080:80"
    environment:
      DB_HOST: db
    networks:
      - jaringan-app
    depends_on:
      - db

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: rahasia
    volumes:
      - data-mysql:/var/lib/mysql
    networks:
      - jaringan-app

volumes:
  data-mysql:

networks:
  jaringan-app:
```

Jalankan dengan:

```bash
docker compose up -d
```

---

## K. Web Server dan Reverse Proxy

### Web Server

**Web server** adalah program yang menerima permintaan **HTTP/HTTPS** dari browser lalu mengirim balik halaman atau data.

**Tugas utama:**

- Menyajikan **file statis** (HTML, CSS, JavaScript, gambar).
- Meneruskan permintaan ke **aplikasi dinamis** (PHP, Python, Node.js).
- Mengelola **HTTPS**, log akses, dan pengaturan **virtual host** (banyak situs di satu server).

**Contoh web server:** Nginx, Apache HTTP Server, Caddy, LiteSpeed.

**Contoh konfigurasi Nginx sederhana** (menyajikan situs statis):

```nginx
server {
    listen 80;
    server_name contoh.com;

    root /var/www/contoh;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Reverse Proxy

**Reverse proxy** adalah server yang berada **di depan** satu atau banyak server aplikasi. Pengunjung hanya berhubungan dengan reverse proxy, lalu reverse proxy meneruskan permintaan ke server di belakangnya (_backend_).

```text
                         ┌──────────────┐
                      ┌─►│ App Server 1 │ :3000
Browser ──► Reverse ──┤  └──────────────┘
           Proxy      │  ┌──────────────┐
          (Nginx)     └─►│ App Server 2 │ :3001
                         └──────────────┘
```

> **Forward proxy** melindungi sisi **client** (misalnya proxy kantor). **Reverse proxy** melindungi sisi **server**. Itu sebabnya disebut "reverse".

### Tujuan dan Manfaat Reverse Proxy

| Tujuan                  | Penjelasan                                                                       |
| ----------------------- | -------------------------------------------------------------------------------- |
| **Satu pintu masuk**    | Banyak aplikasi bisa memakai satu domain dan port 80/443                         |
| **SSL/TLS termination** | HTTPS diurus di proxy, aplikasi di belakang cukup HTTP                           |
| **Load balancing**      | Membagi beban ke beberapa server agar tidak ada yang kewalahan                   |
| **Keamanan**            | Menyembunyikan IP dan detail server asli, bisa menambah firewall atau rate limit |
| **Caching**             | Menyimpan respons yang sering diminta agar lebih cepat                           |
| **Kompresi**            | Memperkecil data dengan gzip atau brotli                                         |
| **Mudah dikelola**      | Aplikasi bisa dipindah atau ditambah tanpa mengubah alamat publik                |

### Contoh Reverse Proxy dengan Nginx

Satu domain, dua aplikasi:

```nginx
server {
    listen 80;
    server_name contoh.com;

    # Permintaan /api diteruskan ke aplikasi backend di port 3000
    location /api/ {
        proxy_pass http://127.0.0.1:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Permintaan lain diteruskan ke frontend di port 4000
    location / {
        proxy_pass http://127.0.0.1:4000/;
    }
}
```

### Contoh Load Balancing

```nginx
upstream aplikasi {
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000;
}

server {
    listen 80;
    location / {
        proxy_pass http://aplikasi;
    }
}
```

Permintaan dibagi bergantian ke tiga server.

### Contoh Reverse Proxy dengan Docker

```bash
docker network create proxy-net

docker run -d --name app1 --network proxy-net myapp:1.0

docker run -d --name proxy --network proxy-net \
  -p 80:80 \
  -v $(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf:ro \
  nginx
```

Isi `nginx.conf`:

```nginx
server {
    listen 80;
    location / {
        proxy_pass http://app1:3000;   # memakai nama container
    }
}
```

### Perbandingan Singkat

| Aspek                    | Web Server                                  | Reverse Proxy                        |
| ------------------------ | ------------------------------------------- | ------------------------------------ |
| Fungsi utama             | Menyajikan konten atau menjalankan aplikasi | Meneruskan permintaan ke server lain |
| Memiliki konten sendiri? | Ya (file, halaman)                          | Biasanya tidak                       |
| Contoh                   | Nginx, Apache                               | Nginx, HAProxy, Traefik, Caddy       |

> Satu perangkat lunak seperti **Nginx** bisa berperan sebagai **web server** sekaligus **reverse proxy**.

---

## Ringkasan Cepat

| Topik                        | Intinya                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------- |
| Kernel vs Distro             | Kernel = inti OS. Distro = kernel + aplikasi + alat lengkap                     |
| FHS                          | Aturan standar susunan folder Linux (`/etc`, `/var`, `/home`, dan lain-lain)    |
| Permission                   | `rwx` untuk user, group, others. Diatur dengan `chmod` dan `chown`              |
| Shell                        | sh (standar), bash (fitur lengkap), zsh/fish (nyaman dipakai)                   |
| SSH                          | Asimetris untuk tukar kunci dan login, simetris untuk data                      |
| HTTP vs HTTPS                | HTTPS = HTTP + TLS (terenkripsi, port 443)                                      |
| OCI                          | Standar terbuka: runtime, image, distribution                                   |
| Container vs VM              | Container berbagi kernel (ringan). VM punya OS sendiri (terisolasi kuat)        |
| Image layer                  | Lapisan read-only, hemat ruang dan mempercepat build                            |
| Volume dan Network           | Volume = data awet. Network = komunikasi dan isolasi container                  |
| Web server dan reverse proxy | Web server menyajikan konten. Reverse proxy meneruskan dan mengatur lalu lintas |
