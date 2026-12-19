# Vibe Analytics: Dari Data Mentah ke Keputusan dengan AI Agent

Materi workshop **BNCC TechSpire 2026** (19 Des 2026) · Jonathan Evan — BlockDev Leads Surabaya

> **Chatbot menjawab, agent mengerjakan — tapi kamu tetap yang bertanggung jawab atas hasilnya.**

Kamu akan memakai AI agent untuk mengolah data penjualan **Kopi Kawi** (jaringan kedai kopi fiktif di Malang, Jan–Nov 2026): membersihkan data, menghitung KPI, membuat dashboard, lalu menceritakan insight-nya.

## Mulai

1. **Unduh repo ini**: tombol hijau **Code → Download ZIP**, lalu ekstrak.
2. **Buka terminal di folder hasil ekstrak**
   - Pastikan folder yang dibuka langsung berisi `README.md` dan folder `data`. Di Windows, hasil ekstrak sering berupa folder di dalam folder; masuk ke folder yang paling dalam.
   - Windows: buka folder di File Explorer → klik kanan area kosong → **Open in Terminal**. Kalau tidak ada (Windows 10): **Shift + klik kanan → Open PowerShell window here**
   - macOS: klik kanan folder di Finder → **Services → New Terminal at Folder**
   - Linux: klik kanan di folder → **Open in Terminal**
3. **Jalankan agent**: ketik `agy` lalu Enter. Prompt siap salin ada di [`prompts/kartu-prompt.md`](prompts/kartu-prompt.md).

Hands-on tidak butuh Python atau Node.js — cukup agent dan browser.

## Pilih jalur

| Jalur | Untuk siapa | Cara |
|---|---|---|
| **A. Antigravity CLI (`agy`)** — utama | Login Gmail pribadi, usia 18+ | Jalankan `agy` di folder repo. Skill terbaca otomatis dari `.agents/skills/` (cek: `/skills`) |
| **B. Claude web (gratis)** — cadangan | Antigravity error / kuota habis | Unggah kedua ZIP di `skills-zip/` lewat menu **Plugins**, lalu unggah `checkpoints/clean_data.csv` di chat. Langkah lengkap: bagian *Jalur cadangan* di [`prompts/kartu-prompt.md`](prompts/kartu-prompt.md) |
| **C. GitHub Copilot (VS Code, agent mode)** | Usia di bawah 18, atau sudah terbiasa VS Code | Buka folder repo di VS Code; Skill terbaca dari `.github/skills/` |
| **D. Tanpa AI** | Semua jalur gagal | Buka `dashboard/contoh-owner.html` di text editor, ubah blok `CONFIG`, buka di browser |

⚠️ **Kuota Antigravity gratis sangat terbatas (mingguan).** Simpan untuk Sesi 6. Cek sisa kuota: `agy usage`.

## Isi folder

| Path | Isi |
|---|---|
| `data/` | Data **mentah & kotor**: `transaksi.csv`, `produk.csv`, `cabang.csv`, dan `kopi.db` (SQLite, isi sama) |
| `checkpoints/clean_data.csv` | Data bersih hasil Sesi 4 (`clean_data.js` = versi yang dibaca dashboard) |
| `checkpoints/metrics.md` | KPI resmi hasil Sesi 5 |
| `.agents/skills/` | Skill **`kpi-validator`** (definisi KPI + sanity check) dan **`dashboard-builder`** (template dashboard) |
| `.github/skills/`, `.claude/skills/` | Salinan identik Skill untuk Copilot dan Claude Code |
| `skills-zip/` | Skill dalam bentuk ZIP untuk diunggah ke Claude web |
| `dashboard/` | Tempat dashboard buatanmu (+ `contoh-owner.html`) |
| `studi-kasus.pdf` | Studi kasus hands-on Sesi 6: Rapat Rencana 2027 Kopi Kawi |
| `prompts/kartu-prompt.md` | Prompt siap salin per sesi |
| `bonus/mcp-sqlite.md` | Bonus di rumah: agent bertanya langsung ke database lewat MCP |
| `scripts/sync_skills.py` | Menyalin Skill ke semua folder agent (untuk pengelola) |
| `vendor/` | Chart.js 4.4.7 (MIT) agar dashboard jalan offline |

## Kamus data

**`transaksi.csv`** — 1 baris = 1 produk dalam 1 transaksi (1 transaksi bisa beberapa baris)

| Kolom | Isi |
|---|---|
| `id_transaksi` | ID struk, mis. `TRX000123` |
| `tanggal` | ⚠️ format campur: `2026-03-15`, `15/03/2026` (hari/bulan), `15 Mar 2026` |
| `jam` | `HH:MM` (ada yang kosong) |
| `cabang` | nama cabang (bandingkan dengan `cabang.csv`) |
| `id_produk` | relasi ke `produk.csv` |
| `qty` | jumlah (ada yang kosong) |
| `metode_bayar` | QRIS / Tunai / Debit / Aplikasi (ada yang kosong) |
| `kanal` | Dine-in / Takeaway / GoFood / GrabFood |

⚠️ Ini data mentah dari kasir (POS), **belum dibersihkan**. Periksa dulu sebelum menghitung.

**`produk.csv`**: `id_produk, nama_produk, kategori (Kopi/Non-Kopi/Makanan), harga, hpp` (harga pokok per item)
**`cabang.csv`**: `id_cabang, nama_cabang, area, tipe_lokasi (Kampus/Wisata/Perumahan), tanggal_buka, kapasitas_kursi`

## Keamanan data

Data di repo ini **sintetis** (dibuat program, bukan data asli) — aman diunggah ke tool AI mana pun. Untuk data sungguhan: matikan setelan training di tool gratis, jangan unggah data pribadi/rahasia ke tool yang tidak disetujui kantor, dan cukup kirim skema + sampel atau biarkan agent menghitung secara lokal sehingga model hanya melihat agregat (UU PDP No. 27/2022).

## Untuk pengelola repo

Edit Skill hanya di `.agents/skills/`, lalu salin ke folder agent lain dan `skills-zip/`:

```bash
python3 scripts/sync_skills.py     # .agents/skills → .github/skills, .claude/skills, skills-zip/
```
