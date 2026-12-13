# Math Battle Arena – The Legend of Numbers

Game edukasi matematika kelas VIII (PID) berbasis satu file HTML. Berjalan offline, tanpa server/akun/Firebase. Data tersimpan di `localStorage`.

## File hasil
| File | Kegunaan |
|---|---|
| `dist/Math_Battle_Arena.html` | Game satu file, bisa langsung dibuka di browser / dibagikan via WA / flashdisk (offline) |
| `dist/index.html` (+ `sw.js`, `manifest.webmanifest`, `icon.svg`) | Versi hosting (GitHub Pages), bisa di-install sebagai aplikasi & offline |
| `docs/Math_Battle_Arena_Bank_Soal_350_REVISI.pdf` | Bank soal 350 nomor + kunci + pembahasan + catatan revisi |
| `data/bank.json` | Bank soal revisi (sumber yang dipakai game) |
| `data/changelog.json` | Daftar perubahan bank soal dari versi PDF lama |

## Build & tes
```
node tools/patch.js data/bank_original_from_html.json data/bank.json data/changelog.json   # bank revisi
node tools/verify.js data/bank.json      # verifikasi kunci (0 error)
node tools/build.js                      # -> dist/
node tools/bank_pdf.js                   # -> docs/*.html, lalu cetak PDF dengan Chrome headless
```

## Fitur
- Opening animasi → Lobby → Mode → Nama → **Hero Selection** → Arena → Battle → Hasil → EXP/Diamond → Leaderboard.
- Mode: Individual (vs monster), Duel (2 pemain bergantian), Team (2–6 kelompok, maks. 4 anggota, giliran anggota berputar).
- 4 hero orisinal (SVG) dengan kemampuan khusus yang benar-benar berpengaruh: Astra (−50% kerusakan), Luna (combo 3× → 2× serangan), Kael (jawab cepat +50%), Raka (+25% serangan).
- 7 dunia + Arena Campuran + **Final Boss** (HP 150, tanpa soal Easy pada mode Campuran).
- HP bar, timer melingkar / tanpa timer, 50:50, indikator progres soal, animasi serang/terkena, angka damage, konfeti.
- **Efek suara** (klik, benar, salah, serang, hit, tik timer, menang, kalah, diamond, naik level) + **musik latar** (lobby/battle/boss/hasil), semua disintesis Web Audio (tanpa file), volume efek & musik terpisah + on/off.
- Pengaturan guru: jumlah soal, kesulitan (Campuran/Easy/Medium/Hard/Bertahap), durasi, timer on/off, unit, pembahasan langsung/akhir, 50:50, acak, panda on/off, suara.
- Panda pemandu "Pandu" (bubble bisa ditutup/dibuka, tips per layar, reaksi benar/salah).
- EXP & level per pemain, diamond, menang/kalah, riwayat, leaderboard lokal (filter mode, profil pemain), reset dengan konfirmasi.
- Materi: ringkasan rumus tiap unit + bank soal per level + kunci (mode guru).
- Identitas pengembang, tombol layar penuh, keyboard (1–4/A–D, Enter, Esc).
- Responsif: PID 1920×1080, laptop, tablet (landscape/portrait), HP (portrait/landscape). Tidak ada interaksi yang hanya hover.

## Laporan pengujian (Chrome headless, `tools/e2e_test.js`)
55/55 PASS, 0 error JavaScript: alur 3 mode, perhitungan HP tiap jawaban, kemenangan/kekalahan, giliran duel & rotasi anggota tim, batas 4 anggota, timeout = salah, filter unit & kesulitan, mode tanpa timer, penyimpanan & reset leaderboard (dengan konfirmasi), pengaturan tersimpan, tidak ada scroll horizontal di 6 ukuran layar.

Bug yang ditemukan & diperbaiki saat pengujian: bubble panda menutupi tombol jawaban/Lanjut (dipindah ke panggung/atas), konfeti terbawa ke layar berikutnya, tombol Lanjut di luar layar PID (dipindah ke samping pembahasan).

## Temuan bank soal versi lama (sudah diperbaiki)
2 kunci salah (U7-20: 25%×30=7,5; U7-45: 75%×50=37,5), 18 soal duplikat, 8 soal dengan dua opsi benar, 10 soal SPLDV yang jawabannya tertulis di soal, template berulang ("x/1 + a", "variabel x disebut", semua "Ya" pada uji siku-siku). Detail: `data/changelog.json` / halaman 2 PDF.
