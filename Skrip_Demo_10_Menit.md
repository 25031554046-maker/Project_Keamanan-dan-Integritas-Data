# Skrip Demo 10 Menit: Log Audit Transaksi Simpan-Pinjam Koperasi Mahasiswa

Format: demo langsung memakai notebook `Proyek_KID_2026_Audit_log_Kelompok_8.ipynb`, dibawakan 2 sampai 4 orang bergantian (Kelompok 8: Yuda Imansyah Ramadhan, Aginda Naufal Adil, Salum Nur Anisa Septriani, Talitha Najwa Karima). Total **10 menit** (sisakan 2 sampai 3 menit tanya jawab bila diminta).

> Ganti `[GANTI]` pada kolom Pembicara dengan nama anggota. Angka di skrip ini berasal dari konfigurasi seed 8007, n = 2.000, batch 256, Ed25519; waktu (ms) bergantung mesin.

## Rundown

| Waktu | Segmen | Pembicara | Sel / bagian notebook | Pesan kunci |
|---|---|---|---|---|
| 0:00 - 1:00 | 1. Masalah dan konteks | [GANTI] | judul notebook | Siapa auditor, siapa penyerang, apa yang harus dibuktikan |
| 1:00 - 2:00 | 2. Arsitektur empat lapis | [GANTI] | bagian "Kunci kriptografi" dan primitif | Tiap lapis menutup celah lapis sebelumnya |
| 2:00 - 3:30 | 3. Log asli dan laporan audit | [GANTI] | pembangunan log, **T1** (bagian "Log asli") | Log valid, laporan memuat nomor baris |
| 3:30 - 6:30 | 4. Serangan dasar langsung | [GANTI] | **T1** (A1, A5, A6, A7) dan Grafik 1 | A5 mengalahkan hash saja, A6 mengalahkan HMAC, A7 mengalahkan keduanya; indeks bukti memberi lokasi baris |
| 6:30 - 7:30 | 5. Serangan pendalaman | [GANTI] | **T3** (P1, P2) | Tanda tangan pun punya batas |
| 7:30 - 8:30 | 6. Bukti kuantitatif | [GANTI] | **T4** (tabel dan Grafik 3), kinerja | 100 percobaan, interval Wilson, 0 alarm palsu |
| 8:30 - 9:15 | 7. Verifikator mandiri pada berkas | [GANTI] | **T2** (berkas disunting manual) | Auditor hanya butuh public key |
| 9:15 - 10:00 | 8. Kesimpulan dan rekomendasi | [GANTI] | laporan Bab VIII dan IX | Jangkar dan pinning sidik jari |

## Persiapan (sebelum demo)

- [ ] Jalankan **Run All** satu kali dan **simpan notebook beserta output-nya**. Bila demo langsung bermasalah, tampilkan output tersimpan.
- [ ] Set `KID_PASSPHRASE` sebelum membuka Jupyter (atau siapkan passphrase untuk kotak input tersembunyi). Pakai passphrase yang sama dengan eksekusi sebelumnya.
- [ ] Buka notebook pada bagian T1. Perkecil bagian yang tidak dipakai (collapse) agar navigasi cepat.
- [ ] Siapkan laporan PDF (Bab VI dan VII) di tab lain sebagai bahan jawaban pertanyaan.
- [ ] Uji ukuran font tampilan (zoom 125%) agar terbaca dari belakang ruangan.
- [ ] Waktu: gladi bersih sekali dengan pewaktu. Simulasi 100 percobaan memakan sekitar 20 detik, **jalankan sebelum demo** dan tampilkan hasil tersimpan.

## Narasi per segmen

### 1. Masalah dan konteks (1 menit)
"Koperasi mahasiswa mencatat transaksi simpan-pinjam dalam sebuah berkas log. Setiap akhir bulan, auditor eksternal harus yakin bahwa tidak ada baris yang diubah, dihapus, disisipkan, atau ditukar urutannya, dan bahwa log memang diterbitkan bendahara resmi. Penyerang kita adalah pihak yang bisa menulis ke berkas, misalnya orang dalam yang ingin mengubah nilai simpanan atau pinjaman. Tugas kami: membangun sistem pembuktiannya, lalu menyerang sistem itu sendiri dan mengukurnya."

### 2. Arsitektur (1 menit)
Tunjukkan Tabel 2 laporan (keputusan desain) dan Gambar 1 (arsitektur) atau ringkas secara lisan:
1. **Hash chain**: tiap entri menyimpan hash entri sebelumnya, menjaga integritas dan urutan.
2. **HMAC**: tag berkunci pada tiap entri, supaya pihak tanpa kunci tidak bisa menghitung ulang rantai.
3. **Merkle tree dan tanda tangan Ed25519**: per batch 256 entri, root ditandatangani bersama jumlah entri dan waktu.
4. **Jangkar eksternal**: jumlah dan hash terakhir dipublikasikan di luar server log.

### 3. Log asli dan laporan audit (1 menit 30 detik)
Jalankan sel T1 sampai bagian "Log asli". Tunjukkan keluaran:
- `HASIL: VALID`, semua pemeriksaan "lolos".
- Jelaskan: "Laporan ini keluaran verifikator: valid atau tidak, plus nomor baris dan rentang batch yang bermasalah."

### 4. Serangan dasar langsung (3 menit)
Gunakan keluaran T1 untuk empat serangan. Urutan dan poin bicara:

1. **A1, ubah satu nilai (30 dtk).** Keluaran: `TIDAK VALID`, baris **1001**. "Rantai gagal tepat di baris yang diubah. Tidak perlu kunci untuk mendeteksi ini."
2. **A5, hitung ulang rantai tanpa kunci (60 dtk).** Tampilkan Grafik 1. "V-hash **LOLOS**: penyerang paham algoritma, menghitung ulang seluruh rantai. Tetapi laporan pemeriksa internal menunjukkan HMAC gagal pada 1.000 baris, dan checkpoint gagal karena root Merkle berubah."
3. **A6, kunci HMAC bocor (60 dtk).** "Sekarang V-hmac pun **LOLOS**, karena penyerang bisa menghitung tag baru. Yang menyelamatkan: tanda tangan pada root. Auditor eksternal, yang hanya memegang public key, tetap menolak: root batch 3 sampai 7 (penomoran dari 0) tidak cocok." (Tunjuk rentang baris 769 sampai 2.000. Lalu tunjukkan keluaran **"Auditor eksternal + indeks bukti Merkle"**: baris pertama yang dilaporkan **1.001**, tanpa memegang kunci rahasia apa pun.)
4. **A7, pemotongan (30 dtk).** "Prefix log tetap konsisten, jadi hash chain dan HMAC lolos. Hanya checkpoint yang memuat **jumlah entri** yang menolak: 1.915 dari 2.000. Indeks bukti Merkle menunjuk baris asli yang hilang mulai baris 1.916."

Kalimat penutup segmen: "Setiap lapisan mengalahkan serangan yang lolos dari lapisan sebelumnya."

### 5. Serangan pendalaman (1 menit)
Jalankan sel T3.
- **P1**: "Penyerang membuang batch terakhir (208 entri) **beserta checkpoint-nya**. Tanda tangan sah, root cocok, total cocok. V-ttd **lolos**. Hanya jangkar yang menolak: log 1.792 entri lebih pendek dari yang pernah dipublikasikan (2.000). Catatan: jangkar harus disimpan di luar komputer log."
- **P2**: Tampilkan tabel hasil. "Penyerang membuat kunci sendiri dan menandatangani ulang semuanya. Jika auditor menerima public key itu, log palsu lolos. Dengan pinning sidik jari atau public key asli, terdeteksi."

### 6. Bukti kuantitatif (1 menit)
Tampilkan tabel simulasi dan Grafik 3 (hasil tersimpan).
- "Setiap serangan diulang 100 kali di posisi acak. V-ttd mendeteksi semua serangan dasar, 100 dari 100, dengan batas bawah interval Wilson 96,3%. P1 hanya tertutup oleh jangkar. Kontrol tanpa serangan: nol alarm palsu."
- Lokalisasi: "Pemeriksa internal: tingkat baris untuk A1 sampai A5, A6 dan A7 hanya tingkat batch. Auditor eksternal dengan indeks bukti Merkle: tingkat baris untuk semua serangan, selama indeks tidak dipangkas."
- Kinerja: "Verifikasi penuh tumbuh kira-kira linear (sekitar 4 ms untuk 1.000 entri, 36 ms untuk 10.000; Tabel 10 laporan). Memeriksa satu bukti Merkle tetap sekitar 0,004 ms dan hanya 8 hash."

### 7. Verifikator mandiri pada berkas (45 detik)
Tunjukkan keluaran T2: berkas asli `VALID`; berkas yang disunting manual melaporkan **baris 501**; dan tiga uji berkas rusak (checkpoint kosong, kolom `ttd` dihapus, indeks dihapus) semuanya `TIDAK VALID` tanpa error.
"Auditor hanya butuh berkas log, checkpoint, dan public key. Kunci HMAC dan private key tidak pernah meninggalkan bendahara."

### 8. Kesimpulan dan rekomendasi (45 detik)
1. Hash chain, HMAC, dan tanda tangan masing-masing menutup celah yang tidak ditutup lapisan sebelumnya.
2. Tanda tangan bukan jaminan mutlak: **publikasikan jangkar** dan **pin sidik jari public key**.
3. Jangan pernah memberikan kunci HMAC kepada auditor; rotasi kunci dengan `key_id`.

## Antisipasi pertanyaan

| Pertanyaan | Jawaban singkat |
|---|---|
| Mengapa HMAC tidak cukup bagi auditor? | Pemegang kunci HMAC juga bisa memalsukan tag, dan tidak ada nirsangkal. Auditor yang diberi kunci bisa dituduh memalsukan (A6). |
| Mengapa tanda tangan tidak mendeteksi P1? | Tanda tangan membuktikan checkpoint yang ada asli, bukan bahwa tidak ada checkpoint lain. Perlu jangkar di luar jangkauan penyerang. |
| Apakah 100/100 berarti pasti 100%? | Hasilnya deterministik karena serangan memutus persamaan yang diperiksa. Interval Wilson hanya menyatakan ketidakpastian jumlah sampel (minimal 96,3% pada kepercayaan 95%). |
| Bagaimana bila private key bocor? | Terbitkan checkpoint pencabutan dengan kunci baru, anggap entri sesudah waktu kebocoran tidak sah, dan andalkan jangkar sebelum kebocoran. (Rancangan; belum diimplementasikan.) |
| Apakah indeks bukti Merkle bisa dipalsukan penyerang? | Tidak diam-diam: tiap bukti dicocokkan dengan root checkpoint yang ditandatangani. Indeks dipalsukan atau dihapus membuat audit gagal. Kelemahannya, bila indeks dan checkpoint dipangkas bersama (P1), hanya jangkar yang mendeteksi. |
| Di mana kunci disimpan? | Kunci HMAC acak 32 byte dan private key terenkripsi passphrase disimpan di `~/.kid_secrets/` di luar folder proyek; jangkar di folder terpisah; hanya public key dan artefak log yang dibagikan. |
| Mengapa Merkle tree bila sudah ada hash chain? | Bukti inklusi O(log n): auditor memeriksa satu baris dengan 8 hash tanpa membaca seluruh log, dan root yang ditandatangani menjadi komitmen satu batch. |
| Apa kelemahan sistem ini? | Waktu checkpoint tidak tepercaya, bendahara yang tidak jujur bisa memberi dua versi berbeda kepada auditor berbeda (split-view), serta data uji sintetis dan waktu hanya diukur pada satu perangkat. |

## Rencana cadangan

- Notebook gagal dijalankan: tampilkan output tersimpan atau PDF laporan.
- Waktu mepet: lewati segmen 7 dan sebutkan hasilnya dari Tabel 8 laporan.
- Waktu longgar: tampilkan bukti Merkle satu entri dan perbandingan waktunya (Tabel 10).
