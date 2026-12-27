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
| `02 Lembar Pengesahan.tex` | Jabatan dan NIK mentor |

## 3. Perlu dicek sebelum diserahkan
- `images/poster-awareness.png` masih berupa draf: judulnya phishing, isinya masih tentang passwordless.
  Jika poster final sudah ada, simpan dengan nama yang sama, lalu sesuaikan kalimat dan keterangan gambarnya di Bab III.
- Sejarah serta visi dan misi SIS di Bab II berasal dari sumber internet. Cocokkan dengan materi resmi HR.
- Bagan organisasi di Bab II: garis penuh untuk susunan unit, garis putus-putus untuk bimbingan.
- Kendala syslog di Bab III berisi hambatan yang umum terjadi, bukan penyebab yang tercatat.

## 4. Struktur Bab III
Pekerjaan utama memakai urutan yang sama: Kebutuhan, Pelaksanaan, Hasil dan Pembelajaran.
Pekerjaan pendukung (FMS ADMO, kampanye, panduan AI, Azure, digital twin) ditulis dalam satu uraian.

## 5. Tenggat
Draf diajukan paling lambat **31 Desember 2026**; laporan final paling lambat **1 Februari 2027**.
