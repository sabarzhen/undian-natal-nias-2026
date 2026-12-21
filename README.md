# Pengundian Natal Pemerintah Kabupaten Nias 2026

Aplikasi web responsif berbasis Next.js untuk pengundian nomor 001–1000.

## Fitur
- Animasi pengacakan nomor sekitar 5 detik.
- Nomor pemenang tidak akan terpilih dua kali dalam satu sesi riwayat.
- Efek confetti dan nada kemenangan setiap hasil undian keluar.
- Animasi salju dan efek cahaya.
- Riwayat otomatis tersimpan di localStorage browser.
- Ekspor rekap ke file Excel `.xlsx`.
- Tombol reset dengan konfirmasi.
- Tampilan desktop dan mobile; menggunakan desain latar yang disediakan.

## Menjalankan lokal
```bash
npm install
npm run dev
```
Buka http://localhost:3000.

## Deploy ke Vercel
1. Ekstrak ZIP ini lalu unggah folder project ke repository GitHub.
2. Di Vercel pilih **Add New → Project**, lalu impor repository.
3. Framework preset: Next.js. Build command dan output directory gunakan default.
4. Klik Deploy. Tidak memerlukan environment variables atau database.

Catatan: riwayat disimpan di browser/perangkat yang digunakan, bukan disinkronkan antarperangkat. Untuk acara live, gunakan satu perangkat/operator utama agar hasil undian terpusat. Simpan file Excel sebagai arsip setelah acara.
