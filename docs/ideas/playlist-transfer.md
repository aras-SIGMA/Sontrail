# Sontrail — Playlist Transfer Berbayar untuk Publik

## Problem Statement

How might we menawarkan transfer playlist Spotify → YouTube ke publik dengan harga Rp50.000 sekali bayar untuk 100 lagu yang terasa lebih terjangkau dari kompetitor, sambil tetap jujur bahwa kapasitas harian satu project YouTube hanya cukup untuk sekitar satu transfer 100 lagu per hari?

## Recommended Direction

Produk dijual **terbuka ke publik** dengan model **sekali bayar (lifetime) + kuota transfer tetap**. Pembeli mendapat hak untuk sejumlah transfer/lagu tertentu, bukan hak tanpa batas. Keputusan harga (2026-12-05): **Rp50.000 sekali bayar untuk paket 100 lagu** — di bawah paket berlangganan kompetitor, tanpa menjanjikan kapasitas yang tidak bisa dipenuhi. Satu paket memakai seluruh jatah cari harian, jadi satu pembelian baru per hari sebelum antrean.

Karena ada pembayaran, produk kini memerlukan **akun website** (email; payment customer ID hanya untuk akun yang sudah membeli) untuk entitlement, kwitansi, dan dukungan. Identitas YouTube tetap dipakai sebagai identitas transfer seperti di PRD, tetapi tidak lagi menjadi satu-satunya identitas. Narasinya berubah dari "tanpa akun" menjadi: **"coba dulu 50 lagu/hari, lalu sekali bayar untuk sisanya — hasil bisa diperiksa, progres tidak hilang, kuota jelas di depan."**

Kuota transfer yang dibeli **bukan** kuota Google API tambahan dan tidak menaikkan batas project. Ia adalah pembatasan layanan di database. Batas nyata Google tetap 100 `search.list`/hari dan 10.000 unit combined/hari untuk seluruh pelanggan digabung. Counter anggaran harian di Supabase (Postgres) wajib ada sejak hari pertama: ketika jatah harian habis, transfer masuk antrean dan pengguna diberi tahu kapan dilanjutkan.

Reset memakai **jeda 15 menit**: kunci hari berganti 15 menit setelah tengah malam Pacific Time, bukan tepat 00.00. Tujuannya supaya kita tidak mulai membelanjakan jatah baru sebelum kuota Google benar-benar segar. Dokumentasi Google hanya menyatakan *"Daily quotas reset at midnight Pacific Time (PT)"* — jeda ini adalah margin rekayasa kita, bukan perilaku resmi yang terdokumentasi.

Gunakan Supabase (Postgres) sebagai sumber status, entitlement, dan counter kuota. Tetap tunda Redis/BullMQ sampai antrean benar-benar melebihi kapasitas satu worker; untuk tahap awal, status per baris di Postgres + polling sudah cukup.

### Alternatif backend & host

Perbandingan harga per 2026-12-05. Konversi memakai kurs USD/IDR 18.416,95 dan EUR/IDR 19.935,38 ([exchange rate API](https://open.er-api.com/v6/latest/USD), update 05 Dec 2026 00:02 UTC).

| Opsi | Biaya | Catatan dari dokumentasi resmi | Cocok? |
|---|---:|---|---|
| Supabase Free | $0 | 500 MB DB, 50.000 MAU, API unlimited; *"Free projects are paused after 1 week of inactivity"*; custom SMTP tersedia ([pricing](https://supabase.com/pricing)) | **Paling cocok untuk MVP** — pause hanya setelah 1 minggu tidak aktif; 500 MB/50.000 MAU jauh di atas kebutuhan 100 pencarian/hari |
| Supabase Pro | $25/bln ≈ Rp460.424 | 8 GB disk, backup 7 hari, tidak pernah pause ([pricing](https://supabase.com/pricing)) | Bukan jalur scaling yang dipilih: VPS 4 GB/2 core (Netcup/RackNerd; Hetzner CPX22 fallback) lebih murah dan server yang sama dipakai Express |
| Cloudflare Workers Free + D1 | $0 | Workers 100.000 request/hari, 10 ms CPU/invocation; D1 5 juta baris dibaca/hari, 100.000 baris ditulis/hari, 5 GB, 10 database ([pricing](https://developers.cloudflare.com/workers/platform/pricing/)) | Alternatif murah, tapi OAuth + antrean perlu diuji; kartu kredit untuk free plan belum saya verifikasi |
| Fly.io Free | $0 dengan $5 credit/bln, **kartu kredit wajib** | Machine shared 256 MB $2,19/bln ≈ Rp40rb; 512 MB $4,39 ≈ Rp81rb; Managed Postgres Developer $4/bln ≈ Rp74rb dan pause setelah 15 menit tanpa klien ([pricing](https://fly.io/pricing/)) | 256 MB masuk budget, tapi Postgres menambah biaya; tidak setara Supabase Auth |
| Hetzner CX23 | €5,99/bln ≈ Rp119.413 | 2 vCPU / 4 GB / 40 GB NVMe; halaman resmi menandai *"not available"* ([cost-optimized](https://www.hetzner.com/cloud/cost-optimized/)) | Memenuhi minimum self-host Supabase, tapi persis di batas minimum dan sedang tidak tersedia |
| Hetzner CPX22 | €16,99/bln ≈ Rp338.702 (Helsinki) | 2 vCPU / 4 GB / 80 GB NVMe; halaman resmi menandai *"This product is currently unavailable. Please check back later."* ([regular performance](https://www.hetzner.com/cloud/regular-performance/)); minimum self-host Supabase 4 GB/2 core/40 GB, rekomendasi 8 GB+/4 core+/80 GB+ ([self-hosting](https://supabase.com/docs/guides/self-hosting/docker)) | **Fallback**, bukan jalur utama — stok terbatas dan harga CPX22 naik ke ~€19,49/bln; satu server bisa menjalankan Supabase + Express |
| Netcup VPS 500 G12.5 | ~€6,40–7,50/bln ≈ Rp127.586–149.515 | 2 vCore / 4 GB RAM / 64 GB SSD dengan kontrak (data terbaru proyek) | **Jalur scaling utama** — masuk target Rp100–150rb/bln dan memenuhi minimum self-host Supabase |
| RackNerd promo tahunan | ~$30–60/thn ≈ Rp552.508–1.105.017/thn ≈ Rp46.042–92.085/bln | VPS promo tahunan (data terbaru proyek) | **Jalur scaling utama** — paling murah, tetapi perlu cek stok promo saat eksekusi |
| Netlify Free | $0 | Domain sendiri, 300 credit/bln, 1 concurrent build ([pricing](https://www.netlify.com/pricing/)) | Frontend/hosting statis saja, bukan backend transfer |
| Oracle Cloud Always Free | belum diverifikasi | Halaman resmi mengembalikan HTTP 403 saat diakses | Jangan dipakai sebagai dasar keputusan sebelum dicek manual |

Kesimpulan (2026-12-05): **Supabase Free (tanpa Docker) untuk MVP**, lalu self-host (Docker Compose) di VPS 4 GB/2 core saat server sendiri diperlukan. Selama ada aktivitas harian, Free tidak di-pause dan biayanya Rp0; 500 MB/50.000 MAU jauh di atas beban 100 pencarian/hari. Untuk jalur scaling di kisaran Rp100–150rb/bln, **Netcup VPS 500 G12.5** (~€6,40–€7,50/bln dengan kontrak) atau **RackNerd** (~$30–$60/thn promo) menjadi jalur utama karena Hetzner CPX22/CX23 sedang terbatas dan harga CPX22 naik ke ~€19,49/bln; CPX22 tetap fallback. Jeda reset 15 menit dan custom SMTP tetap diperlukan di jalur mana pun.

### Free trial: 7 hari, 50 lagu/hari per pengguna

Keputusan pengguna (2026-12-05): trial **berhenti setelah 7 hari**, bukan free tier permanen. Masa trial dihitung sejak email terverifikasi. Setelah habis, akun melihat halaman upgrade; transfer yang sudah berjalan sebelum masa trial berakhir tetap diselesaikan.

Tersedia untuk akun website yang belum membeli paket. Batas trial dihitung **per akun per hari** (kunci hari berganti 15 menit setelah tengah malam Pacific Time — lihat jeda reset di atas), maksimal **50 lagu yang diproses/hari** — satu transfer 50 lagu atau dua transfer 25 lagu. Sisa kuota trial tidak dikumpulkan ke hari berikutnya. Setelah 50 lagu terpakai dalam sehari, pengguna melihat halaman upgrade; transfer yang masih berjalan tetap selesai.

Batas ini **bukan** penambahan kuota Google: jatah global tetap 100 `search.list`/hari untuk semua pengguna trial + berbayar digabung. Karena itu 2 trial aktif sudah memakai seluruh jatah pencarian harian. Trial sengaja lebih kecil dari paket berbayar supaya alasan upgrade jelas, dan tetap perlu counter harian global + antrean yang sama seperti pengguna berbayar. Antrean memprioritaskan akun berbayar: trial baru diproses setelah antrean berbayar kosong, supaya pengguna gratis tidak menggeser pembeli. Cache hasil ≤30 hari dipakai untuk mengurangi pemakaian `search.list` pada lagu yang sudah pernah dicari.

### Anti-penyalahgunaan trial (rekomendasi, belum final)

Google tidak mengenal akun kita, jadi email baru tidak mahal bagi penyerang. Tumpukan kontrol ini menurunkan penyalahgunaan tanpa menjanjikan mustahil:

1. **Konfirmasi email wajib.** [Supabase Password-based Auth](https://supabase.com/docs/guides/auth/passwords): *"On hosted Supabase projects, this is true by default."* Jangan matikan `enable_confirmations`. Catatan praktis: *"The service has a rate limit of 2 emails per hour"* untuk email bawaan — sebelum publik, pasang custom SMTP, kalau tidak verifikasi akan macet.
2. **CAPTCHA di signup/signin/reset.** [Supabase Auth CAPTCHA](https://supabase.com/docs/guides/auth/auth-captcha) mendukung hCaptcha dan Cloudflare Turnstile: aktifkan di Dashboard → Auth → *Bot and Abuse Protection*, lalu kirim `options: { captchaToken }` lewat `supabase.auth.signUp()`.
3. **Rate limit bawaan Supabase.** [Auth rate limits](https://supabase.com/docs/guides/auth/rate-limits): signup/signin *"Defaults to 30 requests per 5 minutes"* per IP; konfirmasi signup dan OTP *"Defaults to a 60 seconds window before a new request is allowed for the same user"*; token endpoint 150/5 menit per IP. Semua bisa diubah, tapi ini bukan pengganti kontrol di aplikasi.
4. **Satu entitlement per kanal YouTube terverifikasi.** Karena PRD sudah memakai YouTube OAuth, ikatkan trial dan paket ke `youtube_channel_id` dengan `UNIQUE` di database — bukan ke email saja. Membuat kanal YouTube jauh lebih mahal daripada membuat email. Ini aturan kita, bukan fitur Google.
5. **RLS + service_role hanya di server.** [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security): aktifkan RLS, *"revoke all on table ... from anon, authenticated"*, lalu policy `to authenticated using ((select auth.uid()) = user_id)`. Counter global dan webhook pembayaran diakses hanya lewat `service_role`, yang *"bypasses RLS, so keep it server-side"*. Jangan taruh authorization di `user_metadata` — docs menyebut field itu bisa diubah pengguna.
6. **Reservasi kuota anti-race.** Gunakan `select ... for update` pada baris counter; [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html): *"the SELECT statement locks the selected rows against concurrent updates."* Tanpa ini, dua klik bersamaan bisa lolos dari batas 50.
7. **Deteksi, bukan hanya pencegahan.** Catat domain email, IP, dan jumlah akun yang memakai trial penuh berulang hari. Flag untuk review manual sebelum membuka pendaftaran luas.

Ini **mengurangi** penyalahgunaan, bukan menghapuskannya: penyerang dengan banyak kanal YouTube tetap bisa memutar batas. Itu sebabnya peluncuran bertahap (invite → waitlist → publik) lebih aman daripada langsung terbuka.

### Pesan saat email Supabase sedang penuh

Fakta yang perlu dibedakan: batas *"2 emails per hour with the built-in email provider"* ([Auth rate limits](https://supabase.com/docs/guides/auth/rate-limits)) hanya berlaku untuk **email yang dikirim Supabase Auth** (konfirmasi daftar, reset password, magic link/OTP). **Sesi pengguna yang sudah login tidak terpengaruh** — tidak ada email yang dikirim saat mereka memakai fitur, jadi tidak perlu menampilkan pesan error untuk pemakaian normal.

Ketika limit email terkena, Supabase mengembalikan kode `over_email_send_rate_limit`: *"Too many emails have been sent to this email address. Ask the user to wait a while before trying again."* ([Auth error codes](https://supabase.com/docs/guides/auth/debugging/error-codes)). Kode mentah dan `429` tidak pernah ditampilkan ke pengguna.

Teks UI yang dipakai:

- **Pengguna sudah login** (mis. menekan "kirim ulang verifikasi"):
  > Layanan email sedang penuh. Sesi login Anda tetap aktif dan tidak perlu diulang. Silakan tunggu sebentar lalu coba lagi.
- **Pengguna belum login / sedang daftar**:
  > Layanan sedang penuh. Proses auth Anda tetap bisa dilanjutkan, tetapi email verifikasi tertunda. Silakan tunggu sebentar lalu coba lagi.

Aturan implementasi:

1. Cek `error.code`, bukan string pesan — [best practice Supabase](https://supabase.com/docs/guides/auth/debugging/error-codes): *"Always use `error.code` and `error.name` to identify errors, not string matching on error messages."*
2. Hanya `over_email_send_rate_limit` dan `over_request_rate_limit` yang memakai pesan di atas. `email_address_not_authorized` (default SMTP hanya mengirim ke member organisasi) **bukan** "layanan penuh" — itu ditangani dengan memasang custom SMTP.
3. Jangan retry cepat otomatis; tampilkan tombol "Coba lagi" dengan jeda, karena limit ini hanya pulih dengan waktu atau custom SMTP.
4. Pasang custom SMTP sebelum publik supaya pesan ini jarang muncul.

### Mengapa arah ini dipilih

- Pengguna nyata sudah ada (3+ orang), dan mereka memakai aplikasi transfer lain yang mereka anggap berbayar. Mereka sudah mau membayar untuk masalah ini — sekarang pertanyaannya apakah mereka mau membayar **produk ini**.
- Harga kompetitor: [Soundiiz](https://soundiiz.com/pricing) €39/tahun atau €5/bulan dan memberi 200 lagu per playlist gratis; [Tune My Music](https://www.tunemymusic.com/) memberi 500 lagu gratis. Harga Rp50.000 sekali bayar untuk 100 lagu masuk di bawahnya, tetapi diferensiasi utamanya bukan harga melainkan **review + progres yang jujur + kuota yang transparan**.
- YouTube mengizinkan aplikasi dijual: [Developer Policies III.G.2](https://developers.google.com/youtube/terms/developer-policies) mencantumkan *"Selling an API Client"* sebagai permitted action. Yang dilarang adalah menjual akses ke API Services-nya (III.G.1) — jadi jangan pernah memasarkan "kuota YouTube tanpa batas".
- Spotify mengizinkan komersial untuk aplikasi non-streaming: [Developer Policy IV.3](https://developer.spotify.com/policy) mencantumkan *"the sale of, or sale of access to, a Non-Streaming SDA"*. Aplikasi ini hanya membaca metadata playlist, tidak streaming audio.
- [YouTube ToS §15](https://developers.google.com/youtube/terms/api-services-terms-of-service): *"You and your API Client(s) will not, and will not attempt to, exceed or circumvent use or quota restrictions."* Membayar pengguna tidak mengubah kewajiban ini.

## Kapasitas & Ekonomi Kuota

Sumber angka: [YouTube Data API quota calculator](https://developers.google.com/youtube/data/determine_quota_cost) — *"Projects that enable the YouTube Data API have a default quota allocation of 100 `search.list` calls ... and 10,000 units per day combined for all other endpoints."* `search.list` = 1 call per lagu; `playlistItems.insert` = 50 unit; `playlists.insert` = 50 unit.

| Sumber daya | Batas harian (satu project, semua pelanggan) | Dampak |
|---|---:|---|
| `search.list` | 100 call = 100 lagu baru | Pembatas paling ketat |
| `playlistItems.insert` | (10.000 − 50) ÷ 50 = 199 lagu | Tidak boleh lupa 50 unit untuk `playlists.insert` |
| Satu paket 100 lagu | 100% jatah cari + 5.000 unit | Satu paket baru per hari, lalu antrean |
| Satu transfer 90 lagu | 90% jatah cari + 4.500 unit | ≈ satu transfer besar per hari |

Artinya dengan kuota default, seluruh platform hanya melayani **~1–2 transfer 90 lagu per hari** atau **satu paket 100 lagu per hari**, berapa pun jumlah pembeli. Itulah sebabnya kuota dijual tetap, bukan tanpa batas. Jatah 100 `search.list` dan 10.000 unit adalah dua bucket terpisah ([Quota Calculator](https://developers.google.com/youtube/data/determine_quota_cost): *"The `search.list` and `videos.insert` methods have their own quota buckets."*).

Implikasi ekonomi:

- Rp50.000 × 199 lagu ≈ Rp9,95 juta nilai transfer per hari pada kapasitas penuh jika seluruh jatah penambahan terpakai. Angka ini **bukan pendapatan yang dijamin** — dengan paket 100 lagu, batas nyata pendapatan kotor adalah 1 paket/hari ≈ Rp1,5 juta/bulan, sebelum biaya hosting/maintenance dikurangkan.
- Pendapatan sekali bayar + biaya kuota berulang = margin bisa habis bila pelanggan lama terus aktif. Karena itu paket dijual per kuota transfer, dan kuota extension resmi tetap menjadi jalur saat permintaan naik.
- Jalur resmi kenaikan kuota: [API Compliance Audit](https://support.google.com/youtube/contact/yt_api_form). [Developer Policies III.3](https://developers.google.com/youtube/terms/developer-policies): *"you can apply for a quota extension by completing an API Compliance Audit where you must specify the use case"* dan *"you must use the additional quota granted only for the approved use case."* Spotify punya jalur serupa di [Policy VII.3](https://developer.spotify.com/policy), dengan catatan *"Spotify makes no promise or guarantee that such extended access request will be approved."*

### Harga final & biaya

Keputusan: **paket 100 lagu, Rp50.000 sekali bayar**. Karena jatah cari harian penuh dipakai satu paket, N pembelian baru berarti antrean sampai N hari (tanpa cache); antrean berbayar didahulukan dan trial baru diproses setelah antrean berbayar kosong. Cache ≤30 hari mengurangi pemakaian, tetapi tidak dijadikan janji kapasitas.

Biaya transaksi per paket Rp50.000, dari halaman resmi [Midtrans](https://midtrans.com/id/biaya) (2026-12-05):

| Metode | Tarif Midtrans | PPN 11% | Diterima bersih per paket |
|---|---:|---|---:|
| QRIS | 0,7% (PPN termasuk) | sudah termasuk | **Rp49.650** |
| GoPay | 2% (PPN termasuk) | sudah termasuk | Rp49.000 |
| VA bank | Rp4.000–5.000 | tambah 11% → Rp4.440–5.550 | Rp45.560–44.450 |
| Kartu | 2,9% + Rp2.000 | tambah 11% → Rp3.829,50 | Rp46.170,50 |

Halaman Midtrans menampilkan biaya VA Rp4.000 di satu bagian dan Rp5.000 di bagian lain, jadi angka di atas memakai rentang, bukan memilih salah satu. Catatan resminya: *"Semua biaya transaksi tidak termasuk PPN, kecuali untuk QRIS, GoPay, dan ShopeePay"*, serta *"Biaya yang berbeda akan berlaku untuk perusahaan gaming & produk digital"*. Keputusan produk: **checkout hanya menyediakan QRIS** (tarif reguler 0,7% sudah termasuk PPN; tarif final untuk kategori produk digital tetap perlu dikonfirmasi ke Midtrans saat aktivasi akun merchant). Domain produksi akan menggunakan ekstensi **`.site`**.

Biaya tetap bulanan dengan kurs USD/IDR 18.416,95 dan EUR/IDR 19.935,38 ([exchange rate API](https://open.er-api.com/v6/latest/USD), 05 Dec 2026):

| Jalur | Komponen | Biaya/bulan | Break-even (QRIS Rp49.650/paket) |
|---|---|---|---:|
| Awal (dipilih) | Supabase Free + Resend Free + Fly.io 256 MB + domain `.site` | **Rp58.583*** | 1,2 paket |
| Self-host Netcup (utama) | Netcup VPS 500 G12.5 + domain `.site`; satu server menjalankan Supabase + Express | **Rp145.836–167.765*** | 2,9–3,4 paket |
| Self-host RackNerd (utama) | RackNerd promo tahunan + domain `.site`; satu server menjalankan Supabase + Express | **Rp64.292–110.335*** | 1,3–2,2 paket |
| Self-host Hetzner (fallback) | CPX22 + domain `.site` | **Rp356.952*** | 7,2 paket |
| Managed Pro (alternatif) | Supabase Pro + Fly.io 256 MB + domain `.site` | Rp519.007* | 10,5 paket |

\* Harga final domain `.site` belum tercantum di dokumen ini. Angka di atas memakai asumsi sementara Rp18.250/bulan (angka lama `.com`) supaya perbandingan bisa dibaca; ganti ketika harga pendaftaran/perpanjangan `.site` diketahui dan hitung ulang semua total serta break-even. Biaya server saja: Netcup ≈ Rp127.586–149.515/bulan, RackNerd ≈ Rp46.042–92.085/bulan (konversi $30–60/tahun), CPX22 ≈ Rp338.702/bulan.

Rincian: Supabase Free $0 — pause hanya *"after 1 week of inactivity"*, jadi tidak terjadi selama ada traffic harian; 500 MB DB dan 50.000 MAU jauh di atas beban aplikasi. Resend Free $0 — 100 email/hari, 3.000 email/bulan, 3 domain, SMTP relay ([pricing](https://resend.com/pricing)). Fly.io 256 MB $2,19/bln ≈ Rp40.333 ([pricing](https://fly.io/pricing/)). Netcup VPS 500 G12.5 ~€6,40–7,50/bln ≈ Rp127.586–149.515; RackNerd promo tahunan ~$30–60/thn ≈ Rp552.508–1.105.017/thn atau Rp46.042–92.085/bln. Hetzner CX23 dan CPX22 ditandai tidak tersedia pada 2026-12-05, jadi CPX22 menjadi fallback, bukan jalur utama.

Aturan operasional: **tetap di Supabase Free selama ada aktivitas harian**, pasang custom SMTP memakai Resend Free, dan upgrade Resend Pro hanya jika verifikasi melewati 100 email/hari atau 3.000 email/bulan. Jika diputuskan perlu server sendiri, jalur utama adalah **Netcup VPS 500 G12.5 atau RackNerd**; **Hetzner CPX22 fallback** saat stok tersedia; Supabase Pro bukan jalur utama. Dibanding Pro + Fly.io seharga Rp519.007/bulan, penghematannya Rp351.242–373.171/bln untuk Netcup, Rp408.672–454.715/bln untuk RackNerd, dan Rp162.055/bln untuk CPX22 (semua memakai asumsi domain sementara di atas).

Biaya self-host yang harus ditanggung sendiri: **HTTPS wajib** lewat Caddy/Nginx + Let's Encrypt — dokumentasi [reverse proxy](https://supabase.com/docs/guides/self-hosting/self-hosted-proxy-https) menyatakan *"HTTPS is required for production self-hosted Supabase deployments"* dan sertifikat self-signed ditolak kebanyakan OAuth provider; SMTP dikonfigurasi lewat `SMTP_*` di `.env`; backup konsisten Postgres perlu `pg_dump` berkala karena backup VM bukan backup database. Realtime, Storage, imgproxy, dan Edge Functions boleh dihapus dari `docker-compose.yml` sesuai dokumentasi self-host karena semua masuk *Not Doing*. Untuk self-host, CAPTCHA memakai `GOTRUE_SECURITY_CAPTCHA_ENABLED`, `GOTRUE_SECURITY_CAPTCHA_PROVIDER`, `GOTRUE_SECURITY_CAPTCHA_SECRET`, dan `GOTRUE_SECURITY_CAPTCHA_TIMEOUT`; Google OAuth memakai `GOTRUE_EXTERNAL_GOOGLE_ENABLED`, `GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID`, `GOTRUE_EXTERNAL_GOOGLE_SECRET`, dan `GOTRUE_EXTERNAL_GOOGLE_REDIRECT_URI`, dengan `API_EXTERNAL_URL` memakai HTTPS domain `.site`.

Dengan asumsi domain sementara di atas, biaya self-host Netcup adalah **9,7–11,2%**, RackNerd **4,3–7,4%**, Hetzner **23,8%**, dan managed Pro **34,6%** dari pendapatan kotor maksimal Rp1,5 juta/bulan (1 paket/hari × 30 hari); jalur awal **3,9%**. Sebelum menambah volume di atas itu, evaluasi lagi harga atau ukuran paket — jangan biarkan margin habis tanpa keputusan.

## Kepatuhan (wajib untuk produk berbayar)

- **YouTube III.A** — tampilkan tautan [YouTube Terms](https://www.youtube.com/t/terms), minta persetujuan privacy policy sebelum fitur dipakai, sebutkan bahwa aplikasi memakai YouTube API Services, tautkan [Google Privacy Policy](https://policies.google.com/privacy), dan sertakan tautan [Google security settings](https://security.google.com/settings/security/permissions).
- **Pencabutan izin** — [III.D.2.c](https://developers.google.com/youtube/terms/developer-policies): token harus dicabut segera; hapus Authorized Data dalam 7 hari, dan data terkait dalam maksimal 30 hari. Sediakan tombol hapus data pengguna.
- **Jual aplikasi, bukan data** — III.G.2 membolehkan menjual API Client; III.G.1 melarang menjual akses komponen API Services. [Spotify Terms IV](https://developer.spotify.com/terms): *"You will not sell any Spotify Content or other data obtained from Spotify."* Tagihan untuk jasa transfer, bukan untuk metadata lagu/video.
- **Skor matching** — [III.E.4.h](https://developers.google.com/youtube/terms/developer-policies) melarang mengganti atau membuat metrik turunan dari API Data tanpa disclosure. Beri label jelas di UI: skor 0–100 dihitung aplikasi sendiri dari judul/artis/durasi, **bukan** nilai dari YouTube. Panduan [Complying with Developer Policies](https://developers.google.com/youtube/terms/developer-policies-guide) memperingatkan: *"You also cannot charge people a fee for services that are offered free of charge on YouTube."* Transfer lintas platform bukan layanan gratis di YouTube, tapi hindari narasi "bayar untuk mencari video".
- **Larangan keras** — rotasi API key/project untuk menambah kuota, scraping YouTube, dan memakai `videos.list` sebagai pengganti pencarian. [Panduan kebijakan](https://developers.google.com/youtube/terms/developer-policies-guide) menyebut sharding eksplisit: *"You can't create multiple apps/sites or create multiple Google Cloud projects ... to artificially acquire more API quota."*

## Key Assumptions to Validate

- [ ] **Mereka mau membayar produk ini, bukan hanya mengeluh membayar kompetitor** — beri trial 50 lagu/hari, lalu tawarkan paket Rp50.000/100 lagu ke 5 orang yang sudah ada; ukur transaksi nyata, bukan jawaban "saya mau kalau jadi".
- [ ] **Trial 50 lagu/hari tidak dipakai sebagai tanpa bayar permanen** — pantau akun baru yang berulang-ulang memakai trial penuh tiap hari. Jika ada, tambahkan verifikasi email + batas satu akun per pembayaran sebelum membuka pendaftaran lebih luas.
- [ ] **Kuota harian yang dibatasi masih terasa worth it** — jelaskan sejak halaman checkout bahwa satu paket 100 lagu memakai seluruh jatah cari harian yang dipakai bersama; uji apakah mereka tetap membeli saat diberi tahu antrean bisa sampai hari berikutnya.
- [ ] **Skor title + artist + duration cukup untuk ≥90% penerimaan** — ambil 30 lagu sampel, minta pembeli menandai kandidat yang bisa diterima tanpa diubah. Target 90% sudah ada di PRD; pakai itu.
- [ ] **Paket tetap cukup menutup biaya** — dengan komposisi biaya di bagian *Harga final & biaya*, catat biaya hosting + waktu antrean per transfer. Jika server self-host diperlukan sebelum 10 paket/bulan, hitung ulang harga/ukuran paket sebelum menjual lebih banyak.

## MVP Scope

Masuk:

- Registrasi/login website (email) + entitlement: akun trial memakai sisa 50 lagu/hari, akun berbayar memakai sisa kuota paket 100 lagu per pembelian; keduanya disimpan per akun di Supabase (Postgres). Untuk akun berbayar, payment customer ID disimpan setelah pembelian — tidak diperlukan saat trial.
- Validasi URL playlist Spotify.
- Spotify OAuth + ekstraksi pagination.
- Satu query YouTube per lagu + cache hasil ≤30 hari sesuai [III.E.4.d](https://developers.google.com/youtube/terms/developer-policies).
- Daftar kandidat + skor berlabel "dihitung aplikasi" + alasan singkat.
- Pilih / ganti / skip / konfirmasi kandidat.
- Status trial: 50 lagu/hari per akun yang belum membeli, dengan counter harian tersendiri di Supabase serta kunci unik per `youtube_channel_id`.
- Buat playlist YouTube.
- Penambahan video yang bisa dilanjutkan dari status di Supabase.
- Counter anggaran harian global + antrean saat jatah habis.
- Laporan akhir, riwayat, privacy policy, tombol hapus data, dan halaman checkout.

Keluar:

- Transfer >100 lagu per akun per paket awal.
- Redis/BullMQ.
- Progress realtime.
- Pencarian ulang otomatis.
- Reconnect/disconnect UI.
- Multi-platform.
- Aplikasi mobile.
- Langganan bulanan (model yang dipilih: sekali bayar).

## Not Doing (and Why)

- **Unlimited lifetime** — kapasitas fisik hanya satu paket 100 lagu per hari untuk semua pembeli; menjual tanpa batas berarti menjanjikan sesuatu yang tidak bisa dipenuhi.
- **Menyetel Google Cloud project sendiri per pembeli (BYO)** — kebijakan multi-tenant BYO belum terverifikasi; [III.D.1.c](https://developers.google.com/youtube/terms/developer-policies) mewajibkan *"exactly one (1) API Project for that API Client"*.
- **Rotasi API key/project atau scraping** — dilarang [ToS §15](https://developers.google.com/youtube/terms/api-services-terms-of-service) dan [III.E.6](https://developers.google.com/youtube/terms/developer-policies); bukan strategi kuota.
- **BullMQ/Redis + dashboard realtime** — solo 4–8 minggu; status Postgres + polling sudah menguji asumsi yang sama.
- **AI recommendation dan multi-platform** — pengguna tidak memintanya; ini memperlebar scope tanpa menguji value inti.

## Open Questions

- Apakah pembeli bisa menambah paket 100 lagu lain saat kuota habis, dan berapa lama antrean maksimal yang masih terasa wajar?
- Pilih Netcup VPS 500 G12.5 atau RackNerd promo tahunan untuk jalur scaling utama; Hetzner CPX22 tetap fallback sampai stok tersedia.
- Berapa harga pendaftaran dan perpanjangan domain `sontrail.site`? Angka Rp18.250/bulan di tabel biaya masih placeholder sementara.
- Apakah trial 7 hari dihitung sejak email terverifikasi atau sejak kanal YouTube pertama kali dihubungkan? (Draft memakai email terverifikasi.)
- Kapan mengajukan API Compliance Audit: sebelum peluncuran publik atau setelah ada 10 pembeli nyata?
- Berapa banyak lagu yang benar-benar salah match pada sampel pembeli? Ini menentukan apakah bobot 40/35/15/10 di PRD perlu diubah.

## Source Material

Dibuat dari PRD "Playlist Transfer Platform" versi 1.0 yang dilampirkan pengguna, diperketat lewat sesi `idea-refine` pada 2026-12-05, lalu direvisi 2026-12-05 setelah pengguna memutuskan model jual: sekali bayar + kuota tetap, terbuka ke publik. Revisi lanjutan 2026-12-05 menetapkan harga final Rp50.000 untuk paket 100 lagu, checkout QRIS-only, domain produksi `.site`, perhitungan biaya transaksi Midtrans, serta jalur scaling Supabase Free → self-host di Netcup/RackNerd dengan Hetzner CPX22 sebagai fallback (bukan Supabase Pro); angka Midtrans, Supabase, Hetzner, Resend, YouTube, dan persyaratan self-host diverifikasi dari dokumentasi resmi, tarif PPN, domain, dan harga VPS alternatif berasal dari data proyek terbaru yang perlu diverifikasi lagi saat pembelian. Fakta kuota dan kepatuhan diverifikasi dari dokumentasi resmi YouTube dan Spotify pada 2026-12-05. Nama produk **Sontrail** (*song* + *trail*) dipilih pada 2026-12-05; breakdown implementasi ada di `tasks/plan.md` dan `tasks/todo.md`.
