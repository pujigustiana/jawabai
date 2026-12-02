# Validasi JawabAI — Landing Page (LIVE)

**Status:** LIVE di https://pujigustiana.github.io/jawabai/ sejak **2 Desember 2026** (GitHub Pages, repo publik `pujigustiana/jawabai`). Publikasi disetujui Uzy 2 Des 16:58 WIB ("Jalankan gimana kamu").

**Masa validasi 30 hari:** 2 Desember 2026 → 1 Januari 2027.

## File

- `index.html` — satu file statis, tanpa dependensi eksternal (tanpa CDN font/gambar/JS).
- Repo GitHub: https://github.com/pujigustiana/jawabai

## Cara kerja formulir daftar tunggu — SEKARANG (live)

- Form POST ke **FormSubmit** (`https://formsubmit.co/pujigustiana00@gmail.com`) — layanan formulir gratis **TANPA akun/pendaftaran**, diverifikasi dari dokumentasi resmi formsubmit.co pada 2 Des 2026.
- **Aktivasi wajib:** submission pertama memicu email aktivasi ke pujigustiana00@gmail.com. Pemilik email harus mengklik tautan aktivasi di Gmail-nya. Submission yang masuk sebelum aktivasi **ditahan** lalu dikirim setelah aktivasi (per halaman bantuan FormSubmit). Sampai aktivasi diklik, pendaftar TIDAK tercatat di inbox.
- Hidden fields: `_subject` ("JawabAI — Pendaftar Daftar Tunggu"), `_template` table, `_captcha` false, `_next` (kembali ke halaman live dengan `?terdaftar=1` bila JavaScript nonaktif).
- Pengiriman memakai endpoint AJAX FormSubmit (`https://formsubmit.co/ajax/pujigustiana00@gmail.com`) dari JavaScript. Bila POST gagal (fetch error / server tidak merespons), data tersimpan di **localStorage** browser (`jawabai_waitlist_v1`) sebagai cadangan dan pengguna diminta coba kirim ulang. localStorage BUKAN hitungan pendaftar global — jangan diklaim sebagai permintaan pasar.
- Pendaftar tercatat sebagai email yang masuk ke pujigustiana00@gmail.com. Hitung jumlah pendaftar dari inbox (dan arsip API FormSubmit: submission disimpan 30 hari, dibaca maks 5×/hari).
- **Catatan keamanan:** alamat email tujuan tampil di source HTML (pola kerja FormSubmit sebelum aktivasi). Setelah aktivasi, FormSubmit mengirim **alias acak** — ganti action URL ke alias itu agar email tidak bisa dipanen bot. Alias dikirim ke inbox bersama konfirmasi aktivasi.

## Demo interaktif — SIMULASI, bukan AI

- Demo "Buat Draf Balasan" memakai **template rule-based di JavaScript browser** (deteksi kata kunci: stok, ongkir, nego, jam buka, bayar).
- Diberi label jelas: "DEMO SIMULASI — draf dibuat dari template di browser, bukan AI live."
- Demo ini untuk menunjukkan ALUR produk (tempel → draf → salin), bukan kualitas AI. Kualitas AI yang sebenarnya hanya bisa dinilai setelah MVP memakai Gemini API.

## Kriteria GO / NO-GO (dari `arsitektur-micro-saas-20261202.md` §4.4)

- **GO (bangun MVP):** ≥100 pendaftar dalam 30 hari sejak publikasi (2 Des 2026 → 1 Jan 2027), DAN ≥20% menjawab survei lanjutan (konfirmasi penjual aktif + bersedia bayar $7/bln).
- **NO-GO:** <20 pendaftar dalam 30 hari, ATAU mayoritas bukan penjual.
- **Abu-abu (20–99):** perpanjang 30 hari dengan satu perubahan, lalu putuskan.

## Yang TIDAK boleh dilakukan dari folder ini

- Jangan posting ke medsos/forum, jangan iklan berbayar, jangan buat akun layanan lain.
- Jangan mengklaim pendaftar localStorage sebagai "permintaan pasar terbukti" — itu data satu browser, bukan pasar.
- Jangan daftar Paddle/Supabase/Cloudflare sebelum ada bukti minat (≥100 pendaftar).
