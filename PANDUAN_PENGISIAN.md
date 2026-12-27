# Panduan Pengisian Laporan KP

**Jangan unggah folder ini ke repo publik.** Laporan memuat informasi internal perusahaan.

## 1. Kompilasi
`xelatex Laporan_KP.tex`, `biber Laporan_KP`, lalu `xelatex Laporan_KP.tex` dua kali.

Tanggal tanda tangan di `02`, `03`, dan `05` memakai `\today`, jadi mengikuti tanggal kompilasi.
Setelah laporan ditandatangani, ganti dengan tanggal tetap sebelum mengompilasi lagi.

## 2. Teks merah yang masih harus diisi
Cari `\isi{` di berkas `.tex`.

| Berkas | Isi |
|---|---|
| `02 Lembar Pengesahan.tex` | Jabatan dan NIK pembimbing |
| `Bab I` | Alasan memilih SIS |
| `Bab II` | Sejarah SIS (dan visi/misi khusus SIS bila ada); konfirmasi garis pada bagan organisasi |
| `Bab III` FMS ADMO | Tanggal dan peserta presentasi, tujuan, isi pokok, serta hasil |
| `Bab III` SoA | Alasan tidak ada butir yang dikecualikan |
| `Bab III` Kolaborasi | Masukan dari empat pertemuan |
| `Bab III` Kendala | Penyebab teknis lamanya integrasi syslog LibreNMS ke Wazuh |

## 3. Gambar yang masih kosong
`images/poster-awareness` (.png, .jpg, atau .pdf): poster phishing buatan atau revisi Anda.
Tutup email, nomor, atau QR internal. Jika tidak ada, hapus blok `figure`-nya di Bab III
beserta kalimat yang merujuknya.

## 4. Struktur Bab III
Pekerjaan utama memakai urutan yang sama: Kebutuhan, Pelaksanaan, Hasil dan Pembelajaran.
Pekerjaan pendukung (FMS ADMO, kampanye, panduan AI, Azure, digital twin) ditulis dalam satu uraian.

## 5. Tenggat
Draf diajukan paling lambat **31 Desember 2026**; laporan final paling lambat **1 Februari 2027**.
