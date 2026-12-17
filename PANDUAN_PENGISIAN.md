# Panduan melengkapi laporan KP

## 1. Cara kompilasi
Di folder `Laporan_KP`, jalankan berurutan:

    xelatex Laporan_KP.tex
    biber Laporan_KP
    xelatex Laporan_KP.tex
    xelatex Laporan_KP.tex

`Laporan_KP_pratinjau.pdf` adalah hasil kompilasi saya dengan font Liberation Serif
(Times New Roman tidak tersedia di tempat saya). Di komputer Anda hasilnya memakai
Times New Roman, sehingga pemenggalan baris bisa sedikit berbeda.

## 2. Teks merah yang harus diisi
| Berkas | Isi |
|---|---|
| `02 Lembar Pengesahan.tex` | Tanggal pengesahan, jabatan dan NIK Pak Rachmat Firdaus |
| `03 Lembar Pernyataan.tex` | Tanggal tanda tangan |
| `Bab II` bagian Profil | Sejarah, visi, misi dari sumber resmi SIS. Jika tidak dipakai, hapus paragrafnya |

## 3. Gambar yang masih kosong
Cukup simpan berkas di folder `images/` dengan nama berikut (.png, .jpg, atau .pdf),
lalu kompilasi ulang. Kotak akan otomatis berganti menjadi gambar.

### a. `struktur-organisasi`
1. Buka draw.io, pilih bagan organisasi dari atas ke bawah.
2. Susunan: Direktur terkait, IT Division Head, Department Head, pembimbing/mentor, Anda.
3. Beri warna berbeda pada posisi Anda.
4. Konfirmasi nama unit dan hubungan atasan ke pembimbing. Teks Bab II menyebutnya
   secara umum, jadi sesuaikan juga bila berbeda.
5. Export as PNG (zoom 300%).

### b. `poster-awareness`
Poster phishing yang Anda buat atau revisi. Pakai hanya karya Anda sendiri, dan tutup
email, nomor, atau QR internal. Jika tidak ada, hapus blok `figure` tersebut di Bab III.

### c. `dasbor-retensi`
1. Di folder `SDLM-RS`, jalankan dasbor Streamlit sesuai README.
2. Ambil tangkapan layar halaman ringkasan (hanya data tiruan).

### d. `surat-keterangan`
Ekspor Surat Keterangan KP dari HRD menjadi PDF satu halaman atau PNG.

## 4. Gambar yang sudah terisi, mohon dicek
| Berkas | Sumber | Catatan |
|---|---|---|
| `topologi-jaringan.pdf` | Diagram draw.io Anda | Pastikan boleh dimuat |
| `rak-*.png` | Deck, slide 2 | |
| `aruba-perangkat.png` | Deck, slide 4 | Foto produk. Sebaiknya ganti dengan foto Anda |
| `aruba-vlan.png`, `aruba-poe.png` | Deck, slide 4 dan 6 | Memuat nama pengguna/hostname lab |
| `librenms-health.png` | Deck, slide 7 | Alamat IP sudah ditutup dan gambar dipotong |
| `wazuh-arsitektur.png` | Deck, slide 8 | Diagram dari dokumentasi Wazuh |
| `wazuh-mitre.png`, `wazuh-threat.png` | Deck, slide 9 dan 10 | Data sampel dan simulasi |
| `poster-ai.png` | Deck, slide 16 | Baris "[isi kontak]" di bawah poster saya potong |

## 5. Hal yang perlu Anda pastikan
1. **Total biaya ruang server di dokumen sumber tidak sama dengan rinciannya.**
   Laporan memakai jumlah dari rincian, ditambah 10%:

   | Konfigurasi | Di dokumen evaluasi | Di laporan (hitung ulang) |
   |---|---|---|
   | A | Rp443.213.258 | Rp436.630.308 |
   | B | Rp989.239.937 | Rp996.939.937 |
   | C | Rp1.298.000.000 | Rp1.372.250.000 |

2. **Tiga label risiko di dokumen sumber tidak sesuai skornya** dan sudah disesuaikan
   di laporan: "UPS gagal" (10) dan "Gangguan jaringan" (9) menjadi Sedang;
   "Layanan Huawei terbatas" (16) menjadi Tinggi. Rekomendasi tetap Konfigurasi B.
3. `Finansial_Pembuatan_RackServer.xlsx` memakai asumsi dan angka yang berbeda dari
   dokumen evaluasi, sehingga tidak dipakai.
4. Sebaiknya dokumen evaluasinya juga diperbaiki bila sudah diserahkan ke kantor.
5. **Bab IV "Evaluasi Diri" dan "Saran"** saya tulis sebagai usulan. Sesuaikan dengan
   pengalaman Anda sendiri. Begitu juga kalimat pembelajaran di Kata Pengantar dan Bab III.
6. **Switch Aruba:** di catatan Anda, port 1/1/11-12 disebut untuk failover dan agregasi.
   Trunk biasa tidak menggabungkan bandwidth (perlu LAG/LACP), jadi laporan menulisnya
   sebagai jalur yang "disiapkan" dan perlu diuji.
7. Pastikan pembimbing setuju dengan isi yang dimuat (topologi, SoA, IRP, ruang server).

## 6. Tenggat (Pedoman KP)
Draf diajukan untuk ditinjau **paling lambat 31 Desember 2026**, laporan final yang
disetujui paling lambat **1 Februari 2027**.
