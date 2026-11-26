# Catatan perubahan

## Revisi terbaru: perbaikan bug dan celah

Kerangka game tidak berubah: enam tahap, soal, kunci, ciphertext cerita, aturan nyawa dan skor, biaya hint, serta enam soal Guess Message tetap sama.

### Guess Message
- **Celah poin gratis ditutup.** Dulu, setelah waktu habis jawaban diungkap lalu soal yang sama bisa dicoba lagi, sehingga kelompok tinggal mengetik jawaban yang baru tampil. Kini tiap soal punya tiga versi pesan dengan metode dan kunci yang sama; mencoba lagi memakai pesan berikutnya. Membatalkan ronde setelah pesan tampil juga memakai satu versi. Setelah tiga versi terpakai tanpa pemenang, soal hangus. Semua 18 pesan diuji enkripsi lalu dekripsi kembali dengan `cipher.js`. `guess.js`
- Ciphertext, timer, dan keterangan metode diperbesar agar terbaca di proyektor. `style.css`

### Cerita
- **Lab tidak lagi membuka jawaban.** Geser 4, 6 rail, kunci MODUS/MEDIAN, dan matriks invers tidak terisi otomatis atau disebut di teks Lab. Pemain mengisinya sendiri dari soal di ruangan. Lab Hill kini mengalikan pasangan huruf dengan matriks yang diisi pemain (invers tetap muncul di hint ketiga). `game.js`
- **Umpan balik terlihat.** Pesan salah jawab, input tidak sah, dan nyawa habis kini muncul tepat di bawah kolom jawaban (tetap juga di atas halaman). Setelah pindah ruangan, layar bergulir ke judul ruang baru. Fokus keyboard tidak lagi hilang setelah klik benda, hint, atau jawaban benar. `game.js`
- **Adegan dari Rancangan Storyline Plan 2** dipakai di tiap tahap, di pembuka beranda, dan di penutup (twist Bu Probabilita). Keterangan bahwa Bu Probabilita tokoh rekaan ditambahkan di beranda. `game.js`, `index.html`
- **Hint tidak lagi mengulang info gratis.** Petunjuk di benda ruangan dikembalikan ke adegan docx sehingga tidak sama persis dengan hint berbayar; judul "Pesan dari Caesar" dan tombol "Buka Lab Caesar" diganti netral karena nama cipher adalah isi hint pertama. Teks hint sendiri tidak diubah (masih sesuai docx). `game.js`
- Legenda Pigpen di Studio kini menampilkan huruf di bawah tiap simbol, seperti kotak kunci pada umumnya. `game.js`, `style.css`
- Tahap 5 tidak lagi menulis "Potongan kelima ditemukan" sebelum potongan diambil dari balik layar. `game.js`
- Timer tidak lagi menghitung waktu saat tab ditutup lama (maksimal 10 menit jeda). Data progres rusak kini dihapus lalu cerita dimulai bersih, tidak terjebak tanpa penyimpanan. `game.js`

### Tampilan
- Bagian Pigpen di Pelajari Metode setinggi sekitar 41.000 px karena simbolnya membesar selebar halaman; kini sekitar 900 px. `style.css`
- Kontras teks di tahap 1, tahap 6, dan judul "Soal di papan tulis" di layar tamat dinaikkan agar memenuhi WCAG AA. `style.css`
- Tata letak hero beranda dan tiap tahap tidak lagi memeras teks ke kolom sempit. `index.html`, `game.js`, `style.css`

## Revisi sebelumnya

### Guess Message dirombak
- **Enam soal pilihan** (sebelumnya hanya satu): Caesar, Rail Fence, Scytale, Vigenère, Playfair, dan Hill 2×2, dari mudah sampai sulit. Soal lama (`KOPI PANTRY HILANG LAGI`, Rail Fence 3 rail) tetap ada sebagai Soal 2. `guess.js`, `guess.html`, `style.css`.
- **Waktu dan poin per soal**: 60 / 90 / 90 / 120 / 150 / 180 detik, 10–30 poin sesuai tingkat. Ciphertext, parameter metode (kunci, kisi, matriks), dan hitung mundur baru muncul bersamaan saat Mulai Ronde.
- **Pilihan kelompok tetap ada, tapi jadi papan skor**: tidak ada lagi kelompok bawaan (dulu Kelompok A terpilih otomatis sehingga poin bisa salah masuk). Host menekan tombol Kelompok A atau B saat mengirim tebakan; Enter saja tidak menetapkan kelompok. Skor A/B dihitung dan bertahan saat halaman dimuat ulang (`sessionStorage`), ada tombol Reset skor.
- Soal yang dipecahkan terkunci; soal yang waktunya habis boleh dicoba lagi. Ronde bisa dibatalkan tanpa mengubah skor.
- Pilihan kelompok tidak lagi aktif setelah ronde selesai (sebelumnya radio tetap bisa diubah saat input sudah terkunci).

### Perbaikan bug
- **Halaman Metode membocorkan jawaban cerita**: isi awal dan teks penjelasan memuat jawaban/kunci asli (`KEPANTRYDULU`, `LEMBARKETIGADIRUANGBACA`, kunci `MODUS` dan `MEDIAN`, `ABSENX`, geser 4, 6 rail, dan sebagainya), jadi pemain tinggal membuka Pelajari Metode untuk melihat ciphertext dan kuncinya. Semua contoh diganti dengan teks netral (mis. `TUGAS KAMPUS` geser 3, kunci `LOGIN`, kunci `KAMPUS`). Fungsi hitungnya tidak berubah. `metode.html`.
- **Cerita: jawaban yang sedang diketik hilang** saat membuka petunjuk atau Lab karena halaman dirender ulang. Kini teks jawaban dipertahankan; dikosongkan hanya saat tiga nyawa habis. `game.js`.
- Salah ketik `UCOk` pada contoh pesan kunci. `metode.html`.

## Perubahan sebelumnya

### Perbaikan bug
- **Nyawa**: angka Nyawa di panel atas kini langsung turun saat jawaban salah. `game.js`.
- **Denah**: "Tujuan berikutnya" tampil `???` sampai jawaban benar. `game.js`.
- **Layar ending**: tata letak diperbaiki; jam di ending menunjukkan 07.00. `style.css`.
- **Guess Message**: ciphertext baru muncul setelah Mulai Ronde. `guess.js`, `guess.html`.
- **Lab**: tetap terbuka saat hint dibuka atau objek diklik. `game.js`.
- **Navigasi**: label disamakan di semua halaman dengan penanda halaman aktif.

### Fitur
- `audio.js`: suara misteri tanpa file audio (default mati, tombol Suara di menu).
- Kilatan layar singkat saat jumpscare di studio (dilewati pada reduced motion) dan jam 02.14 yang berkedip pelan.

## Tidak diubah
Semua soal, kunci, dan ciphertext cerita (diverifikasi ulang dengan `cipher.js`): `OI TERXVC HYPY`, `LGAEI ABCMT DGABE INAKR ARU`, `OSUGA ZHRCD QHEYJ NWVCC`, `TUSAF TRIAH IUTLD PRBYF PG`, Pigpen `KEMBALIKEKELASTUJUHSEBELASA`, `DFOEEL`.
