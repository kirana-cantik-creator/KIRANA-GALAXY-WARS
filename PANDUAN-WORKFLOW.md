# Panduan Workflow KIRANA GALAXY WARS

## 1. Pasang workflow (sekali saja)
Di repo GitHub: Add file > Create new file. Pada kolom nama ketik
`.github/workflows/extract-zip.yml`, tempel isi file `extract-zip.yml`, Commit.
Ulangi untuk `.github/workflows/build-apk.yml`.
(Workflow tidak ikut diekstrak dari ZIP, jadi harus dibuat manual seperti ini.)

## 2. Ekstrak ZIP otomatis
Upload `KIRANA-GALAXY-WARS.zip` ke root repo (Add file > Upload files) lalu Commit.
Tab Actions > "Ekstrak ZIP" jalan sendiri: isi ZIP diekstrak ke root repo dan ZIP dihapus.

## 3. Build APK
Tab Actions > "Build APK" > Run workflow (tunggu sekitar 5-10 menit).
Hasil: halaman Releases > "APK terbaru" > Kirana-Galaxy-Wars.apk (atau Artifacts di run tersebut).
Ini APK debug, bisa langsung diinstal di Android (izinkan instal dari sumber tidak dikenal).
Untuk Play Store dibutuhkan build release yang ditandatangani.

Catatan: commit dari workflow Ekstrak ZIP tidak otomatis memicu workflow lain,
jadi jalankan "Build APK" secara manual setelah ekstrak selesai.

## 4. Sinkron data game ke GitHub (Gist pribadi)
1. GitHub > Settings > Developer settings > Personal access tokens > Tokens (classic) > Generate new token.
2. Centang hanya scope `gist`, buat token, lalu salin.
3. Di game: Menu > Pengaturan > SINKRON GITHUB > tempel token > HUBUNGKAN.
Progres (koin, pesawat, upgrade, level, galeri) otomatis disimpan online beberapa detik setelah berubah.
Di perangkat lain, hubungkan dengan token yang sama untuk memuat progres. Data yang lebih baru yang dipakai.
Fitur ini jalan di versi GitHub Pages dan APK (tidak di pratinjau Claude). Token hanya disimpan di perangkat dan tidak ikut diunggah.
