# KIRANA BELAJAR (Versi 01)
Pembuat: KIRANA CANTIK
Link aplikasi: https://princess-kirana.github.io/KIRANA-BELAJAR-GITHUB/

## Isi paket
- index.html, manifest.json, sw.js, icon-192.png, icon-512.png: file aplikasi (semua di folder utama repo, nama harus persis).
- ekstrak-zip.yml, apk.yml, pages.yml: file workflow. Di repo harus berada di .github/workflows/ dengan nama sama.

## Cara 1: upload file satu per satu (paling aman di HP)
1. Buat repository baru (Public), contoh: kirana-belajar.
2. Add file -> Upload files: pilih index.html, manifest.json, sw.js, icon-192.png, icon-512.png, README.md. Commit changes.
3. Settings -> Pages -> Deploy from a branch -> main, / (root) -> Save.

## Cara 2: pakai ZIP lewat workflow Ekstrak ZIP (manual)
1. Add file -> Create new file. Ketik nama persis: .github/workflows/ekstrak-zip.yml, tempel isi ekstrak-zip.yml, Commit.
2. Settings -> Actions -> General -> Workflow permissions: pilih Read and write, Save.
3. Add file -> Upload files -> pilih kirana-belajar-v01.zip (di folder utama repo) -> Commit.
4. Tab Actions -> Ekstrak ZIP -> Run workflow. Isi zip: kirana-belajar-v01.zip, tujuan: . (titik) agar file masuk folder utama. Klik Run workflow.
5. Tunggu hijau, lalu aktifkan Pages seperti Cara 1.
Catatan: workflow tidak bisa memasukkan folder .github/workflows dari ZIP, jadi file workflow dibuat manual (langkah 1).

## Catatan
- Sinkronisasi GitHub dan Backup Gambar hanya jalan dari GitHub Pages. Token disimpan hanya di memori halaman.
- Setelah mengganti index.html, muat ulang dua kali agar cache PWA diperbarui.
