# Enbees Lyrics — Revisi Lirik Enbees Music

Repo publik khusus lirik tersinkron (`.lrc`) hasil revisi manual pengguna
[ENBEES-MUSIC](https://github.com/nbsindunata/ENBEES-MUSIC). Aplikasi membaca
repo ini secara anonim (tanpa token) dan menawarkan hasilnya sebagai pilihan
**"Revisi Enbees Music"** sejajar sumber lirik online lain, dicocokkan
berdasarkan judul, artis, durasi, dan versi lagu (remix/live/cover tidak
dicampur dengan versi ori).

## Cara mengirim revisi

1. Di aplikasi ENBEES-MUSIC, buka lagu lalu **Edit / Tempel Lirik**.
2. Perbaiki liriknya dalam format LRC bertanda waktu, contoh
   `[01:23.45] Baris lirik`.
3. Ketuk **Upload Revisi**, lalu **Upload**. Browser membuka formulir issue
   repo ini yang sudah terisi otomatis (login GitHub dengan akunmu sendiri;
   aplikasi tidak menyimpan token apa pun).
4. Pengelola memeriksa kiriman. Kalau disetujui, file `.lrc` dan entri
   `index.json`-nya dimasukkan ke repo ini dan revisi tampil untuk semua
   pengguna sebagai pilihan "Revisi Enbees Music".

Kirim manual juga bisa: buka issue baru dengan judul
`[Revisi Lirik] Artis - Judul` berisi judul, artis, album, durasi (detik),
dan teks `.lrc` lengkap.

## Format repo

- `index.json` — daftar entri: `title`, `artist`, `album`, `durationSec`,
  dan `file` (path relatif ke file `.lrc` di folder `lyrics/`).
- `lyrics/<artis>/<judul>-<durasi>s.lrc` — file lirik tersinkron.

## Aturan

- Hanya lirik tersinkron yang timing-nya sudah dicek terhadap lagunya.
- Judul/artis/durasi harus sesuai versi lagu yang dimaksud.
- Kiriman yang salah lagu, spam, atau berisi konten lain ditolak/dihapus.
- Lirik adalah karya pencipta/pemegang haknya masing-masing; repo ini hanya
  menampung kontribusi komunitas untuk dipakai di dalam aplikasi. Pemegang
  hak yang keberatan bisa membuka issue untuk penghapusan (takedown) dan
  akan diproses.

Setiap Bit Adalah Janji 🎧
