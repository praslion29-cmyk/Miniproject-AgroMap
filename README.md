# AgroMap: Model MBSE dan Simulasi Energi UAV Pemetaan Lahan

Miniproject **TD25602 Advanced Aerospace Systems Engineering** (Semester Ganjil 2026-2027), **Topik B**.
Penulis: Yohanes Agung Prasetya Putra (NIM 25224182).

Repositori ini berisi model sistem dan simulasi energi untuk UAV sayap tetap listrik **AgroMap**. Pertanyaannya: apakah konsep awal (v1) layak sebelum komponen dibeli, dan apa dampaknya bila pengguna meminta sensor multispektral (v2)?

## Isi repositori

```
agromap-mbse/
├── README.md
├── laporan/
│   └── Laporan_MBSE_AgroMap.pdf      # laporan 8 halaman: B1–B7 + pernyataan asumsi
├── simulasi/
│   ├── agromap_sim.py                # simulasi Python (tanpa library tambahan)
│   └── AgroMap_Simulasi.xlsx         # simulasi Excel berumus hidup
└── web/
    └── index.html                    # AgroMap Simulator (buka di browser)
```

| Berkas | Fungsi |
|---|---|
| `Laporan_MBSE_AgroMap.pdf` | Model kebutuhan, struktur (BDD/IBD), perilaku (state machine, sequence), simulasi, analisis v2, digital thread, sensitivitas, alur kerja, dan keputusan desain. |
| `agromap_sim.py` | Simulasi energi per menit. Parameter v1 dan v2 dipisah di bagian 1 skrip. |
| `AgroMap_Simulasi.xlsx` | Versi Excel dengan rumus hidup. Ubah sel biru-kuning di sheet `Parameter`. |
| `index.html` | Simulator interaktif: pilih desain, atur kondisi, geser waktu, bandingkan desain, lihat diagram. |

Ketiga implementasi (Python, Excel, HTML) memakai model yang sama dan menghasilkan angka yang sama.

## Cara menjalankan

**Web (paling mudah).** Klik dua kali `web/index.html`, atau buka lewat GitHub Pages (lihat bagian bawah).

**Python** (versi 3.8 atau lebih baru, tanpa instalasi library):

```bash
cd simulasi
python agromap_sim.py      # Windows: py agromap_sim.py | Mac/Linux: python3 agromap_sim.py
```

Hasil yang harus muncul: v1 total 128,083 Wh dengan sisa 31,917 Wh; v2 total 153,315 Wh dengan sisa 6,685 Wh; v2 dengan logika R4 memetakan 41 menit.

**Excel.** Buka `AgroMap_Simulasi.xlsx`. Sheet `Parameter` berisi semua input, `Ringkasan` menampilkan R1–R4 per konfigurasi, `Sim_*` berisi simulasi per menit. Untuk skenario sensitivitas, ubah `Parameter!C31` (1 atau 0,9) dan `Parameter!C32` (0 atau 0,15).

## Model singkat

```
Energi fase [Wh] = (P propulsi + P avionik + P muatan) [W] × durasi [menit] / 60
P propulsi       = P propulsi v1 × (massa / 4,6)
```

Profil misi v1: Takeoff 3 menit (300 W), Mapping 50 menit (90 W), Return 7 menit (90 W), Landing 3 menit (70 W). Avionik 15 W konstan, muatan hanya aktif saat Mapping. Energi yang dapat digunakan 160 Wh.

## Hasil utama

| | v1 | v2 | Alt1 | Alt2 |
|---|---|---|---|---|
| Perubahan | desain awal | + sensor multispektral | sensor menggantikan kamera | baterai 240 Wh |
| Massa | 4,60 kg | 5,20 kg | 5,00 kg | 5,42 kg |
| Pemetaan (dengan R4) | 50 menit | 41 menit | 45 menit | 50 menit |
| Sisa mendarat (dengan R4) | 31,92 Wh (19,95%) | 27,80 Wh (17,37%) | 30,11 Wh (18,82%) | 33,66 Wh (21,04%) |
| R1 / R2 / R3 / R4 | lulus ×4 | gagal / gagal / lulus / lulus | gagal / lulus / lulus / lulus | lulus / gagal / lulus / lulus |

Kesimpulan:

- **v1 layak pada kondisi nominal, tetapi tipis.** Margin terhadap ambang R4 hanya 0,42 Wh, dan R1 gagal bila ada angin hadap 15% atau energi usable turun 10%.
- **v2 gagal di R2, R3 (profil penuh), dan R1.** R1 bertentangan dengan R3 dan R4 pada baterai 160 Wh.
- **Tidak ada alternatif yang memenuhi R1–R4 sekaligus** dengan data yang diberikan. Rekomendasi: **Alt1** dengan R1 dirumuskan ulang (≥ 45 menit per sorti), ambang R4 30% dipertahankan.

Kesimpulan hanya berlaku dalam batas validitas model (lihat laporan, bagian B6).

## Asumsi utama

- Daya propulsi sebanding dengan massa lepas landas (dari soal).
- Daya konstan per fase, langkah simulasi 1 menit.
- Muatan hanya aktif saat Mapping.
- Persentase R3 dan R4 diacu ke 160 Wh tetap (24 Wh dan 48 Wh).
- Waktu pulang selalu 7 menit, termasuk bila pemetaan dihentikan lebih awal.
- Alt1: kamera 0,2 kg dilepas dan sensor 14 W menggantikannya. Alt2: pack baterai 180 Wh/kg.

Daftar lengkap (A1–A13) ada di laporan.

## Mempublikasikan di GitHub

1. Buat repositori baru di GitHub, misalnya `agromap-mbse`.
2. Susun folder seperti struktur di atas. Ganti nama `AgroMap_Kalkulator.html` menjadi `web/index.html`.
3. Dari terminal di folder proyek:

```bash
git init
git add .
git commit -m "AgroMap MBSE: laporan, simulasi, dan simulator web"
git branch -M main
git remote add origin https://github.com/<username>/agromap-mbse.git
git push -u origin main
```

4. **GitHub Pages (opsional, agar simulator bisa dibuka lewat link):** Settings → Pages → Source: `Deploy from a branch`, Branch: `main`, folder: `/ (root)`. Simulator akan tersedia di `https://<username>.github.io/agromap-mbse/web/`.

**Saran:**

- Ini tugas individual. Repositori publik bisa dilihat dan disalin teman sekelas. Pertimbangkan repositori **private** sampai penilaian selesai, atau tanyakan ke dosen apakah boleh dipublikasikan.
- Jangan ikutkan `Panduan_Penjelasan_AgroMap.pdf` (catatan pribadi untuk persiapan tanya-jawab).

## Pernyataan penggunaan alat bantu AI

Sesuai ketentuan integritas akademik tugas ini, alat bantu AI (Claude, Anthropic) digunakan untuk membantu menyusun kerangka laporan, skrip simulasi, workbook Excel, simulator web, diagram, dan draf teks. Penulis telah memeriksa hasil, memahami perhitungannya, dan bertanggung jawab atas isinya.

> Sesuaikan paragraf ini dengan bagian yang benar-benar dibantu AI, dan samakan dengan pernyataan A13 di laporan.

## Lisensi dan penggunaan

Karya akademik untuk keperluan mata kuliah TD25602. Jika ingin lisensi terbuka, tambahkan berkas `LICENSE` (misalnya MIT) setelah penilaian selesai.
