# UAS Keamanan dan Integritas Data: Sistem Pengiriman Dokumen Rahasia

Repositori ini berisi implementasi proyek Ujian Akhir Semester (UAS) mata kuliah **Keamanan dan Integritas Data** (Semester Gasal 2026/2027), Program Studi S-1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya.

Sistem ini mengimplementasikan mekanisme perlindungan dokumen digital menggunakan kombinasi **SHA-256**, **AES-GCM 256-bit**, dan tanda tangan digital **Ed25519** dengan skema ***Encrypt-then-Sign***, serta dilengkapi pengujian 5 skenario serangan, pencatatan versi dokumen berbasis **Blockchain sederhana**, dan perbandingan tanda tangan pasca-kuantum **ML-DSA-65**.

---

## Struktur Repositori & Direktori Kerja

### Berkas di Repositori GitHub
* `Praktisi_KID_UAS (2).ipynb` — Notebook utama berisi seluruh kode implementasi, simulasi serangan, dan *challenge*.
* `kunci_publik_Kelompok_4.pem` — Kunci publik Ed25519 milik Kelompok 4 dalam format PEM (`SubjectPublicKeyInfo`) untuk verifikasi tanda tangan.
* `.gitignore` — Aturan pengecualian agar berkas sensitif (`kunci_privat.pem`, `*.key`, `*.enc`, `*.pkt`, `*.sig`, `*.sha256`) tidak ikut terunggah ke repositori publik.

### Struktur Direktori Saat Kode Dijalankan
Saat notebook dijalankan, program otomatis membentuk direktori kerja dan penyimpanan kunci sebagai berikut:
```text
├── uas_kid/                                      # Direktori kerja utama (otomatis dibuat)
│   ├── Laporan terkini.txt                       # File uji 1 (teks, 506 byte)
│   ├── Laporan.pdf                               # File uji 2 (dokumen PDF, 21.682 byte)
│   ├── hasil_interpretasi_topik_otomatis.csv     # File uji 3 (dataset CSV, 48.333 byte)
│   ├── kunci_publik_Kelompok_4.pem               # Salinan kunci publik siap unggah ke GitHub
│   ├── *.enc / *.sig / *.pkt / *.sha256          # Berkas keluaran enkripsi, tanda tangan, paket, & hash
│   ├── challenge3_ml_dsa_vs_ed25519.txt          # Log hasil benchmark ML-DSA-65 vs Ed25519
│   └── arsip_versi/                              # Arsip versi dokumen (v1–v3) untuk Challenge 1
│
└── <FOLDER_KUNCI>/                               # Disimpan di luar folder proyek (rahasia)
    ├── kunci_aes.key                             # Kunci simetris AES-256 (32 byte)
    ├── kunci_privat.pem                          # Kunci privat Ed25519 terenkripsi PKCS#8
    └── kunci_publik.pem                          # Kunci publik Ed25519 master



