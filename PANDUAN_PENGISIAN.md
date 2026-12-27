# Panduan Pengisian Laporan KP

## 1. Kompilasi
`xelatex Laporan_KP.tex`, `biber Laporan_KP`, lalu `xelatex Laporan_KP.tex` dua kali.

`Laporan_KP_pratinjau.pdf` adalah hasil kompilasi dengan font Liberation Serif pada lingkungan yang tidak menyediakan Times New Roman. Pada komputer dengan Times New Roman, pemenggalan baris dapat sedikit berbeda.

## 2. Teks merah yang masih harus diisi
Cari `\isi{` di berkas `.tex`.

| Berkas | Isi |
|---|---|
| `02 Lembar Pengesahan.tex` | Jabatan dan NIK pembimbing; tanggal ditulis tangan |
| `Bab I` | Alasan memilih SIS |
| `Bab II` | Sejarah SIS (dan visi/misi khusus SIS bila ada); konfirmasi garis pada bagan organisasi |
| `Bab III` FMS ADMO | Tanggal dan peserta presentasi, tujuan, isi pokok, serta hasil |
| `Bab III` SoA | Alasan tidak ada butir yang dikecualikan |
| `Bab III` Kolaborasi | Masukan dari empat pertemuan |
| `Bab III` Kendala | Penyebab teknis lamanya integrasi syslog LibreNMS ke Wazuh |

Tanggal di `03 Lembar Pernyataan.tex` juga dikosongkan untuk ditulis tangan.

## 3. Gambar yang masih kosong
`images/poster-awareness` (.png, .jpg, atau .pdf): poster phishing buatan atau revisi Anda.
Tutup email, nomor, atau QR internal. Jika tidak ada, hapus blok `figure`-nya di Bab III.

## 4. Isi yang disusun dari dokumen Anda, mohon dicek
| Bagian | Sumber |
|---|---|
| Kendala: switch | `Konfig Aruba 6100 JL679A.docx` (alasan IP manajemen tetap) |
| Kendala: LibreNMS | Laporan kehadiran Juli |
| Kendala: Wazuh | `SIEM_SOAR (Wazuh), LibreNMS.docx` (alasan single-node) |
| Kendala: DLM dan purwarupa | Draf DLM dan README `SDLM-RS` |
| Kendala: digital twin | `Digital Twin (Brainstorm).txt` |
| Contoh kerja sama | Penugasan IRP dari Mas Attaf, IRP FMS ADMO, laporan kehadiran Agustus |
| Penjelasan FMS dan layanan Azure | `Brainstorming_SIS.docx` |

## 5. Perbedaan antara laporan dan dokumen sumber
1. **Biaya ruang server.** Total di dokumen evaluasi tidak sama dengan rinciannya. Laporan
   memakai jumlah rincian ditambah 10%:
   |---|---|---|
   | A | Rp443.213.258 | Rp436.630.308 |
   | B | Rp989.239.937 | Rp996.939.937 |
   | C | Rp1.298.000.000 | Rp1.372.250.000 |

   Harga modul Huawei di sumber tertulis "Rp 1.155.00.000,00" dan dibaca Rp1.155.000.000.
2. **Label risiko.** "UPS gagal" (10) dan "Gangguan jaringan" (9) menjadi Sedang; "Layanan
   Huawei terbatas" (16) menjadi Tinggi.
3. **RACI.** Baris Create/Obtain dan Use & Share diberi A pada Data Owner. Draf DLM belum diubah.
4. **IRP V1.3.** Tertulis "lima jenis insiden", tetapi tabelnya memuat enam. Alur keputusan
   phishing belum mengatur 5-10 penerima.
5. **SoA.** GOV-16 berstatus "Ya" tanpa alasan; GOV-18 punya alasan tanpa status; GOV-11 dan
   GOV-15 kosong keduanya.
6. **Nama pembimbing.** Laporan memakai "Rachmat Firdaus"; email kantor menulis "Rahmat Firdaus".
7. Pastikan pembimbing menyetujui isi yang dimuat (topologi, SoA, IRP, dan ruang server).

## 6. Kerahasiaan dan tenggat
Laporan memuat informasi internal perusahaan (topologi, IRP, SoA, ruang server). Minta
persetujuan pembimbing dan jangan unggah ke repo publik.

Draf diajukan paling lambat **31 Desember 2026**; laporan final paling lambat **1 Februari 2027**.
