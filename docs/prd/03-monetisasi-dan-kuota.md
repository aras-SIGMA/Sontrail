# PRD 03 — Monetisasi dan Kuota

> Bagian dari seri PRD Sontrail. Cakupan: Phase 2 dari `tasks/plan.md` (Task 10–13).
> Sumber: `docs/ideas/playlist-transfer.md`, `tasks/plan.md`, `tasks/todo.md`.
> Disusun 2026-12-05 dari konteks yang sudah disepakati, tanpa wawancara baru.

## Problem Statement

Produk perlu menghasilkan uang tanpa menjanjikan kapasitas yang tidak bisa dipenuhi. Satu project Google hanya memberi 100 panggilan `search.list` per hari untuk semua pengguna digabung, sehingga model "unlimited lifetime" akan merugi dan melanggar kenyataan teknis. Di sisi lain, pengguna perlu bisa mencoba dulu sebelum membayar, dan pembeli perlu merasa pembayaran mereka benar-benar membuka hak yang jelas.

Tanpa reservasi kuota yang aman, dua klik bersamaan bisa melewati batas trial. Tanpa verifikasi webhook, siapa pun bisa membuka entitlement hanya dengan mengirim request palsu. Tanpa antrean berprioritas, pengguna gratis bisa menggeser pembeli yang sudah membayar.

## Solution

Jual paket **Rp50.000 sekali bayar untuk 100 lagu**, checkout **hanya QRIS**, dan beri trial 7 hari dengan batas 50 lagu per hari sejak email terverifikasi. Baik trial maupun paket berbayar adalah pembatasan layanan di database, bukan penambahan kuota Google. Entitlement hanya terbuka setelah webhook Midtrans terverifikasi dan idempoten.

Counter anggaran harian global memakai bucket `America/Los_Angeles` dengan jeda 15 menit setelah tengah malam, dan reservasi memakai `SELECT ... FOR UPDATE`. Saat jatah habis, job masuk antrean; job berbayar diproses lebih dulu. Laporan akhir dan riwayat memberi pengguna bukti bahwa transfer selesai dan kuota mereka terpakai sesuai janji.

## User Stories

1. Sebagai calon pembeli, saya ingin mencoba 50 lagu per hari selama 7 hari agar saya bisa menilai produk sebelum membayar.
2. Sebagai calon pembeli, saya ingin masa trial mulai sejak email terverifikasi agar aturannya jelas dan bisa dijelaskan.
3. Sebagai calon pembeli, saya ingin halaman upgrade muncul tepat setelah trial habis agar saya tahu langkah berikutnya.
4. Sebagai pengguna trial, saya ingin transfer yang sudah berjalan tetap selesai meski trial habis di tengah agar usaha saya tidak terbuang.
5. Sebagai pengguna trial, saya ingin dua klaim berturut-turut dalam sehari tidak melewati 50 lagu agar aturan tidak bisa disiasati dengan klik ganda.
6. Sebagai pengguna, saya ingin kanal YouTube yang sama tidak bisa mengambil trial kedua agar satu identitas tidak dipakai berulang.
7. Sebagai pembeli, saya ingin melihat harga Rp50.000 untuk 100 lagu di halaman checkout agar saya tahu persis apa yang saya beli.
8. Sebagai pembeli, saya ingin hanya melihat QRIS agar saya tidak bingung memilih metode yang tidak kami dukung.
9. Sebagai pembeli, saya ingin kode QRIS dibuat oleh Midtrans Sandbox agar pembayaran bisa diuji sebelum produksi.
10. Sebagai pembeli, saya ingin kuota 100 lagu langsung muncul setelah pembayaran sukses agar saya bisa segera memakainya.
11. Sebagai pembeli, saya ingin webhook yang gagal diverifikasi tidak pernah membuka entitlement agar pembayaran palsu tidak bisa mencuri layanan.
12. Sebagai pembeli, saya ingin webhook yang sama diproses dua kali tidak menambah kuota dua kali agar saya tidak mendapat hak ganda karena pengiriman ulang.
13. Sebagai operator, saya ingin payment customer ID hanya disimpan untuk akun yang sudah membayar agar data trial tetap ringan.
14. Sebagai pembeli, saya ingin antrean saya diprioritaskan daripada trial agar orang yang membayar tidak menunggu pengguna gratis.
15. Sebagai pengguna, saya ingin bucket kuota berganti 15 menit setelah tengah malam Pacific Time agar sistem tidak memakai jatah baru sebelum kuota Google segar.
16. Sebagai pengguna di Indonesia, saya ingin waktu antrean ditampilkan dalam WIB agar saya bisa memahami kapan transfer saya berjalan.
17. Sebagai pengguna, saya ingin dua worker tidak mengambil jatah yang sama agar kuota tidak terpakai dua kali.
18. Sebagai pengguna, saya ingin laporan akhir menunjukkan jumlah lagu berhasil, skipped, dan failed agar saya tahu hasil transfer saya.
19. Sebagai pengguna, saya ingin riwayat hanya bisa dibaca oleh saya agar data transfer saya tetap privat.
20. Sebagai operator, saya ingin mengetahui biaya bersih QRIS per paket agar margin bisa dihitung.
21. Sebagai operator, saya ingin mempertanyakan tarif QRIS final untuk produk digital ke Midtrans saat aktivasi merchant agar asumsi 0,7% tidak dipakai kalau ada MDR khusus.
22. Sebagai operator, saya ingin evaluator harga dan ukuran paket saat biaya hosting naik agar margin tidak habis tanpa keputusan.

## Implementation Decisions

- Harga final: Rp50.000 sekali bayar untuk paket 100 lagu. Tidak ada rentang harga, paket lain, atau langganan bulanan.
- Checkout hanya QRIS. VA, kartu, e-wallet, dan minimarket tidak ditawarkan. Tarif reguler Midtrans 0,7% termasuk PPN dipakai untuk perhitungan saat ini, dengan catatan tarif produk digital harus dikonfirmasi saat aktivasi merchant. Penerimaan bersih yang dipakai dalam perhitungan: Rp49.650 per paket.
- Trial: 7 hari sejak email terverifikasi, 50 lagu per akun per hari. Sisa kuota trial tidak dikumpulkan ke hari berikutnya. Transfer yang sedang berjalan tetap selesai saat trial habis.
- Kuota trial dan paket adalah batasan di database, bukan penambahan kuota Google. Jatah global tetap 100 `search.list`/hari dan 10.000 unit/hari untuk semua pengguna digabung.
- Entitlement dibuka hanya oleh webhook dengan signature valid. Webhook harus idempoten: pengiriman ulang tidak boleh menambah kuota dua kali. Jumlah yang dibuka tepat 100 lagu, bukan unlimited.
- payment customer ID hanya disimpan setelah pembayaran berhasil.
- Counter harian memakai bucket `America/Los_Angeles` yang berganti pukul 00.15 PT, bukan 00.00. UI menampilkan waktu berikutnya dalam WIB.
- Reservasi kuota memakai `SELECT ... FOR UPDATE` agar dua worker tidak mengambil jatah yang sama.
- Saat jatah habis, job masuk antrean. Antrean berbayar didahulukan; trial baru diproses setelah antrean berbayar kosong.
- Cache ≤30 hari tetap dipakai untuk mengurangi `search.list`, tetapi tidak dijadikan janji kapasitas.
- Laporan akhir menampilkan angka yang sama dengan status di database, dan riwayat dibatasi oleh RLS hanya untuk pemiliknya.
- Anti-penyalahgunaan trial bersifat bertumpuk dan belum final: konfirmasi email, CAPTCHA, rate limit bawaan, kanal YouTube unik, RLS, service_role di server, reservasi anti-race, serta deteksi domain email/IP/akun yang memakai trial penuh berulang. Peluncuran bertahap lebih aman daripada publik langsung.

## Testing Decisions

Test yang baik memverifikasi hasil yang diamati pengguna dan operator: kuota yang terbuka, signature yang ditolak, duplikasi yang tidak menambah hak, urutan antrean, dan angka laporan. Test tidak boleh bergantung pada bentuk internal payload webhook atau implementasi timer.

Seam yang disepakati untuk PRD ini berada di entitlement, webhook, dan reservasi kuota:

- Boundary trial: hari ke-8 menampilkan upgrade; dua klaim sehari tidak melewati 50 lagu; kanal duplikat tidak mendapat trial kedua.
- Boundary checkout: harga dan QRIS-only tampil; tidak ada metode lain.
- Boundary webhook: signature invalid tidak mengubah entitlement; webhook duplikat idempoten; sukses membuka tepat 100 lagu.
- Boundary kuota: bucket berganti di 00.15 PT dan ditampilkan dalam WIB; `SELECT ... FOR UPDATE` mencegah dua worker mengambil jatah sama.
- Boundary antrean: job trial tidak mendahului job berbayar.
- Boundary laporan: angka laporan sama dengan database; RLS menolak pembaca bukan pemilik.

Prior art: konvensi test sudah dibentuk di PRD 01. Belum ada test suite existing.

## Out of Scope

- Fondasi akun dan skema awal (PRD 01).
- Pencarian, skor, review, dan pembuatan playlist (PRD 02).
- Privacy policy, atribusi, dan penghapusan data (PRD 04).
- Deploy, SMTP produksi, observability, dan scaling self-host (PRD 05).
- Unlimited lifetime, langganan bulanan, metode pembayaran selain QRIS, pembelian paket tambahan belum diputuskan, dan kuota extension resmi belum diajukan.

## Further Notes

- Asumsi yang masih perlu divalidasi: apakah pembeli mau membayar produk ini, bukan hanya mengeluh membayar kompetitor; apakah trial 50 lagu/hari tidak dipakai sebagai free tier permanen; apakah kuota yang dibatasi masih terasa worth it saat antrean dijelaskan di checkout.
- Checklist monetisasi wajib: trial berhenti tepat setelah 7 hari, webhook invalid tidak pernah membuka entitlement, dua klik bersamaan tidak bisa melewati batas 50 lagu/hari.
- Break-even dan persentase biaya terhadap pendapatan kotor maksimal Rp1,5 juta/bulan dihitung ulang di dokumen produk, bukan di PRD ini.
