<div align="center">

# 🎓 CDC SSF UNS · Placement Monitoring
### Dashboard Pemantauan Penempatan Magang & Kerja Mahasiswa

*Dari permintaan perusahaan sampai mahasiswa diterima: di tahap mana talent tersangkut, dan siapa yang paling siap dikirim?*

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)

<!-- ✏️ kalau sudah di-deploy: **[🌐 Lihat Dashboard](https://LINK-KAMU.streamlit.app)** -->

</div>

---

## 📌 Latar Belakang

Career Development Center (CDC) menghubungkan mahasiswa dengan perusahaan mitra yang membutuhkan talent magang maupun kerja. Datanya tersebar di banyak tabel (permintaan perusahaan, pengiriman kandidat, status mahasiswa), sehingga sulit menjawab pertanyaan sederhana seperti *"berapa permintaan yang sudah terpenuhi?"* atau *"perusahaan mana yang sering tidak membalas?"*.

Dashboard ini menyatukan seluruh alur penempatan dalam satu tempat untuk pengambilan keputusan tim CDC.

> 🏆 Dibuat untuk lomba dashboard. <!-- ✏️ tulis nama lomba dan hasil/juara kalau ada -->

## ❓ Pertanyaan yang Dijawab

- Berapa banyak permintaan perusahaan yang terpenuhi, dan di **tahap seleksi mana** kandidat paling banyak gugur?
- Perusahaan mana yang sering **"ghosting"** (tidak memberi kabar setelah kandidat dikirim)?
- Mitra mana yang **andalan**, dan mana yang mulai **tidak aktif**?
- Bidang studi apa yang **kebutuhannya lebih besar dari pasokan** mahasiswanya?
- Untuk satu permintaan, **mahasiswa mana yang paling layak dikirim**?

## 🗂️ Data

Enam tabel yang saling terhubung lewat ID perusahaan, ID permintaan, dan NIM:

| Tabel | Isi | Baris |
|---|---|---|
| `company` | Profil perusahaan mitra | 1.500 |
| `talent_request` | Permintaan talent dari perusahaan | 12.000 |
| `tracking_company` | Pengiriman kandidat per permintaan | 12.000 |
| `student_all` | Data mahasiswa | 25.000 |
| `status_student` | Status, IPK, CV, portofolio, tools, ketersediaan | 25.000 |
| `tracking_student` | Progres tiap mahasiswa dalam proses seleksi | 41.600 |

Pembersihan data (`Cleaning.py`): menyeragamkan tipe kunci (NIM, ID) antar tabel, merapikan format tanggal dan teks.

## 🖥️ Halaman Dashboard

| Halaman | Isi |
|---|---|
| **Overview** | Ringkasan seluruh alur: dari permintaan perusahaan sampai *placement* |
| **Funnel & Ghosting** | Funnel seleksi per tahap, tingkat ghosting per batch pengiriman, status follow-up per bulan |
| **Mitra** | Permintaan per sektor industri, komposisi tipe perusahaan, tingkat keterpenuhan |
| **Segmentasi Mitra** | Pengelompokan mitra gaya **RFM** (*recency* × *frequency*) |
| **Kesiapan** | Kesiapan mahasiswa: distribusi IPK dan semester, **gap kebutuhan vs pasokan per bidang studi** |
| **Matching Talent** | Pilih satu permintaan → daftar kandidat teratas berdasarkan **skor prioritas** |
| **Laporan** | Rekap hasil penempatan, plus kualitas dan kesegaran data |

<!-- ✏️ taruh 1–2 screenshot di sini, misalnya: ![Overview](assets/overview.png) -->

## 🔧 Logika Analisis

**Ghosting.** Dihitung per batch (satu pengiriman kandidat ke satu perusahaan). Follow-up dilakukan pada hari ke-7, 14, dan 21; kalau sampai **hari ke-28** tidak ada kabar, batch dihitung *ghosting*.

**Segmentasi mitra.** Tiap perusahaan dihitung *frekuensi* permintaan dan *recency* (hari sejak permintaan terakhir), lalu dibagi berdasarkan median:

| | Sering meminta | Jarang meminta |
|---|---|---|
| **Baru-baru ini aktif** | Mitra Andalan | Mitra Aktif Baru |
| **Sudah lama tidak aktif** | Mitra Pasif | Mitra Dorman |

Dilengkapi tingkat penerimaan (*acceptance rate*) dan tingkat ghosting tiap mitra.

**Matching talent.** Kandidat disaring berdasarkan bidang studi yang dibutuhkan, minimum semester, status aktif, dan ketersediaan. Kandidat yang lolos diberi **skor prioritas** dari kriteria yang dipilih pengguna (IPK, kelengkapan CV dan portofolio, jumlah tools yang dikuasai, semester), masing-masing dinormalisasi ke 0–1. Kalau tidak ada kandidat yang cocok, dashboard menjelaskan **alasannya**.

## 📁 Struktur Folder

```
SSF-UNS-Dashboard-Comp/
├── dashboard.py          # aplikasi Streamlit (multi-halaman)
├── Cleaning.py           # pembersihan & penyeragaman data
├── cleaned_*.csv         # 6 tabel data bersih
├── static/               # font
├── .streamlit/config.toml
└── requirements.txt
```

## 🚀 Cara Menjalankan

```bash
git clone https://github.com/ruraaara/SSF-UNS-Dashboard-Comp.git
cd SSF-UNS-Dashboard-Comp
pip install -r requirements.txt
streamlit run dashboard.py
```

## 👥 Tim

<!-- ✏️ isi nama anggota tim dan peran masing-masing -->
