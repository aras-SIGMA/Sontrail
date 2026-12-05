# PRD 04 — Kepatuhan dan Privasi

> Bagian dari seri PRD Sontrail. Cakupan: Task 14 dan bagian kepatuhan dari Phase 3 di `tasks/plan.md`.
> Sumber: `docs/ideas/playlist-transfer.md`, `tasks/plan.md`, `tasks/todo.md`.
> Disusun 2026-12-05 dari konteks yang sudah disepakati, tanpa wawancara baru.

## Problem Statement

Sontrail adalah produk berbayar yang memakai YouTube Data API, Spotify Web API, dan data pribadi pengguna. Kebijakan YouTube mewajibkan atribusi, persetujuan privacy policy, pencabutan izin, penghapusan data dalam jendela waktu tertentu, dan larangan menjual data API. Pelanggaran bisa membuat akses API dicabut, yang menghentikan seluruh produk.

Dari sisi pengguna, mereka perlu tahu data apa yang disimpan, bisa mencabut akses, dan bisa meminta hapus data tanpa harus menulis email ke dukungan. Dari sisi penjualan, narasi harus jujur: kami menjual jasa transfer, bukan kuota YouTube, bukan metadata lagu, dan bukan layanan gratis yang dibayar.

## Solution

Sediakan halaman privacy policy, atribusi YouTube/Google yang diwajibkan pada halaman checkout dan transfer, tombol revoke token, dan tombol hapus data yang mencabut token serta menghapus Authorized Data dalam 7 hari dan data terkait dalam maksimal 30 hari. Beri label jelas bahwa skor pencocokan dihitung aplikasi, bukan nilai resmi YouTube. Hindari narasi "bayar untuk mencari video" dan pastikan tagihan dibaca sebagai jasa transfer, bukan penjualan metadata.

## User Stories

1. Sebagai pengguna, saya ingin melihat tautan YouTube Terms sebelum memakai fitur agar saya tahu aturan yang berlaku.
2. Sebagai pengguna, saya ingin diminta menyetujui privacy policy sebelum transfer agar persetujuan saya tercatat jelas.
3. Sebagai pengguna, saya ingin aplikasi menyebut bahwa ia memakai YouTube API Services agar saya tidak mengira ini produk resmi YouTube.
4. Sebagai pengguna, saya ingin tautan Google Privacy Policy tersedia agar saya bisa membaca bagaimana Google memproses data saya.
5. Sebagai pengguna, saya ingin tautan Google security settings tersedia agar saya bisa mengelola izin akun Google saya.
6. Sebagai pengguna, saya ingin mencabut izin YouTube kapan saja agar akses saya bisa saya tarik kembali.
7. Sebagai pengguna, saya ingin tombol hapus data agar saya bisa meminta data saya dihapus tanpa kontak manual.
8. Sebagai pengguna, saya ingin token saya dicabut segera saat hapus data agar tidak ada akses yang ditinggalkan.
9. Sebagai pengguna, saya ingin Authorized Data dihapus dalam 7 hari dan data terkait dalam 30 hari agar saya tahu jadwal pastinya.
10. Sebagai pengguna, saya ingin tahu bahwa skor kandidat dihitung aplikasi agar saya tidak mengira itu penilaian YouTube.
11. Sebagai calon pembeli, saya ingin narasi checkout yang jujur bahwa saya membayar jasa transfer agar saya tidak merasa ditipu dengan janji kuota.
12. Sebagai operator, saya ingin tidak pernah menjual metadata lagu atau video agar tidak melanggar Spotify Terms dan YouTube policies.
13. Sebagai operator, saya ingin tidak memakai rotasi API key, scraping, atau `videos.list` pengganti pencarian agar kepatuhan tidak dilanggar.
14. Sebagai operator, saya ingin halaman privacy tersedia sebelum peluncuran agar syarat YouTube III.A terpenuhi.
15. Sebagai pengguna, saya ingin penghapusan data tercatat di riwayat agar saya punya bukti permintaan saya diproses.

## Implementation Decisions

- Atribusi wajib YouTube III.A: tautan YouTube Terms, persetujuan privacy policy sebelum fitur dipakai, pernyataan bahwa aplikasi memakai YouTube API Services, tautan Google Privacy Policy, dan tautan Google security settings.
- Pencabutan izin III.D.2.c: token dicabut segera, Authorized Data dihapus dalam 7 hari, data terkait dalam maksimal 30 hari.
- Tagihan dinyatakan sebagai jasa transfer. Tidak ada penjualan metadata lagu/video dan tidak ada narasi "bayar untuk mencari video YouTube".
- Skor 0–100 diberi label eksplisit sebagai hasil perhitungan aplikasi dari judul, artis, dan durasi, bukan nilai dari YouTube. Ini mengikuti III.E.4.h tentang metrik turunan.
- Cache hasil pencarian dibatasi maksimal 30 hari sesuai III.E.4.d.
- Larangan keras: rotasi API key/project untuk menambah kuota, scraping YouTube, dan `videos.list` sebagai pengganti pencarian. Sharding eksplisit dilarang oleh panduan kebijakan.
- YouTube mengizinkan penjualan API Client menurut III.G.2; yang dilarang III.G.1 adalah menjual akses ke komponen API Services. Jalur kenaikan kuota resmi adalah API Compliance Audit, bukan cara teknis.
- Halaman privacy dan tombol hapus data menjadi bagian dari Phase 3 sebelum public launch.

## Testing Decisions

Test yang baik memeriksa keberadaan dan perilaku yang bisa dilihat: tautan yang tampil, persetujuan yang tercatat, token yang dicabut, dan baris data yang dihapus sesuai jadwal. Test tidak boleh menguji teks internal konstanta atau struktur komponen.

Seam yang disepakati untuk PRD ini berada di boundary UI kepatuhan dan boundary penghapusan data:

- Boundary UI: halaman checkout dan transfer menampilkan tautan yang diwajibkan; teks "bayar untuk mencari video YouTube" tidak muncul; skor berlabel dihitung aplikasi.
- Boundary persetujuan: fitur tidak bisa dipakai sebelum privacy policy disetujui.
- Boundary penghapusan: klik hapus data mencabut token dan menjadwalkan penghapusan 7/30 hari; entitlement dan baris terkait hilang sesuai jadwal.
- Boundary kebijakan: tidak ada jalur kode yang melakukan scraping, rotasi project, atau `videos.list` pengganti pencarian.

Prior art: belum ada test suite; konvensi test sudah dibentuk di PRD 01.

## Out of Scope

- Fondasi akun (PRD 01), alur transfer (PRD 02), dan monetisasi (PRD 03).
- Deploy, observability, domain, dan scaling self-host (PRD 05).
- Pengajuan API Compliance Audit; ini keputusan tersendiri yang masih terbuka.
- Material promosi dan halaman pemasaran di luar yang diwajibkan kepatuhan.

## Further Notes

- Waktu pengajuan API Compliance Audit masih terbuka: sebelum peluncuran publik atau setelah 10 pembeli nyata.
- Kepatuhan ini bersifat wajib untuk produk berbayar, bukan peningkatan opsional.
- Definition of Done global tetap berlaku, termasuk "input tidak dipercaya divalidasi" dan "rahasia tidak masuk repo/log/response" saat menangani token.
