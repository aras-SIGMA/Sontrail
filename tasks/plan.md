# Implementation Plan: Sontrail

Source spec: `docs/ideas/playlist-transfer.md`; PRD asli: `C:\Users\Prasanto\.vibecode\archive\f3cde13e-ebc8-44fb-a5b3-b8364500adaf\attachments\1d30b7fa4e88-tempelan-1.txt`

## Overview

Sontrail adalah aplikasi web yang memindahkan satu playlist Spotify ke YouTube dengan review kandidat sebelum transfer. Produk dijual sekali bayar Rp50.000 untuk paket 100 lagu dengan kuota transfer tetap, trial 7 hari/50 lagu per hari, backend Supabase (Postgres + Auth), frontend Svelte + Vite, dan backend Express.js. Seluruh desain mengikuti dokumen produk yang sudah disepakati; ini adalah rencana implementasi, bukan kode.

Nama: **Sontrail** — gabungan *song* + *trail*, "jejak lagu" yang berpindah dari satu platform ke platform lain. Pencarian web (2026-12-05) tidak menemukan produk transfer playlist dengan nama ini; ini bukan jaminan ketersediaan domain atau merek dagang.

## Architecture Decisions

- Supabase sebagai satu-satunya backend: Auth, Postgres, RLS. Tidak ada MySQL. Tahap MVP memakai Supabase Free (tanpa Docker); jalur scaling ke self-host (Docker Compose) di VPS 4 GB/2 core dengan **Netcup VPS 500 G12.5 atau RackNerd promo tahunan sebagai jalur utama** dan **Hetzner CPX22 sebagai fallback saat stok tersedia**, bukan Supabase Pro.
- Motor transfer tetap Express.js + adapter Spotify/YouTube sesuai PRD. Supabase dipakai untuk status, entitlement, cache, dan counter kuota.
- Kuota Google adalah milik satu project dan dipakai bersama. Counter harian di Postgres dipakai sebelum transfer, dengan bucket berbasis `America/Los_Angeles` + jeda 15 menit.
- payment customer ID hanya disimpan untuk akun berbayar. Trial 7 hari sejak email terverifikasi; kanal YouTube unik menjadi kunci anti-penyalahgunaan.
- Vertical slicing: tiap task menghasilkan alur yang bisa dijalankan dan diverifikasi.
- Testing: Vitest untuk unit/logic backend, plus pemeriksaan manual alur OAuth dengan akun nyata. Belum ada test suite existing.

## Task List

### Phase 0: Fondasi

- [ ] Task 1: Inisialisasi monorepo Svelte + Vite, Express, konfigurasi Supabase, dan environment template
- [ ] Task 2: Skema Postgres + RLS + migrasi awal
- [ ] Task 3: Autentikasi email Supabase, halaman login/daftar, dan pesan rate-limit email

### Checkpoint: Fondasi
- [ ] Build frontend dan backend sukses
- [ ] Migrasi dapat dijalankan ulang dengan aman
- [ ] Daftar + login + logout berfungsi; error `over_email_send_rate_limit` menampilkan teks yang disepakati

### Phase 1: One happy-path transfer

- [ ] Task 4: Hubungkan Spotify OAuth dan ambil daftar lagu playlist
- [ ] Task 5: Hubungkan Google/YouTube OAuth dan simpan `youtube_channel_id`
- [ ] Task 6: Cari kandidat video YouTube dengan cache ≤30 hari dan counter kuota harian
- [ ] Task 7: Hitung skor 40/35/15/10 dan tampilkan daftar kandidat berlabel "dihitung aplikasi"
- [ ] Task 8: Review kandidat, konfirmasi pilihan, dan tulis urutan transfer ke Supabase
- [ ] Task 9: Buat playlist YouTube dan tambahkan video resumable dari status Postgres

### Checkpoint: Core Features
- [ ] Satu playlist 50 lagu selesai dari URL Spotify sampai playlist YouTube nyata
- [ ] Proses bisa dilanjutkan setelah worker dihentikan di tengah jalan
- [ ] Tidak ada `search.list` yang dipakai ulang untuk lagu yang masih ada cache

### Phase 2: Monetisasi & kuota

- [ ] Task 10: Trial 7 hari + kuota 50 lagu/hari dan halaman upgrade
- [ ] Task 11: Checkout Rp50.000/100 lagu (Midtrans/Sandbox, QRIS-only) + webhook entitlement
- [ ] Task 12: Antrean prioritas berbayar + counter kuota global + reset 00.15 PT
- [ ] Task 13: Laporan akhir dan riwayat transfer per akun

### Checkpoint: Monetisasi
- [ ] Trial berhenti tepat setelah 7 hari; transfer yang berjalan tetap selesai
- [ ] Webhook yang gagal diverifikasi tidak pernah membuka entitlement
- [ ] Dua klik bersamaan tidak bisa melewati batas 50 lagu/hari

### Phase 3: Kepatuhan & peluncuran

- [ ] Task 14: Privacy policy, YouTube/Google attribution, tombol revoke + hapus data
- [ ] Task 15: Observability dasar: log kuota, error API, dan status job
- [ ] Task 16: Deploy ke hosting frontend + backend dan smoke test produksi

### Checkpoint: Complete
- [ ] Semua acceptance criteria task terpenuhi
- [ ] Build, lint, test, dan manual smoke test lulus
- [ ] User menyetujui hasil sebelum publikasi

## Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Kuota 100 `search.list`/hari habis karena 2 trial aktif | High | Counter global + antrean + prioritas berbayar + cache 30 hari |
| Supabase Free di-pause setelah 1 minggu tidak aktif | Medium | Free hanya pause setelah 1 minggu tidak ada aktivitas; dengan traffic harian biaya tetap Rp0, jadi tidak perlu Pro hanya karena ada pembeli |
| Custom SMTP belum terpasang saat publik | High | Task 1/3 memasang custom SMTP sebelum smoke test produksi |
| OAuth Google/YouTube butuh audit dan verifikasi | High | Siapkan explainer use case untuk API Compliance Audit; jangan klaim approved |
| Webhook pembayaran dipalsukan | High | Verifikasi signature webhook + idempotensi + service_role hanya di server |
| Margin Rp50.000 habis saat biaya tetap naik | Medium | paket 100 lagu ≈ 1/hari; jalur awal 3,9%, Netcup 9,7–11,2%, RackNerd 4,3–7,4%, Hetzner 23,8%, Pro + Fly 34,6% dari gross maks Rp1,5 juta/bulan (asumsi domain `.site` sementara) — evaluasi harga/ukuran paket sebelum scaling; rincian di `docs/ideas/playlist-transfer.md` |
| Self-host Supabase menanggung operasional sendiri | High | Siapkan HTTPS Caddy/Nginx + Let's Encrypt, `API_EXTERNAL_URL` + `GOTRUE_EXTERNAL_GOOGLE_*`, SMTP via `SMTP_*`, `pg_dump` berkala, dan `GOTRUE_SECURITY_CAPTCHA_*` |
| Reset kuota PT vs WIB membingungkan | Medium | Simpan bucket PT, tampilkan waktu berikutnya dalam WIB di UI |
| Nama "Sontrail" ternyata bentrok merek/domain | Low | Cek domain dan pendaftaran merek sebelum memesan nama final |

## Open Questions

- Apakah pembeli bisa menambah paket 100 lagu lain saat kuota habis, dan berapa lama antrean maksimal yang masih terasa wajar?
- Pilih Netcup VPS 500 G12.5 atau RackNerd promo tahunan sebagai jalur scaling utama; Hetzner CPX22 tetap fallback sampai stok tersedia.
- Tarif QRIS final Midtrans untuk kategori produk digital (apakah tetap 0,7% atau ada MDR khusus)?
- Pembelian dan harga perpanjangan domain `.site` (mis. `sontrail.site`) untuk produksi dan callback OAuth; tabel biaya masih memakai placeholder Rp18.250/bulan.

Tasks tracked in `tasks/todo.md` (default checklist, bukan tracker eksternal).
