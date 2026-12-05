# PRD 02 — Alur Transfer Inti

> Bagian dari seri PRD Sontrail. Cakupan: Phase 1 dari `tasks/plan.md` (Task 4–9).
> Sumber: `docs/ideas/playlist-transfer.md`, `tasks/plan.md`, `tasks/todo.md`.
> Disusun 2026-12-05 dari konteks yang sudah disepakati, tanpa wawancara baru.

## Problem Statement

Pengguna memiliki playlist Spotify yang ingin mereka pindahkan ke YouTube, tetapi proses manualnya melelahkan dan hasil pencarian sering salah. Mereka ingin melihat kandidat video sebelum playlist dibuat, bisa mengganti atau melewati hasil yang salah, dan tidak kehilangan progres bila proses terhenti di tengah.

Di sisi sistem, satu project YouTube hanya punya 100 panggilan `search.list` per hari dan 10.000 unit untuk endpoint lain. Transfer harus jujur terhadap batas ini: satu lagu baru = satu `search.list`, satu `playlists.insert` = 50 unit, dan satu `playlistItems.insert` = 50 unit. Tanpa cache dan reservasi kuota, dua klik atau dua worker bisa menghabiskan jatah dua kali lipat.

## Solution

Bangun satu alur happy-path yang utuh dari URL Spotify sampai playlist YouTube nyata. Pengguna menghubungkan Spotify dan Google/YouTube lewat OAuth, sistem mengambil daftar lagu dengan pagination, mencari satu kandidat per lagu dengan cache sampai 30 hari, menghitung skor pencocokan yang dijelaskan secara transparan, membiarkan pengguna meninjau dan mengunci pilihan, lalu membuat playlist dengan penambahan video yang bisa dilanjutkan dari status di Postgres.

Status job dan progres per item disimpan di Postgres, bukan di memori worker. Kuota global dicatat sebelum panggilan API. Ketika jatah habis, job masuk antrean, bukan error 403 ke pengguna. Redis/BullMQ dan progress realtime sengaja ditunda sampai antrean benar-benar melebihi kapasitas satu worker.

## User Stories

1. Sebagai pengguna, saya ingin menempel URL playlist Spotify agar sistem tahu playlist mana yang harus dipindahkan.
2. Sebagai pengguna, saya ingin URL selain playlist Spotify ditolak dengan pesan jelas agar saya tidak menebak-nebak kesalahan saya.
3. Sebagai pengguna, saya ingin playlist 90 lagu terbaca lengkap agar tidak ada lagu yang hilang karena pagination.
4. Sebagai pengguna, saya ingin menghubungkan akun Spotify sekali agar sistem bisa membaca playlist saya.
5. Sebagai pengguna, saya ingin token platform disimpan di server agar tidak terekspos di browser atau log.
6. Sebagai pengguna, saya ingin menghubungkan kanal YouTube saya agar playlist dibuat di akun saya sendiri.
7. Sebagai pengguna, saya ingin kanal YouTube saya tidak bisa dipakai akun lain agar tidak ada klaim ganda.
8. Sebagai pengguna, saya ingin mencari kandidat video untuk setiap lagu agar saya bisa memilih hasil yang paling cocok.
9. Sebagai pengguna, saya ingin lagu yang sudah pernah dicari tidak memakai jatah pencarian lagi agar kuota tidak terbuang.
10. Sebagai pengguna, saya ingin sistem mencatat pemakaian kuota sebelum memanggil API agar saya tidak mendapat kejutan 403 di tengah transfer.
11. Sebagai pengguna, saya ingin mendapat antrean, bukan error, saat jatah harian habis agar saya tahu transfer saya akan dilanjutkan.
12. Sebagai pengguna, saya ingin melihat skor 0–100 untuk tiap kandidat agar saya bisa membandingkan hasil dengan cepat.
13. Sebagai pengguna, saya ingin label eksplisit bahwa skor dihitung aplikasi agar saya tidak mengira itu nilai resmi YouTube.
14. Sebagai pengguna, saya ingin melihat judul, kanal, durasi, video ID, dan alasan singkat agar saya bisa menilai kandidat.
15. Sebagai pengguna, saya ingin memilih, mengganti, melewati, atau mengonfirmasi kandidat agar hasil akhir sesuai selera saya.
16. Sebagai pengguna, saya ingin konfirmasi hanya mengunci satu daftar final agar klik ganda tidak membuat duplikat job.
17. Sebagai pengguna, saya ingin hanya saya yang bisa mengubah status job saya agar orang lain tidak merusak transfer saya.
18. Sebagai pengguna, saya ingin playlist YouTube dibuat otomatis agar saya tidak menambahkan video satu per satu secara manual.
19. Sebagai pengguna, saya ingin transfer bisa dilanjutkan setelah worker dihentikan agar progres saya tidak hilang.
20. Sebagai pengguna, saya ingin video yang gagal dicatat sebagai `failed`, bukan menghentikan seluruh job, agar lagu lain tetap selesai.
21. Sebagai pengguna, saya ingin `playlists.insert` hanya dipanggil sekali per job agar tidak ada playlist duplikat.
22. Sebagai operator, saya ingin pemakaian `search.list` tercatat per job dan bucket hari agar biaya kuota bisa diaudit.

## Implementation Decisions

- Motor transfer tetap Express.js dengan adapter Spotify dan YouTube. Supabase menyimpan status, entitlement, cache, dan counter kuota.
- Dua bucket kuota diperlakukan terpisah: `search.list` (100 panggilan/hari) dan endpoint lain (10.000 unit/hari). Satu paket 100 lagu memakai 100% jatah cari dan 5.000 unit.
- Cache hasil pencarian berlaku maksimal 30 hari. Lagu dengan cache valid tidak memanggil `search.list` lagi.
- Reservasi kuota memakai `SELECT ... FOR UPDATE` pada baris counter agar dua worker tidak mengambil jatah yang sama.
- Saat jatah habis, job berstatus antrean. Prioritas antrean diatur di PRD 03.
- Skor 0–100 dihitung dari judul 40%, artis 35%, durasi 15%, dan album/konteks 10%. Bobot ini masih perlu diuji terhadap 30 lagu sampel.
- UI wajib menampilkan teks bahwa skor dihitung aplikasi, bukan nilai dari YouTube.
- Status per lagu adalah `pending`, `accepted`, `skipped`, atau `replaced`. Konfirmasi mengunci daftar final dan tidak bisa diubah klik ganda.
- RLS membatasi perubahan status job hanya untuk pemiliknya. Token dan password tidak pernah masuk response atau log.
- Transfer resumable menyimpan progres per item di Postgres. Job yang dihentikan di tengah melanjutkan dari item terakhir yang berhasil tanpa duplikat.
- Tidak ada rotasi API key/project, tidak ada scraping, dan tidak ada pemakaian `videos.list` sebagai pengganti pencarian. Itu melanggar kebijakan dan bukan strategi kuota.
- Tidak ada Redis/BullMQ, websocket, reconnect UI, auto re-search, multi-platform, atau AI recommendation di fase ini.

## Testing Decisions

Test yang baik menyentuh boundary yang bisa diamati: daftar lagu yang dihasilkan adapter, status job di database, angka kuota yang bertambah, dan daftar kandidat yang tampil. Test tidak boleh menguji detail internal adapter atau bentuk objek private.

Seam yang disepakati untuk PRD ini berada di adapter, scorer, dan boundary database kuota:

- Boundary adapter Spotify: fixture pagination menghasilkan 90 lagu lengkap; URL bukan playlist ditolak.
- Boundary adapter YouTube Auth: callback menyimpan token dan `youtube_channel_id`; kanal duplikat ditolak.
- Boundary pencarian/cache: lagu berkache tidak memanggil `search.list`; dua panggilan bersamaan tidak melewati batas.
- Boundary scorer: 30 lagu sampel menghasilkan skor yang bisa direproduksi; UI menampilkan label yang diwajibkan.
- Boundary review: setiap lagu berstatus sesuai pilihan; klik ganda tidak membuat dua job final; RLS menolak user lain.
- Boundary transfer: job dihentikan setelah 10 lagu melanjutkan tanpa duplikat; `playlists.insert` dipanggil sekali; item gagal tidak menghentikan job.

Prior art: belum ada test suite. Fixture pagination dan fixture 30 lagu menjadi dasar test pertama.

## Out of Scope

- Checkout, pembayaran, entitlement berbayar, trial, dan antrean prioritas (PRD 03).
- Privacy policy, atribusi YouTube/Google, tombol hapus data (PRD 04).
- Deploy produksi, domain, dan observability (PRD 05).
- Langganan bulanan, unlimited lifetime, transfer lebih dari 100 lagu per paket awal, BYO Google Cloud project, dan multi-platform.

## Further Notes

- Jeda reset kuota 15 menit setelah tengah malam Pacific Time diimplementasikan di PRD 03 bersama antrean. Dokumentasi Google hanya menyebut reset pada midnight PT; jeda ini adalah margin rekayasa, bukan perilaku resmi.
- Jika 30 lagu sampel menunjukkan penerimaan di bawah 90%, bobot 40/35/15/10 perlu ditinjau sebelum fitur dianggap selesai.
- Checkpoint wajib: satu playlist 50 lagu selesai dari URL Spotify sampai playlist YouTube nyata, resume terverifikasi, dan tidak ada `search.list` yang dipakai ulang untuk lagu berkache.
