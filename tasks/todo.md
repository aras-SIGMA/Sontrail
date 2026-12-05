# Sontrail — Task List

Source plan: `tasks/plan.md` · Source spec: `docs/ideas/playlist-transfer.md`
Task tracker: file ini (checklist markdown). Jangan menandai centang sebelum acceptance criteria **dan** Definition of Done terpenuhi.

## Standing Definition of Done (berlaku untuk semua task)

- [ ] Kode berjalan dan diverifikasi saat runtime, bukan hanya lolos typecheck/build
- [ ] Perilaku baru punya test yang gagal sebelum perubahan dan lolos sesudahnya
- [ ] Test existing masih lolos; tidak ada regresi
- [ ] Error path dan edge case ditangani, bukan hanya happy path
- [ ] Tidak ada debug output, dead code, atau blok yang dikomentari
- [ ] Perubahan hanya mencakup task ini; tidak ada refactor di luar scope
- [ ] Lint dan formatting lolos
- [ ] Migrasi, konfigurasi, dan perubahan kontrak API tercatat
- [ ] Input tidak dipercaya divalidasi; rahasia tidak masuk repo/log/response
- [ ] Log tersedia untuk jalur kritis yang baru
- [ ] Manusia menyetujui sebelum merge/deploy

Konvensi perintah (dibentuk di Task 1): `npm run dev`, `npm run build`, `npm run lint`, `npm run test:unit`, `npm run test:e2e`.

---

## Phase 0: Fondasi

### Task 1: Inisialisasi proyek dan environment

**Description:** Siapkan Svelte + Vite, Express, TypeScript, skrip test/lint/build, serta template environment untuk Supabase, Spotify, YouTube, dan payment gateway. Aplikasi harus gagal di boot jika konfigurasi wajib kosong.

**Acceptance criteria:**
- [ ] `npm run dev` menyalakan frontend dan backend, `GET /health` mengembalikan 200
- [ ] `.env.example` berisi placeholder untuk semua kredensial; tidak ada nilai asli di repo
- [ ] Boot dengan env wajib kosong menolak start dengan pesan yang menyebut nama variabel

**Verification:**
- [ ] `npm run build`, `npm run lint`, `npm run test:unit` lulus
- [ ] Manual: `curl -sS -o /dev/null -w '%{http_code}\n' http://localhost:3000/health` → `200`

**Dependencies:** None
**Files likely touched:** `package.json`, `.env.example`, `src/main.ts`, `server/index.ts`, `server/config.ts`
**Estimated scope:** M

### Task 2: Skema Postgres dan RLS

**Description:** Buat migrasi Supabase untuk tabel profil, entitlement, koneksi platform, job transfer, lagu sumber, kandidat, cache pencarian, dan counter kuota harian. Aktifkan RLS untuk semua tabel yang diekspos.

**Acceptance criteria:**
- [ ] `youtube_channel_id` memiliki constraint `UNIQUE` di tabel entitlement/koneksi
- [ ] `auth.uid()` hanya bisa membaca dan menulis baris miliknya; `anon` tidak punya grant
- [ ] Counter global diakses hanya lewat `service_role` yang tidak dipakai di client

**Verification:**
- [ ] `supabase db reset` lalu `supabase test db` lulus
- [ ] Test RLS membuktikan deny untuk `anon`, deny untuk user lain, dan allow untuk owner dengan `returning`

**Dependencies:** Task 1
**Files likely touched:** `supabase/migrations/0001_init.sql`, `supabase/tests/entitlements_rls_test.sql`, `supabase/tests/transfer_jobs_rls_test.sql`
**Estimated scope:** M

### Task 3: Autentikasi email dan pesan rate-limit

**Description:** Halaman daftar/login Supabase dengan konfirmasi email wajib, CAPTCHA, custom SMTP, dan pesan ramah saat `over_email_send_rate_limit` / `over_request_rate_limit`. Sesi yang sudah login tidak boleh menampilkan pesan "layanan penuh" saat memakai fitur.

**Acceptance criteria:**
- [ ] Daftar → konfirmasi email → login → logout berfungsi end-to-end
- [ ] Error dipetakan dari `error.code`, bukan dari teks pesan
- [ ] Teks untuk user login: "Layanan email sedang penuh. Sesi login Anda tetap aktif dan tidak perlu diulang. Silakan tunggu sebentar lalu coba lagi."

**Verification:**
- [ ] `npm run test:unit -- auth-messages` lulus, termasuk test bahwa `email_address_not_authorized` tidak memakai pesan "penuh"
- [ ] Manual: simulasi 429 pada signup menampilkan pesan yang disepakati

**Dependencies:** Task 1, Task 2
**Files likely touched:** `src/routes/(auth)/login/+page.svelte`, `src/routes/(auth)/signup/+page.svelte`, `src/lib/auth-messages.ts`, `tests/auth-messages.test.ts`
**Estimated scope:** M

### Checkpoint: Fondasi
- [ ] `npm run build`, `npm run lint`, `npm run test:unit` lulus
- [ ] `supabase test db` lulus
- [ ] Daftar, login, logout, dan pesan rate-limit terverifikasi manual

---

## Phase 1: Satu alur transfer yang benar

### Task 4: Spotify OAuth dan ekstraksi playlist

**Description:** Hubungkan akun Spotify, validasi URL playlist, dan ambil seluruh lagu dengan pagination. Simpan token terenkripsi di server, bukan di browser.

**Acceptance criteria:**
- [ ] URL bukan playlist Spotify ditolak dengan pesan yang jelas
- [ ] Playlist 90 lagu terbaca lengkap melewati pagination
- [ ] Password dan token Spotify tidak pernah muncul di response atau log

**Verification:**
- [ ] `npm run test:unit -- spotify` lulus dengan fixture pagination
- [ ] Manual: paste URL playlist nyata dan daftar 90 lagu tampil

**Dependencies:** Task 3
**Files likely touched:** `server/spotify.ts`, `server/routes/spotify.ts`, `src/lib/components/PlaylistInput.svelte`, `tests/spotify.test.ts`
**Estimated scope:** M

### Task 5: Google/YouTube OAuth dan identitas kanal

**Description:** Hubungkan akun Google dengan scope yang diperlukan, simpan `youtube_channel_id`, dan pastikan satu kanal hanya memiliki satu entitlement.

**Acceptance criteria:**
- [ ] OAuth callback menyimpan token dan `youtube_channel_id` ke akun yang sedang login
- [ ] Kanal yang sudah terhubung ke akun lain ditolak, bukan dibuat entailment ganda
- [ ] Tombol revoke mencabut token di Supabase

**Verification:**
- [ ] `npm run test:unit -- youtube-auth` lulus
- [ ] Manual: dua akun mencoba kanal yang sama; yang kedua ditolak

**Dependencies:** Task 2, Task 3
**Files likely touched:** `server/youtube-auth.ts`, `server/routes/auth-youtube.ts`, `src/lib/components/ConnectYouTube.svelte`, `tests/youtube-auth.test.ts`
**Estimated scope:** M

### Task 6: Pencarian YouTube, cache, dan kuota harian

**Description:** Cari satu kandidat per lagu lewat `search.list`, simpan hasil maksimal 30 hari, dan catat pemakaian kuota harian sebelum memanggil API.

**Acceptance criteria:**
- [ ] Lagu dengan cache valid tidak memanggil `search.list` lagi
- [ ] Counter global dan per akun bertambah tepat satu per `search.list`
- [ ] Saat jatah habis, job masuk antrean, bukan error 403 ke user

**Verification:**
- [ ] `npm run test:unit -- quota` lulus, termasuk dua call bersamaan tidak melewati batas
- [ ] Manual: dua transfer 90 lagu berturut-turut; yang kedua masuk antrean

**Dependencies:** Task 2, Task 4, Task 5
**Files likely touched:** `server/youtube-search.ts`, `server/quota.ts`, `supabase/migrations/0002_search_cache.sql`, `tests/quota.test.ts`
**Estimated scope:** M

### Task 7: Skor pencocokan dan daftar kandidat

**Description:** Hitung skor 0–100 dari judul 40%, artis 35%, durasi 15%, album/konteks 10%, lalu tampilkan kandidat dengan label bahwa skor dihitung aplikasi, bukan dari YouTube.

**Acceptance criteria:**
- [ ] 30 lagu sampel menghasilkan skor yang bisa direproduksi
- [ ] UI menampilkan teks eksplisit "skor dihitung aplikasi, bukan nilai dari YouTube"
- [ ] Kandidat menampilkan video ID, judul, kanal, durasi, dan alasan singkat

**Verification:**
- [ ] `npm run test:unit -- matching` lulus dengan fixture 30 lagu
- [ ] Manual: ≥90% kandidat disetujui pengguna tanpa diubah

**Dependencies:** Task 6
**Files likely touched:** `server/matching.ts`, `tests/matching.test.ts`, `src/lib/components/CandidateList.svelte`, `src/lib/matching.ts`
**Estimated scope:** M

### Task 8: Review dan konfirmasi kandidat

**Description:** Pengguna bisa memilih, mengganti, melewati, atau mengonfirmasi kandidat. Urutan final ditulis ke Postgres sebagai status job.

**Acceptance criteria:**
- [ ] Setiap lagu memiliki status `pending`, `accepted`, `skipped`, atau `replaced`
- [ ] Konfirmasi mengunci daftar final dan tidak bisa diubah oleh klik ganda
- [ ] Hanya pemilik job yang bisa mengubah statusnya (RLS)

**Verification:**
- [ ] `npm run test:unit -- review` lulus
- [ ] Manual: klik konfirmasi dua kali; hanya satu job final yang dibuat

**Dependencies:** Task 7
**Files likely touched:** `server/routes/review.ts`, `server/transfer-state.ts`, `src/lib/components/ReviewPanel.svelte`, `tests/review.test.ts`
**Estimated scope:** M

### Task 9: Buat playlist YouTube dan transfer resumable

**Description:** Buat playlist di akun pengguna, tambahkan video satu per satu, dan simpan progres per item agar bisa dilanjutkan jika worker berhenti.

**Acceptance criteria:**
- [ ] Job yang dihentikan di tengah melanjutkan dari item terakhir yang berhasil
- [ ] `playlists.insert` hanya dipanggil sekali per job
- [ ] Video gagal dicatat sebagai `failed`, bukan menghentikan seluruh job

**Verification:**
- [ ] `npm run test:unit -- transfer-resume` lulus
- [ ] Manual: hentikan worker setelah 10 lagu, jalankan lagi, playlist selesai tanpa duplikat

**Dependencies:** Task 8
**Files likely touched:** `server/youtube-write.ts`, `server/worker.ts`, `src/lib/components/TransferProgress.svelte`, `tests/transfer-resume.test.ts`
**Estimated scope:** M

### Checkpoint: Core Features
- [ ] Satu playlist 50 lagu selesai dari URL Spotify sampai playlist YouTube nyata
- [ ] Resume terverifikasi dengan menghentikan worker di tengah
- [ ] Tidak ada `search.list` yang terpakai ulang untuk lagu berkache

---

## Phase 2: Monetisasi dan kuota

### Task 10: Trial 7 hari dan kuota 50 lagu/hari

**Description:** Akun belum berbayar mendapat trial 7 hari sejak email terverifikasi dengan batas 50 lagu per hari. Transfer yang sudah berjalan tetap selesai saat trial habis.

**Acceptance criteria:**
- [ ] Hari ke-8 menampilkan halaman upgrade
- [ ] Dua klaim trial berturut-turut pada hari yang sama tidak melewati 50 lagu
- [ ] `youtube_channel_id` yang sama tidak mendapat trial kedua

**Verification:**
- [ ] `npm run test:unit -- trial` lulus dengan jam simulasi
- [ ] Manual: ubah `trial_ends_at` ke masa lalu, buka halaman transfer, lihat upgrade

**Dependencies:** Task 2, Task 9
**Files likely touched:** `server/entitlement.ts`, `server/routes/trial.ts`, `src/lib/components/TrialStatus.svelte`, `tests/trial.test.ts`
**Estimated scope:** M

### Task 11: Checkout sekali bayar dan webhook entitlement

**Description:** Halaman checkout menampilkan Rp50.000 untuk paket 100 lagu dan **hanya QRIS**, dengan webhook payment gateway yang membuka kuota 100 lagu hanya setelah signature terverifikasi.

**Acceptance criteria:**
- [ ] Checkout menampilkan Rp50.000 untuk 100 lagu, bukan rentang harga atau paket lain
- [ ] Checkout hanya menampilkan QRIS; VA, kartu, e-wallet, dan minimarket tidak ditawarkan
- [ ] Webhook tanpa signature valid tidak mengubah entitlement
- [ ] Webhook yang sama diproses dua kali tidak menambah kuota dua kali
- [ ] Webhook sukses membuka tepat 100 lagu entitlement (bukan unlimited)
- [ ] Payment customer ID hanya disimpan untuk akun yang sudah membayar

**Verification:**
- [ ] `npm run test:unit -- webhook` lulus untuk signature invalid, duplikat, dan sukses, termasuk jumlah kuota 100
- [ ] Manual: sandbox payment QRIS sukses → kuota 100 lagu muncul di akun

**Dependencies:** Task 10
**Files likely touched:** `server/payments/midtrans.ts`, `server/routes/webhook.ts`, `src/routes/checkout/+page.svelte`, `tests/webhook.test.ts`
**Estimated scope:** M

### Task 12: Antrean prioritas dan reset 00.15 PT

**Description:** Counter kuota global memakai bucket yang berganti 15 menit setelah tengah malam Pacific Time. Job berbayar diproses lebih dulu daripada trial.

**Acceptance criteria:**
- [ ] Bucket berganti pukul 00.15 PT, bukan 00.00, dan ditampilkan dalam WIB di UI
- [ ] Job trial tidak mendahului job berbayar dalam antrean yang sama
- [ ] Reservasi kuota memakai `SELECT ... FOR UPDATE` sehingga dua worker tidak mengambil jatah yang sama

**Verification:**
- [ ] `npm run test:unit -- quota-queue` lulus dengan simulasi timezone dan urutan antrean
- [ ] Manual: ubah jam sistem pengujian ke 00.10 PT dan 00.16 PT, amati perubahan bucket

**Dependencies:** Task 6, Task 10, Task 11
**Files likely touched:** `server/quota-queue.ts`, `supabase/migrations/0003_quota_bucket.sql`, `src/lib/components/QuotaNotice.svelte`, `tests/quota-queue.test.ts`
**Estimated scope:** M

### Task 13: Laporan akhir dan riwayat

**Description:** Tampilkan jumlah lagu berhasil, skipped, failed, dan tautan playlist; simpan riwayat per akun.

**Acceptance criteria:**
- [ ] Laporan menampilkan angka yang sama dengan status di database
- [ ] Riwayat hanya bisa dibaca oleh pemiliknya
- [ ] Skor tetap berlabel "dihitung aplikasi" di halaman riwayat

**Verification:**
- [ ] `npm run test:unit -- history` lulus
- [ ] Manual: selesaikan satu transfer lalu buka riwayat

**Dependencies:** Task 9
**Files likely touched:** `server/routes/history.ts`, `src/routes/history/+page.svelte`, `src/lib/components/TransferReport.svelte`, `tests/history.test.ts`
**Estimated scope:** S

### Checkpoint: Monetisasi
- [ ] Trial berhenti tepat setelah 7 hari; transfer yang berjalan tetap selesai
- [ ] Webhook invalid tidak pernah membuka entitlement
- [ ] Dua klik bersamaan tidak bisa melewati batas 50 lagu/hari

---

## Phase 3: Kepatuhan dan peluncuran

### Task 14: Privacy, atribusi, dan penghapusan data

**Description:** Halaman privacy policy, tautan YouTube Terms/Google Privacy/security settings, dan tombol revoke + hapus data sesuai III.A dan III.D.2.c.

**Acceptance criteria:**
- [ ] Halaman checkout dan transfer menampilkan tautan yang diwajibkan YouTube
- [ ] Tombol hapus data mencabut token dan menghapus data dalam 7/30 hari
- [ ] Tidak ada narasi "bayar untuk mencari video YouTube"

**Verification:**
- [ ] `npm run test:unit -- privacy` lulus
- [ ] Manual: klik hapus data, pastikan token dicabut dan baris entitlement dihapus sesuai jadwal

**Dependencies:** Task 5, Task 11
**Files likely touched:** `src/routes/privacy/+page.svelte`, `src/lib/components/YouTubeAttribution.svelte`, `server/routes/delete-account.ts`, `tests/privacy.test.ts`
**Estimated scope:** M

### Task 15: Observability dasar

**Description:** Log pemakaian kuota, error Spotify/YouTube, status job, dan webhook payment tanpa mencatat token atau data pribadi.

**Acceptance criteria:**
- [ ] Setiap `search.list` tercatat dengan job ID dan bucket hari
- [ ] Log error menyertakan `error.code` tanpa stack trace di response
- [ ] Tidak ada token, email lengkap, atau payment secret di log

**Verification:**
- [ ] `npm run test:unit -- observability` lulus
- [ ] Manual: jalankan satu transfer, baca log, pastikan tidak ada rahasia

**Dependencies:** Task 9, Task 11
**Files likely touched:** `server/observability.ts`, `server/middleware/logger.ts`, `tests/observability.test.ts`
**Estimated scope:** S

### Task 16: Deploy dan smoke test produksi

**Description:** Deploy frontend dan backend, pasang custom SMTP, konfigurasi domain `.site`, dan jalankan smoke test di produksi dengan akun nyata. Jalur awal: Supabase Free + Resend Free + Fly.io 256 MB. Jalur scaling: VPS 4 GB/2 core dengan **Netcup VPS 500 G12.5 atau RackNerd promo tahunan sebagai jalur utama**; **Hetzner CPX22 fallback** saat stok tersedia. Supabase Pro bukan jalur utama.

**Acceptance criteria:**
- [ ] Custom SMTP terpasang dan email verifikasi terkirim ke alamat di luar organisasi Supabase
- [ ] Domain produksi dan callback OAuth memakai `.site` (mis. `sontrail.site`)
- [ ] Smoke test produksi: daftar → bayar sandbox QRIS → transfer 10 lagu selesai
- [ ] Rollback path terdokumentasi sebelum deploy
- [ ] Jika self-host dipakai: HTTPS via Caddy/Nginx + Let's Encrypt aktif, `API_EXTERNAL_URL` memakai HTTPS, `SMTP_*` terkonfigurasi, dan `pg_dump` berkala dijadwalkan
- [ ] Jika self-host dipakai: `GOTRUE_SECURITY_CAPTCHA_ENABLED`, `GOTRUE_SECURITY_CAPTCHA_PROVIDER`, `GOTRUE_SECURITY_CAPTCHA_SECRET`, `GOTRUE_SECURITY_CAPTCHA_TIMEOUT`, serta `GOTRUE_EXTERNAL_GOOGLE_ENABLED`, `GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID`, `GOTRUE_EXTERNAL_GOOGLE_SECRET`, dan `GOTRUE_EXTERNAL_GOOGLE_REDIRECT_URI` terisi
- [ ] Jika self-host dipakai: service Realtime, Storage, imgproxy, dan Edge Functions tidak dijalankan bila tidak diperlukan

**Verification:**
- [ ] `npm run build`, `npm run lint`, `npm run test:unit`, `npm run test:e2e` lulus
- [ ] Manual: buka domain produksi `.site` di browser dan jalankan alur smoke test
- [ ] Manual self-host: `curl -I https://<domain.site>/auth/v1/` mengembalikan 401, bukan sertifikat invalid

**Dependencies:** Task 14, Task 15
**Files likely touched:** `.github/workflows/ci.yml`, `Dockerfile`, `README.md`, `tests/smoke.spec.ts`
**Estimated scope:** M

### Checkpoint: Complete
- [ ] Semua acceptance criteria task terpenuhi
- [ ] Definition of Done terpenuhi untuk setiap task
- [ ] User menyetujui hasil sebelum publikasi

---

## Catatan urutan

Task 1–3 adalah fondasi dan harus berurutan. Task 4–9 membentuk satu alur transfer utuh. Task 10–13 menambah uang dan kuota. Task 14–16 baru boleh setelah alur inti stabil. Checkpoint setelah setiap phase wajib diverifikasi sebelum lanjut.

## Risiko yang sudah diwakili task

- Kuota 100 `search.list`/hari → Task 6, Task 12
- Penyalahgunaan trial → Task 2, Task 3, Task 5, Task 10
- Webhook dipalsukan → Task 11
- Kepatuhan YouTube → Task 7, Task 14
- Supabase email 2/jam → Task 1, Task 3, Task 16
