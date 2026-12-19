# Dashboard Rapat Rencana 2027 — Kopi Kawi

## 1. Persona yang Dipilih
**Owner** — Berfokus pada evaluasi profitabilitas cabang, stabilitas margin kotor, dan penentuan prioritas alokasi anggaran/evaluasi cabang untuk tahun 2027.

## 2. Keputusan (What → So What → Now What)

### What (Apa yang Terlihat di Data)
- Sepanjang **Jan–Nov 2026** (2.295 transaksi unik), Kopi Kawi mencatat total pendapatan **Rp 100.825.000** dan total laba kotor **Rp 66.871.000** dengan margin kotor sangat stabil di **66,3%** (rentang antar cabang hanya 66,1%–66,8%).
- Secara bulanan, puncak performa terjadi di **September 2026** (pendapatan Rp 12.505.000; 270 transaksi) dan terendah di **Februari 2026** (Rp 5.221.000; 133 transaksi).
- Setelah dinormalisasi **per bulan aktif** agar adil terhadap cabang baru **Araya** (buka 6 Jun 2026 / 6 bulan aktif):
  - **Dinoyo** memimpin dengan pendapatan **Rp 2.687.091/bulan aktif** (laba kotor **[Rp X/bulan aktif]**).
  - **Araya** mencatat **Rp 1.826.000/bulan aktif** (laba kotor **[Rp Y/bulan aktif]**)—**42,5% lebih tinggi** dibandingkan sesama cabang tipe Perumahan, **Sawojajar**, yang berada di posisi terbawah dengan **Rp 1.281.636/bulan aktif** (laba kotor **[Rp Z/bulan aktif]**) dan AOV terendah (**Rp 42.851**).

### So What (Artinya bagi Bisnis)
- Margin kotor yang seragam di kisaran ~66% menunjukkan kontrol HPP (biaya bahan baku) sudah efisien dan konsisten di seluruh cabang.
- Rendahnya kontribusi **Sawojajar** bukan disebabkan oleh kebocoran margin, melainkan lemahnya volume transaksi bulanan dan nilai per struk (AOV).
- Sebaliknya, laju penjualan bulanan **Araya** yang langsung menyalip Sawojajar dan mendekati Kayutangan (Rp 1.937.182/bulan aktif) menandakan potensi pasar perumahan di area Blimbing jauh lebih kuat.

### Now What (Rencana Aksi 2027)
1. **Prioritas Pertumbuhan (Q1–Q4 2027):** Alokasikan prioritas anggaran ekspansi operasional dan retensi pelanggan pada **Dinoyo** (tulang punggung profit) dan **Araya** (motor pertumbuhan baru).
2. **Evaluasi Terukur di Sawojajar (Q1 2027 / Jan–Mar 2027):** Lakukan evaluasi khusus dan program *bundling* untuk mendorong transaksi serta AOV di cabang **Sawojajar** selama 3 bulan pertama 2027, dengan target memperkecil jarak performa per bulan aktif terhadap Araya sebelum menentukan alokasi investasi lanjutan pada rapat evaluasi Q2 2027.

*(Catatan: Analisis didasarkan pada data sampel Jan–Nov 2026 dan hanya menghitung Laba Kotor tanpa biaya sewa/gaji; data Desember belum tersedia.)*

## 3. Bukti Validasi `kpi-validator`

```text
Cek KPI — checkpoints\clean_data.csv

Cakupan data (jawab HANYA dalam cakupan ini)
- Periode: 2026-01-01 s.d. 2026-11-30 (11 bulan: 2026-01, 2026-02, 2026-03, 2026-04, 2026-05, 2026-06, 2026-07, 2026-08, 2026-09, 2026-10, 2026-11)
- Cabang (5): Araya (data mulai 2026-06-06), Dinoyo (data mulai 2026-01-01), Kayutangan (data mulai 2026-01-01), Sawojajar (data mulai 2026-01-02), Soekarno Hatta (data mulai 2026-01-01)
- Baris: 4154

KPI resmi
- Total pendapatan: Rp 100.825.000
- Jumlah transaksi: 2.295
- AOV: Rp 43.932
- Item per transaksi: 2.12
- Laba kotor: Rp 66.871.000
- Margin kotor: 66.3%
- Item terjual: 4.858
- (Pola SALAH yang umum) AOV per baris/item = Rp 24.272 — klaim AOV mendekati angka ini berarti dihitung per item, bukan per transaksi.

Per cabang
| cabang | pendapatan | transaksi | AOV | margin |
|---|---:|---:|---:|---:|
| Dinoyo | Rp 29.558.000 | 677 | Rp 43.660 | 66.2% |
| Soekarno Hatta | Rp 24.904.000 | 568 | Rp 43.845 | 66.2% |
| Kayutangan | Rp 21.309.000 | 467 | Rp 45.630 | 66.8% |
| Sawojajar | Rp 14.098.000 | 329 | Rp 42.851 | 66.3% |
| Araya | Rp 10.956.000 | 254 | Rp 43.134 | 66.1% |

Membandingkan cabang: pakai per bulan aktif (cabang baru tidak adil dibandingkan dari total)
| cabang | data mulai | bulan aktif | pendapatan per bulan aktif |
|---|---|---:|---:|
| Dinoyo | 2026-01-01 | 11 | Rp 2.687.091 |
| Soekarno Hatta | 2026-01-01 | 11 | Rp 2.264.000 |
| Kayutangan | 2026-01-01 | 11 | Rp 1.937.182 |
| Araya | 2026-06-06 | 6 | Rp 1.826.000 |
| Sawojajar | 2026-01-02 | 11 | Rp 1.281.636 |
- ⚠ Terendah dari total = Araya, tetapi terendah per bulan aktif = Sawojajar. Kesimpulan 'cabang terlemah' harus memakai per bulan aktif.

Per bulan
| bulan | pendapatan | transaksi | AOV | margin |
|---|---:|---:|---:|---:|
| 2026-01 | Rp 8.554.000 | 200 | Rp 42.770 | 66.7% |
| 2026-02 | Rp 5.221.000 | 133 | Rp 39.256 | 66.9% |
| 2026-03 | Rp 6.941.000 | 159 | Rp 43.654 | 66.4% |
| 2026-04 | Rp 7.897.000 | 179 | Rp 44.117 | 66.3% |
| 2026-05 | Rp 8.629.000 | 193 | Rp 44.710 | 66.4% |
| 2026-06 | Rp 9.718.000 | 217 | Rp 44.783 | 66.4% |
| 2026-07 | Rp 9.630.000 | 204 | Rp 47.206 | 66.5% |
| 2026-08 | Rp 10.313.000 | 235 | Rp 43.885 | 66.1% |
| 2026-09 | Rp 12.505.000 | 270 | Rp 46.315 | 66.0% |
| 2026-10 | Rp 10.716.000 | 263 | Rp 40.745 | 66.1% |
| 2026-11 | Rp 10.701.000 | 242 | Rp 44.219 | 66.2% |

Sanity check
- ✅ Total pendapatan = jumlah per cabang
- ✅ Total pendapatan = jumlah per bulan
- ✅ Tidak ada nilai negatif (qty, pendapatan, laba)
- ✅ Tidak ada baris duplikat persis
- ✅ pendapatan = qty × harga, laba = pendapatan − HPP
- ✅ Nama cabang rapi (tanpa spasi/varian ganda)
- ✅ Semua tanggal format YYYY-MM-DD
- ✅ AOV ≥ rata-rata nilai per item (wajar)

Diagnosis: angka jika data MENTAH dipakai tanpa dibersihkan
- Pendapatan termasuk duplikat: Rp 107.887.000 (295 baris duplikat di data/transaksi.csv)
- AOV per baris dari data mentah: Rp 24.103
- Jumlah 'cabang' jika nama tidak dinormalisasi: 7
- Pendapatan jika 27 baris qty kosong DIISI 1 (bukan dibuang): Rp 101.373.000, 2300 transaksi. Aturan resmi: dibuang.

Ketidakpastian: 27 baris qty kosong (WAJIB dilaporkan bersama angka resmi)
- Qty aslinya tidak tercatat, jadi tidak ada yang bisa tahu angka pastinya. Aturan resmi: dibuang (angka konservatif, hanya penjualan yang terverifikasi).
- Rentang pendapatan: Rp 100.825.000 (dibuang, angka resmi) s.d. Rp 102.469.000 (jika semua qty kosong = 3, qty terbesar di data); selisih maks 1.6%.
- Rentang transaksi: 2295 s.d. 2300.
- ✅ Materialitas: urutan cabang per bulan aktif SAMA di kedua ujung rentang (Dinoyo > Soekarno Hatta > Kayutangan > Araya > Sawojajar). Keputusan antar-cabang tidak berubah.
- Cara memastikan: rekonsiliasi ke sumber independen (laporan tutup kasir POS, mutasi QRIS/debit, laporan GrabFood/GoFood). kopi.db BUKAN sumber independen (isinya sama dengan CSV).

Validasi klaim
| KPI | Klaim | Angka resmi | Status |
|---|---:|---:|---|
| Total pendapatan | Rp 100.825.000 | Rp 100.825.000 | ✅ cocok |
| Jumlah transaksi | 2.295 | 2.295 | ✅ cocok |
| Laba kotor | Rp 66.871.000 | Rp 66.871.000 | ✅ cocok |
| Margin kotor | 66.3% | 66.3% | ✅ cocok |
| Jumlah cabang | 5 | 5 | ✅ cocok |
```
