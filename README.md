# Ilham

Saya menulis perangkat lunak dari Termux di Android. Tidak ada laptop di meja kerja, jadi semua yang ada di sini harus bisa dibangun, dijalankan, dan didiagnosis di satu perangkat. Repo di bawah lahir dari masalah yang tidak selesai oleh pustaka yang ada: generator tulisan tangan yang tetap terbaca sebagai font, modul prop sensori yang merusak HP orang, pemotong video yang memotong di tengah kalimat.

---

### Proyek yang paling saya kerjakan

**[nulis](https://github.com/Ilham311/nulis)** — tulisan tangan yang tidak berkedip. Setiap kemunculan huruf adalah bentuk sendiri: lebar, kemiringan, lengkung, tekanan tinta. Tinta jadi kerapatan yang meresap ke serat kertas, bukan cat rata. Halaman ditutup lapisan kamera: rotasi, perspektif, noise sensor, vignette. TypeScript, berjalan di peramban tanpa server. Ada 56 tes dan enam preset kertas.

**[clipper-studio](https://github.com/Ilham311/clipper-studio)** — pemotong video panjang jadi klip vertikal. Satu mesin, tiga permukaan: studio web, bot Telegram, CLI. faster-whisper untuk timestamp per kata, diarisasi pembicara, pelacak wajah yang bergerak halus bukan melompat, caption karaoke ASS, dan setiap render diukur ulang lalu dikoreksi ke −14 LUFS tanpa render kedua.

**[KaiReborn](https://github.com/Ilham311/KaiReborn)** — pengganti modul `sensitive_props` yang tidak merusak. Tujuh aturan desain: jangan pernah membuat prop yang tidak ada, hapus sebelum tulis, baca balik setiap tulisan, tanpa remount, tanpa `rm`, tiga boot gagal berarti mati sendiri dan jelaskan. Sertakan aplikasi audit yang hanya membaca. Semua klaim kegagalan versi lama tercatat di `docs/EVIDENCE.md`.

---

### Android

**[COPG-VD](https://github.com/Ilham311/COPG-VD)** — hook identitas perangkat global, sampai ke aplikasi sistem.

**[DeviceSpoofLab-Magisk](https://github.com/Ilham311/DeviceSpoofLab-Magisk)** — modul Magisk untuk memalsukan properti perangkat pada HP yang sudah di-root.

**[Suppe](https://github.com/Ilham311/Suppe)** — modul Xposed yang mematikan verifikasi SSL dan pinning.

**[MinMinGuard-next](https://github.com/Ilham311/MinMinGuard-next)** — penerus pemblokir iklan MinMinGuard.

---

### Yang saya pakai sehari-hari

Rust, Go, TypeScript, Python, Java. Android internals dan manajemen root, Magisk, KernelSU, Xposed, Frida, Rust di Termux. Rendering canvas, parsing HTML, ffmpeg, MTProto.

### Tulisan

Catatan teknis yang lebih panjang dari satu baris komentar ada di [ilham311.github.io](https://ilham311.github.io).

### Kontak

Issue di repo yang relevan. Repo yang punya `SECURITY.md` menerima laporan lewat jalur itu.
