# PRD 05 — Deploy dan Peluncuran

> Bagian dari seri PRD Sontrail. Cakupan: Task 15–16 dan Phase 3 dari `tasks/plan.md`.
> Sumber: `docs/ideas/playlist-transfer.md`, `tasks/plan.md`, `tasks/todo.md`.
> Disusun 2026-12-05 dari konteks yang sudah disepakati, tanpa wawancara baru.

## Problem Statement

Aplikasi yang hanya berjalan di lokal belum bisa dijual. Sebelum publik, sistem perlu observability agar masalah kuota, error API, dan webhook bisa didiagnosis tanpa membaca token atau data pribadi dari log. Deploy harus memakai domain produksi yang sudah ditentukan, SMTP yang benar-benar mengirim ke alamat di luar organisasi Supabase, dan jalur rollback yang terdokumentasi.

Biaya juga bagian dari kelayakan peluncuran. Supabase Free mencukupi selama ada aktivitas harian, tetapi saat server sendiri diperlukan, jalur murah yang dipilih adalah Netcup VPS 500 G12.5 atau RackNerd promo tahunan, dengan Hetzner CPX22 sebagai fallback karena stoknya terbatas. Supabase Pro bukan jalur utama.

## Solution

Pasang observability dasar yang mencatat pemakaian kuota per job dan bucket hari, error API memakai `error.code`, serta status job dan webhook tanpa token, email lengkap, atau payment secret. Deploy frontend dan backend ke domain `.site` (misalnya `sontrail.site`), pasang custom SMTP, dan jalankan smoke test produksi dengan akun nyata: daftar, bayar sandbox QRIS, transfer 10 lagu selesai.

Jalur awal memakai Supabase Free + Resend Free + Fly.io 256 MB. Jalur scaling memakai satu VPS 4 GB/2 core yang menjalankan Supabase self-host lewat Docker Compose dan Express. HTTPS wajib lewat Caddy/Nginx + Let's Encrypt, backup konsisten memakai `pg_dump` berkala, dan variabel self-host `API_EXTERNAL_URL`, `GOTRUE_*`, dan `SMTP_*` terkonfigurasi penuh.

## User Stories

1. Sebagai pengguna, saya ingin membuka aplikasi di domain produksi agar saya bisa memakainya seperti layanan normal.
2. Sebagai pengguna, saya ingin email verifikasi sampai ke alamat saya agar saya bisa menyelesaikan pendaftaran.
3. Sebagai pembeli, saya ingin smoke test QRIS sandbox berhasil agar saya percaya pembayaran produksi akan bekerja.
4. Sebagai pengguna, saya ingin transfer 10 lagu di produksi selesai agar saya tahu sistem bekerja di luar lokal.
5. Sebagai operator, saya ingin log kuota per job dan bucket hari agar saya bisa melihat pemakaian harian.
6. Sebagai operator, saya ingin error API menyertakan `error.code` tanpa stack trace di response agar saya bisa mendiagnosis tanpa membocorkan detail.
7. Sebagai operator, saya ingin tidak ada token, email lengkap, atau payment secret di log agar kebocoran tidak terjadi lewat observability.
8. Sebagai operator, saya ingin rollback path terdokumentasi sebelum deploy agar saya bisa pulih saat rilis bermasalah.
9. Sebagai operator, saya ingin build, lint, unit test, dan e2e test lulus sebelum deploy agar rilis tidak membawa regresi.
10. Sebagai operator, saya ingin manusia menyetujui hasil sebelum publikasi agar tidak ada deploy otomatis yang tidak disengaja.
11. Sebagai operator, saya ingin HTTPS aktif di domain `.site` agar OAuth callback dan sertifikat tidak ditolak.
12. Sebagai operator, saya ingin `curl -I https://<domain.site>/auth/v1/` mengembalikan 401, bukan sertifikat invalid, agar self-host terbukti sehat.
13. Sebagai operator, saya ingin backup Postgres berkala agar data tidak hilang saat VM bermasalah.
14. Sebagai operator, saya ingin service yang tidak dipakai tidak dijalankan agar RAM 4 GB tidak terbuang.
15. Sebagai operator, saya ingin tahu kapan harus pindah ke VPS agar tagihan tidak membengkak sebelum waktunya.
16. Sebagai operator, saya ingin memastikan stok VPS tersedia sebelum membeli agar jalur scaling tidak macet.
17. Sebagai operator, saya ingin nama "Sontrail" tidak bentrok merek atau domain sebelum nama final dipakai.
18. Sebagai operator, saya ingin daftar semua konfigurasi dan migrasi tercatat agar self-host bisa direproduksi.

## Implementation Decisions

- Observability: log pemakaian kuota, error Spotify/YouTube, status job, dan webhook. Setiap `search.list` tercatat dengan job ID dan bucket hari. Log error menyertakan `error.code` tanpa stack trace di response. Token, email lengkap, dan payment secret tidak pernah ditulis ke log.
- Domain produksi memakai ekstensi `.site`, misalnya `sontrail.site`, termasuk untuk callback OAuth. Harga pendaftaran dan perpanjangan belum tercantum; tabel biaya masih memakai placeholder Rp18.250/bulan dan harus dihitung ulang setelah harga nyata diketahui.
- Jalur awal: Supabase Free + Resend Free + Fly.io 256 MB. Selama ada aktivitas harian, Free tidak di-pause dan biayanya Rp0.
- Jalur scaling: VPS 4 GB/2 core dengan Netcup VPS 500 G12.5 atau RackNerd promo tahunan sebagai jalur utama; Hetzner CPX22 fallback saat stok tersedia. Supabase Pro bukan jalur utama.
- Self-host memakai Docker Compose di VPS, satu host menjalankan Supabase dan Express. HTTPS wajib lewat Caddy/Nginx + Let's Encrypt; sertifikat self-signed ditolak kebanyakan OAuth provider.
- Backup konsisten Postgres memakai `pg_dump` berkala. Backup VM saja bukan backup database yang konsisten.
- Konfigurasi self-host wajib: `API_EXTERNAL_URL` memakai HTTPS domain `.site`, `GOTRUE_EXTERNAL_GOOGLE_ENABLED`, `GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID`, `GOTRUE_EXTERNAL_GOOGLE_SECRET`, `GOTRUE_EXTERNAL_GOOGLE_REDIRECT_URI`, `GOTRUE_SECURITY_CAPTCHA_ENABLED`, `GOTRUE_SECURITY_CAPTCHA_PROVIDER`, `GOTRUE_SECURITY_CAPTCHA_SECRET`, `GOTRUE_SECURITY_CAPTCHA_TIMEOUT`, dan `SMTP_*`.
- Service Realtime, Storage, imgproxy, dan Edge Functions tidak dijalankan bila tidak diperlukan.
- Custom SMTP dipasang sebelum smoke test produksi dengan Resend Free, dan verifikasi harus sampai ke alamat di luar organisasi Supabase.
- Rollback path ditulis sebelum deploy. Deploy hanya dilakukan setelah build, lint, unit test, e2e test, dan persetujuan manusia.
- Peluncuran bertahap (invite → waitlist → publik) lebih aman daripada langsung terbuka karena kontrol anti-penyalahgunaan trial belum final.

## Testing Decisions

Test yang baik memeriksa hasil yang bisa dilihat di lingkungan produksi: status HTTP, email yang sampai, alur smoke test yang selesai, dan isi log yang tidak mengandung rahasia. Test tidak boleh menguji detail konfigurasi internal atau nilai variabel.

Seam yang disepakati untuk PRD ini berada di boundary deploy, boundary log, dan boundary HTTP produksi:

- Boundary perintah: `npm run build`, `npm run lint`, `npm run test:unit`, `npm run test:e2e` lulus.
- Boundary HTTP produksi: domain `.site` terbuka di browser; `curl -I https://<domain.site>/auth/v1/` mengembalikan 401, bukan sertifikat invalid.
- Boundary email: email verifikasi terkirim ke alamat di luar organisasi Supabase.
- Boundary smoke: daftar → bayar sandbox QRIS → transfer 10 lagu selesai.
- Boundary log: jalankan satu transfer, baca log, pastikan tidak ada token, email lengkap, atau payment secret.
- Boundary rollback: prosedur rollback tertulis dan bisa diikuti tanpa menebak.

Prior art: konvensi test dibentuk di PRD 01; PRD 02–04 menyediakan fixture dan seam yang dipakai ulang di smoke test.

## Out of Scope

- Fondasi akun (PRD 01), alur transfer (PRD 02), monetisasi (PRD 03), dan kepatuhan (PRD 04) sebagai implementasi; PRD ini hanya memastikan semuanya lolos di produksi.
- Pembelian domain dan VPS; ini keputusan manusia setelah harga dan stok diverifikasi.
- API Compliance Audit dan kuota extension; masih terbuka.
- Redis/BullMQ, progress realtime, aplikasi mobile, multi-platform, dan langganan bulanan.

## Further Notes

- Biaya dan persentase terhadap pendapatan kotor maksimal Rp1,5 juta/bulan: jalur awal 3,9%, Netcup 9,7–11,2%, RackNerd 4,3–7,4%, Hetzner 23,8%, Pro + Fly 34,6%, semuanya dengan asumsi domain sementara.
- Belum ada kode, `package.json`, migrasi, atau test suite di repo pada saat PRD ini ditulis. Ini adalah rencana, bukan bukti implementasi.
- Definition of Done global tetap berlaku, termasuk "manusia menyetujui sebelum merge/deploy".
