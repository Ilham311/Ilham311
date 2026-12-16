<div align="center">
<table>
<tr><td>

### Ilham

Menulis perangkat lunak dari Termux di Android. Satu perangkat, tanpa laptop. Fokus di batas antara sistem operasi dan aplikasi: modul root yang tidak boleh merusak HP, rendering yang harus lolos uji mata, pipeline media yang harus selesai tanpa kursi kerja.

**[nulis](https://github.com/Ilham311/nulis)** &middot; **[clipper-studio](https://github.com/Ilham311/clipper-studio)** &middot; **[KaiReborn](https://github.com/Ilham311/KaiReborn)**

[CV lengkap](https://ilham311.github.io/cv/) &middot; [Tulisan](https://ilham311.github.io) &middot; [Kontak](https://ilham311.github.io/kontak/)

</td></tr>
</table>
</div>

| | |
|---|---|
| **Sekarang** | Membangun dan memelihara tiga proyek aktif di Android: generator tulisan tangan, pemotong video vertikal, modul root non-destruktif. |
| **Bahasa** | Rust &middot; Go &middot; TypeScript &middot; Python &middot; Java &middot; Shell |
| **Bidang** | Android internals &middot; Magisk &middot; KernelSU &middot; Xposed &middot; Frida &middot; Canvas rendering &middot; ffmpeg &middot; MTProto |
| **Alat** | Termux di aarch64, CI lewat GitHub Actions, `rg`, editor terminal |
| **Sejak** | GitHub 2024 |

---

### Karya utama

### 01 &nbsp; [nulis](https://github.com/Ilham311/nulis)

Generator tulisan tangan yang berhenti terlihat sebagai font. Tiap huruf mendapat bentuk sendiri lewat warp medan noise; tinta dirender sebagai kerapatan yang meresap ke serat kertas; halaman ditutup lapisan kamera (rotasi, perspektif, noise sensor, vignette). Berjalan penuh di peramban, tanpa server.
`TypeScript` `React` `Vite` `Canvas` `56 tes` `6 preset kertas`

### 02 &nbsp; [clipper-studio](https://github.com/Ilham311/clipper-studio)

Pemotong video panjang jadi klip vertikal siap posting. Satu mesin, tiga permukaan: studio web, bot Telegram, CLI. Transkrip per kata dengan faster-whisper, diarisasi pembicara, pelacak wajah `SmoothedCameraman`, caption karaoke ASS, potong jeda mati, dan koreksi loudness ke -14 LUFS tanpa render ulang.
`Python` `FastAPI` `SQLite queue` `ffmpeg` `pyannote`

### 03 &nbsp; [KaiReborn](https://github.com/Ilham311/KaiReborn)

Pengganti modul `sensitive_props` yang tidak merusak. Tujuh aturan desain yang tertulis di README: jangan buat prop yang tidak ada, hapus sebelum tulis, baca balik setiap tulisan, tanpa remount, tanpa `rm` di `/data/system`, tiga boot gagal berarti mati sendiri, batch `resetprop`. Sertakan aplikasi audit yang hanya membaca.
`Shell` `Java` `Magisk` `KernelSU` `APatch`

---

### Kontribusi ke repo lain

Di bawah ini bukan proyek saya. Saya memelihara salinan atau menambal bagian yang tidak lagi jalan di target modern.

| Repo | Upstream | Yang saya kerjakan |
|---|---|---|
| [teledrive](https://github.com/Ilham311/teledrive) | herliansyah | Pengerjaan ulang Telegram MTProto sebagai object store: satu binary Go, dashboard web tanpa build, upload chunk resumable, streaming HTTP 206. |
| [Suppe](https://github.com/Ilham311/Suppe) | chaoscalm | Modul Xposed pinning bypass, tambahan target modern. |
| [COPG-VD](https://github.com/Ilham311/COPG-VD) | VD171 | Hook identitas perangkat global, penambalan untuk aplikasi sistem. |

---

### Tulisan terpilih

<ul>
<li><a href="https://ilham311.github.io/2026/12/16/mengapa-nulis-tidak-memakai-font.html">Mengapa nulis tidak memakai font</a> <span aria-hidden="true">·</span> enam penyebab generator tulisan tangan terlihat palsu, diurutkan menurut dampaknya.</li>
<li><a href="https://ilham311.github.io/2026/12/15/driven-from-termux.html">Mengapa semua kode saya lahir di Termux</a> <span aria-hidden="true">·</span> batasan satu perangkat dan bentuk kode yang dihasilkannya.</li>
</ul>

---

<div align="center">

<sub>Semua proyek di halaman ini bisa dibuka dan dicek. <a href="https://ilham311.github.io/kontak/">Hubungi lewat halaman kontak</a> untuk urusan yang tidak cocok jadi issue publik.</sub>

</div>
