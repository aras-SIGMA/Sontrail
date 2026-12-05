# PRD 01 — Fondasi dan Identitas Akun

> Bagian dari seri PRD Sontrail. Cakupan: Phase 0 dari `tasks/plan.md` (Task 1–3).
> Sumber: `docs/ideas/playlist-transfer.md`, `tasks/plan.md`, `tasks/todo.md`.
> Disusun 2026-12-05 dari konteks yang sudah disepakati, tanpa wawancara baru.

## Problem Statement

Sebelum transfer playlist bisa dijual, sistem perlu fondasi yang bisa dipercaya: konfigurasi yang gagal keras saat tidak lengkap, skema data yang menjaga kepemilikan setiap baris, dan akun website yang bisa dipakai orang untuk mencoba dan nanti membayar. Tanpa ini, entitlement, kuota, dan riwayat tidak punya pemilik yang jelas, dan kesalahan konfigurasi baru ketahuan di produksi.

Dari sisi pengguna: mereka ingin mendaftar dan masuk dengan email, mendapat email verifikasi yang benar-benar sampai, dan tidak melihat pesan error yang menyesatkan ketika layanan email sedang penuh.

## Solution

Produk memakai Supabase (Postgres + Auth) sebagai satu-satunya backend. Aplikasi gagal di boot bila konfigurasi wajib kosong, sehingga tidak ada state "setengah jadi". Skema Postgres dibuat lewat migrasi yang bisa dijalankan ulang dengan aman, dengan Row Level Security aktif untuk semua tabel yang diekspos. Registrasi memakai email dengan konfirmasi wajib, CAPTCHA, dan custom SMTP sebelum publik.

Perilaku email rate-limit dibedakan secara eksplisit: hanya `over_email_send_rate_limit` dan `over_request_rate_limit` yang menampilkan pesan "layanan sedang penuh"; `email_address_not_authorized` bukan kasus penuh melainkan ditangani dengan custom SMTP. Sesi yang sudah login tidak pernah menampilkan pesan tersebut saat memakai fitur, karena tidak ada email yang dikirim pada jalur itu.

## User Stories

1. Sebagai calon pengguna, saya ingin mendaftar dengan email agar memiliki akun yang menyimpan progres dan entitlement saya.
2. Sebagai calon pengguna, saya ingin menerima email verifikasi agar saya yakin akun saya benar-benar aktif.
3. Sebagai pengguna, saya ingin masuk dan keluar dengan andal agar saya bisa kembali ke progres transfer saya kapan saja.
4. Sebagai pengguna, saya ingin pesan error yang ramah dan jujur ketika email tertunda agar saya tahu harus menunggu atau menghubungi dukungan.
5. Sebagai pengguna yang sudah login, saya ingin tetap bisa memakai fitur meski layanan email penuh agar sesi saya tidak terganggu oleh masalah yang tidak relevan.
6. Sebagai operator, saya ingin aplikasi menolak start saat variabel wajib kosong agar saya tidak menjalankan sistem dengan kredensial setengah.
7. Sebagai operator, saya ingin template environment berisi placeholder agar tidak ada rahasia yang masuk ke repo.
8. Sebagai pengembang, saya ingin migrasi bisa dijalankan ulang agar alur kerja local dan produksi tidak diverge.
9. Sebagai pengguna, saya ingin hanya bisa melihat data saya sendiri agar riwayat dan entitlement saya tidak bocor ke akun lain.
10. Sebagai operator, saya ingin service_role hanya dipakai di server agar penyerang tidak bisa memakai kunci itu lewat browser.
11. Sebagai pengguna, saya ingin kanal YouTube saya hanya terikat ke satu akun agar tidak ada klaim ganda atas satu entitlement.
12. Sebagai operator, saya ingin CAPTCHA aktif di daftar, masuk, dan reset agar pendaftaran otomatis tidak murah.
13. Sebagai pengguna, saya ingin tombol "Coba lagi" dengan jeda, bukan retry otomatis cepat, agar saya tidak mengganggu layanan lebih parah.
14. Sebagai pengembang, saya ingin konvensi perintah yang jelas (`npm run dev`, `build`, `lint`, `test:unit`, `test:e2e`) agar semua task berikutnya punya pintu masuk yang sama.
15. Sebagai pengguna, saya ingin email verifikasi dikirim lewat SMTP sendiri agar alamat di luar organisasi Supabase tetap menerima email.

## Implementation Decisions

- Supabase adalah satu-satunya backend: Auth, Postgres, RLS. Tidak ada MySQL dan tidak ada database kedua di MVP.
- Tahap MVP memakai Supabase Free tanpa Docker. Self-host baru dipertimbangkan saat server sendiri diperlukan.
- Environment template memuat placeholder untuk semua kredensial: Supabase, Spotify, YouTube, dan payment gateway. Tidak ada nilai asli di repo.
- Boot validation bersifat fail-closed: jika variabel wajib kosong, proses menolak start dan menyebut nama variabel yang kurang.
- Migrasi awal mencakup tabel profil, entitlement, koneksi platform, job transfer, lagu sumber, kandidat, cache pencarian, dan counter kuota harian.
- RLS aktif untuk semua tabel yang diekspos. Policy membatasi `auth.uid()` ke baris milik sendiri; `anon` tidak punya grant. Counter global dan webhook memakai `service_role` yang tidak pernah dikirim ke client.
- `youtube_channel_id` memiliki constraint unik di tabel entitlement/koneksi. Ini aturan aplikasi, bukan fitur Google.
- Otorisasi tidak disimpan di `user_metadata` karena field itu bisa diubah pengguna.
- Konfirmasi email tidak boleh dimatikan (`enable_confirmations` tetap aktif). CAPTCHA memakai hCaptcha atau Cloudflare Turnstile lewat opsi token saat daftar.
- Pesan rate-limit dipilih dari `error.code`, bukan dari pencocokan teks pesan. Dua kode yang memakai pesan "penuh" adalah `over_email_send_rate_limit` dan `over_request_rate_limit`.
- Teks yang disetujui untuk pengguna sudah login: "Layanan email sedang penuh. Sesi login Anda tetap aktif dan tidak perlu diulang. Silakan tunggu sebentar lalu coba lagi." Untuk pengguna belum login: "Layanan sedang penuh. Proses auth Anda tetap bisa dilanjutkan, tetapi email verifikasi tertunda. Silakan tunggu sebentar lalu coba lagi."
- Custom SMTP dipasang sebelum publik agar email bawaan yang membatasi 2 email/jam tidak menjadi hambatan verifikasi.
- Untuk self-host, konfigurasi Auth memakai `GOTRUE_EXTERNAL_GOOGLE_ENABLED`, `GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID`, `GOTRUE_EXTERNAL_GOOGLE_SECRET`, `GOTRUE_EXTERNAL_GOOGLE_REDIRECT_URI`, `GOTRUE_SECURITY_CAPTCHA_ENABLED`, `GOTRUE_SECURITY_CAPTCHA_PROVIDER`, `GOTRUE_SECURITY_CAPTCHA_SECRET`, `GOTRUE_SECURITY_CAPTCHA_TIMEOUT`, dan `SMTP_*`, dengan `API_EXTERNAL_URL` memakai HTTPS domain `.site`.

## Testing Decisions

Test yang baik memverifikasi perilaku yang bisa dilihat pemanggil: status HTTP, pesan yang tampil, baris yang diizinkan atau ditolak, dan kegagalan boot. Tidak boleh menguji detail implementasi seperti bentuk internal fungsi.

Seam yang disepakati untuk PRD ini berada di boundary HTTP/config dan di boundary database RLS:

- Boundary konfigurasi: boot tanpa variabel wajib menolak start dan menyebut nama variabel.
- Boundary HTTP: `GET /health` mengembalikan 200; simulasi 429 pada signup menampilkan teks yang disetujui.
- Boundary pemetaan error: `over_email_send_rate_limit` dan `over_request_rate_limit` memakai pesan penuh; `email_address_not_authorized` tidak memakai pesan itu.
- Boundary RLS: deny untuk `anon`, deny untuk user lain, allow untuk owner dengan `returning`.
- Boundary data: constraint unik `youtube_channel_id` menolak klaim kedua.
- Migrasi dapat dijalankan ulang tanpa error dan diverifikasi dengan test database.

Prior art: belum ada test suite; konvensi test dibentuk di task pertama lewat `npm run test:unit`.

## Out of Scope

- OAuth Spotify dan Google serta alur transfer (PRD 02).
- Trial berbayar, checkout, webhook, dan antrean kuota (PRD 03).
- Privacy policy, atribusi, dan hapus data (PRD 04).
- Deploy produksi, observability, dan scaling self-host (PRD 05).
- Redis/BullMQ, progress realtime, aplikasi mobile, multi-platform, langganan bulanan.

## Further Notes

- Konvensi perintah dibentuk di sini dan dipakai semua PRD: `npm run dev`, `npm run build`, `npm run lint`, `npm run test:unit`, `npm run test:e2e`.
- Definition of Done berlaku global dari `tasks/todo.md`: kode diverifikasi saat runtime, perilaku baru punya test yang gagal sebelum perubahan, tidak ada regresi, error path ditangani, tidak ada debug output, rahasia tidak masuk repo/log/response, dan manusia menyetujui sebelum merge/deploy.
- Status dokumen: rencana, bukan kode. Belum ada `package.json`, migrasi, atau test suite di repo.
