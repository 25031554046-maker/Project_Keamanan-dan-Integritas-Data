# Rancang Bangun dan Evaluasi Keamanan Sistem Log Audit Transaksi Simpan-Pinjam Koperasi Mahasiswa

Proyek UAS **Keamanan dan Integritas Data**, Semester Gasal 2026/2027, Prodi S-1 Sains Data, Universitas Negeri Surabaya.

**Kelompok 8**

| Nama | NIM |
|---|---|
| Yuda Imansyah Ramadhan | 25031554164 |
| Aginda Naufal Adil | 25031554245 |
| Salum Nur Anisa Septriani | 25031554046 |
| Talitha Najwa Karima | 25031554246 |

Dosen pengampu: Hasanuddin Al-Habib, M.Si.

Repositori: <https://github.com/25031554046-maker/Project_Keamanan-dan-Integritas-Data>

## Ringkasan

Sistem kecil berbasis kriptografi untuk mencatat transaksi simpan-pinjam koperasi mahasiswa sehingga auditor dapat memastikan **tidak ada baris yang diubah, dihapus, disisipkan, atau ditukar urutannya**, dan bahwa log **diterbitkan oleh bendahara resmi**. Sistem ini lalu diserang sendiri dengan 9 skenario (A1 sampai A7, ditambah dua serangan pendalaman P1 dan P2) dan diukur secara kuantitatif.

| Primitif | Jenis kunci | Peran |
|---|---|---|
| Hash chain SHA-256 | tanpa kunci | tiap entri menyimpan hash entri sebelumnya (integritas dan urutan) |
| HMAC-SHA256 | simetris | tag pada tiap entri (integritas dan autentikasi pihak berkunci sama) |
| Merkle tree SHA-256 | tanpa kunci | akar per batch dan bukti inklusi per baris (lokalisasi) |
| Ed25519 (atau RSA-PSS) | asimetris | tanda tangan akar Merkle, jumlah entri, nomor batch, dan waktu pada tiap checkpoint |
| Jangkar eksternal | tanpa kunci | (jumlah_total, hash_terakhir) yang disimpan di luar server log |

## Struktur repositori

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── Proyek_KID_2026_Audit_log_Kelompok_8.ipynb   # seluruh kode, serangan, dan evaluasi (output eksekusi contoh sudah tersimpan)
├── docs/
│   ├── Laporan_Evaluasi_Keamanan_Kelompok_8.docx   # laporan (15 halaman, maks. 15)
│   ├── Laporan_Evaluasi_Keamanan_Kelompok_8.pdf
│   └── Skrip_Demo_10_Menit.md             # skrip dan rundown demo
└── hasil/                                 # CSV dan grafik hasil eksperimen (seed 8007)
```

Output di dalam notebook berasal dari eksekusi contoh dengan kunci acak milik sesi itu (misalnya sidik jari public key). Jalankan ulang notebook untuk memperoleh output dengan kunci Anda sendiri, lalu perbarui isi `hasil/`.

Daftar paket ada di `requirements.txt`.

## Cara menjalankan

Python 3.10 atau lebih baru.

### 1. Siapkan lingkungan

```bash
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Siapkan passphrase private key bendahara

Notebook **tidak memiliki passphrase bawaan**. Ada dua cara:

```bash
# Cara A: lewat variabel lingkungan (disarankan; tanpa prompt)
export KID_PASSPHRASE='passphrase-yang-kuat-dan-panjang'      # Windows: $env:KID_PASSPHRASE='...'
jupyter notebook Proyek_KID_2026_Audit_log_Kelompok_8.ipynb

# Cara B: tanpa variabel, notebook akan meminta passphrase (tersembunyi) di sel "Kunci kriptografi"
jupyter notebook Proyek_KID_2026_Audit_log_Kelompok_8.ipynb
```

Gunakan passphrase yang **sama** pada setiap eksekusi. Private key disimpan terenkripsi dan dipakai ulang agar identitas penanda tangan stabil. Bila passphrase salah, notebook menampilkan pesan "Private key tidak dapat dibuka".

### 3. Jalankan notebook

1. Pastikan sel identitas (`NOMOR_KELOMPOK = 8`, `ANGGOTA`) dan `KONFIG` (`seed = 8007`) sudah benar.
2. Pilih **Run All**, atau jalankan sel dari atas ke bawah **secara berurutan** (sel bawah bergantung pada sel atas). Untuk `n_entri = 2000`, total sekitar 1 menit; simulasi 100 percobaan sekitar 20 sampai 40 detik.
3. Tidak boleh ada sel yang menampilkan error. Lihat daftar "Hasil yang harus muncul" di bawah.

### 4. Hasil yang harus muncul

| Bagian | Keluaran yang benar |
|---|---|
| Konfigurasi | `Konfigurasi valid. ID: ...` |
| Primitif | `Primitif lolos uji.` |
| Log | `Log 2000 entri, 8 checkpoint ...` dan `Log asli lolos V-hash, V-hmac, dan V-ttd.` |
| Matriks serangan | A1 sampai A4 terdeteksi oleh ketiganya; A5 lolos hanya di V-hash; A6 lolos di V-hash dan V-hmac; A7 lolos di V-hash dan V-hmac; V-ttd menolak semua |
| Lokalisasi | A1 sampai A4 tepat (±1) pada baris 1001 |
| T1 | `HASIL: VALID` pada log asli; serangan menghasilkan `TIDAK VALID` beserta nomor baris |
| T2 | file asli `VALID`; file yang disunting manual melaporkan **baris 501**; tiga uji berkas rusak berstatus `TIDAK VALID` |
| T3 | P1 lolos tanpa jangkar dan terdeteksi dengan jangkar; P2 lolos hanya bila public key palsu diterima tanpa pinning |
| T4 | tingkat deteksi 1.0 atau 0.0 sesuai tabel di bawah; baris Kontrol selalu 0 |

### 5. Berkas yang dihasilkan

| Lokasi | Isi | Boleh di-commit? |
|---|---|---|
| `artefak_audit/` (folder kerja) | `log.jsonl`, `checkpoint.json`, `bukti_merkle_index.json`, `bendahara_public.pem` | Boleh (publik) |
| `~/.kid_secrets/` | kunci HMAC dan private key terenkripsi | **Jangan pernah** |
| `~/.kid_audit_anchor/` | jangkar (jumlah_total, hash_terakhir) | Boleh, tetapi nilainya baru bermakna bila dipublikasikan di luar server log |
| folder kerja | `*.csv`, `grafik*.png`, `konfig_kelompok.json` | CSV dan PNG boleh disalin ke `hasil/` |

Variabel lingkungan opsional:

| Variabel | Fungsi |
|---|---|
| `KID_PASSPHRASE` | passphrase private key (bila tidak di-set, notebook meminta secara tersembunyi) |
| `KID_HMAC_KEY_HEX` | kunci HMAC 32 byte dalam heksadesimal (bila tidak di-set, dibuat acak dan disimpan di `~/.kid_secrets/`) |
| `KID_ANCHOR_DIR` | folder penyimpanan jangkar (bawaan `~/.kid_audit_anchor/`) |

Untuk mengulang dari nol (kunci baru), hapus `~/.kid_secrets/` dan `~/.kid_audit_anchor/`.

## Isi notebook

| Bagian | Isi |
|---|---|
| Kerangka dosen | kunci, primitif, pembangunan log dan checkpoint, tiga verifikator, bukti Merkle, serangan A1 sampai A7, analisis dasar |
| T1 | `laporan_audit`: valid atau tidak, nomor baris, rentang batch bermasalah; pemeriksa internal dibandingkan auditor eksternal |
| T2 | JSONL dan PEM, indeks bukti Merkle per baris, `verifikator_mandiri` (hanya public key, gagal-tertutup), pinning sidik jari |
| T3 | serangan pendalaman **P1** (pemotongan plus penghapusan checkpoint) dan **P2** (substitusi public key) |
| T4 | simulasi **100 percobaan per serangan** dengan posisi acak, interval Wilson 95%, akurasi lokalisasi, Grafik 3 |
| T5 | draf jawaban tiga pertanyaan analisis |

### Memverifikasi sebagai auditor (hanya public key)

```python
lap = verifikator_mandiri("artefak_audit/log.jsonl",
                          "artefak_audit/checkpoint.json",
                          "artefak_audit/bendahara_public.pem",
                          sidik_terpercaya=SIDIK_ASLI,                   # sidik jari dari jalur terpisah
                          path_jangkar=JANGKAR_PATH,
                          path_bukti="artefak_audit/bukti_merkle_index.json")
cetak_laporan(lap)
```

Auditor tidak membutuhkan kunci HMAC maupun private key.

## Ringkasan hasil (seed 8007, 2000 entri, batch 256, Ed25519)

Jumlah serangan yang **terdeteksi** per 100 percobaan dengan posisi acak:

| Serangan | V-hash | V-hmac | V-ttd | V-ttd + jangkar |
|---|---|---|---|---|
| A1 ubah nilai | 100 | 100 | 100 | 100 |
| A2 hapus | 100 | 100 | 100 | 100 |
| A3 sisip | 100 | 100 | 100 | 100 |
| A4 tukar urutan | 100 | 100 | 100 | 100 |
| A5 hitung ulang rantai tanpa kunci | **0** | 100 | 100 | 100 |
| A6 hitung ulang dengan kunci HMAC bocor | **0** | **0** | 100 | 100 |
| A7 pemotongan | **0** | **0** | 100 | 100 |
| P1 pemotongan plus hapus checkpoint | **0** | **0** | **0** | 100 |
| Kontrol (alarm palsu) | 0 | 0 | 0 | 0 |

Interval Wilson 95%: 100/100 setara 96,3% sampai 100%, dan 0/100 setara 0% sampai 3,7%.

Lokalisasi: pemeriksa internal menunjuk baris tepat (±1) untuk A1 sampai A5, tetapi hanya tingkat batch untuk A6 dan A7. **Auditor eksternal yang memakai `bukti_merkle_index.json` menunjuk baris tepat (±1) pada semua serangan**, termasuk A6, A7, dan P1, selama berkas indeks tidak dipangkas penyerang.

P2 (public key palsu) lolos bila auditor menerima kunci itu tanpa pemeriksaan, dan terdeteksi dengan pinning sidik jari atau public key asli.

Kinerja (Tabel 10 laporan, diukur pada MacBook Pro Apple M1 Pro, Python 3.14.6): verifikasi penuh 1.000 entri sekitar 4,13 ms dan 10.000 entri sekitar 36,20 ms; verifikasi satu bukti Merkle sekitar 0,004 ms. Waktu bergantung perangkat dan sedikit berubah di tiap eksekusi.

## Catatan keamanan dan keterbatasan

- Kunci HMAC dan private key **tidak** berada di folder proyek. Jangan menyalinnya ke repositori.
- `bukti_merkle_index.json` tidak ditandatangani. Keamanannya berasal dari verifikasi tiap bukti terhadap akar checkpoint yang ditandatangani, sehingga indeks palsu atau dihapus membuat audit gagal. Penyerang yang memangkas indeks dan checkpoint sekaligus (P1) hanya dapat dideteksi oleh jangkar.
- Jangkar baru bermakna bila disalin atau dipublikasikan di luar komputer yang menyimpan log (misalnya email ke auditor atau commit di repositori terpisah).
- Waktu checkpoint tidak dibuktikan oleh sumber waktu tepercaya.
- Rotasi dan pencabutan kunci (`key_id`) masih berupa rancangan di laporan, belum diimplementasikan.
- Data uji sintetis (2.000 entri: anggota 1-499, jenis simpan/pinjam/angsur, jumlah kelipatan 5.000) dibangkitkan dengan skrip sendiri, dan waktu diukur pada satu perangkat.

## Referensi

FIPS 180-4 (SHA-256), RFC 2104 (HMAC), RFC 8032 (EdDSA), RFC 6962 (Merkle tree dan bukti inklusi), Schneier dan Kelsey (1999) *Secure Audit Logs*, Crosby dan Wallach (2009) *Efficient Data Structures for Tamper-Evident Logging*, NIST SP 800-57.
