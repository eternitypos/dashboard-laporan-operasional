# Dashboard Laporan Operasional Mingguan

Papan pantau laporan operasional Karantina Sumatera Selatan (BKHIT Sumsel), diterbitkan di https://eternitypos.github.io/dashboard-laporan-operasional/

Setiap periode Jumat–Kamis, petugas di satuan pelayanan mengirim foto dokumentasi layanan Karantina Hewan (KH), Karantina Ikan (KI), dan Karantina Tumbuhan (KT). Dashboard ini menunjukkan, dalam satu halaman, foto yang sudah terarsip pada periode berjalan, satuan pelayanan yang belum mengirim foto, dan daftar foto menurut tanggalnya — supaya petugas dan pimpinan bisa melihat kelengkapan laporan tanpa membuka dokumen mingguan yang sedang disusun.

## Cara membaca

- **Strip ringkasan** di bawah kop: jumlah foto terarsip periode berjalan beserta nomor arsip berikutnya, jumlah layanan yang sudah input laporan harian, dan hasil periode sebelumnya.
- **Matriks satpel belum kirim foto**: satu baris per lokasi (SMB II, Boom Baru, TAA, Silampari), satu kolom per layanan (KH, KI, KT). Sel merah berarti belum input atau fotonya belum terverifikasi, sel abu-abu bertuliskan "nihil" berarti layanan melaporkan tidak ada kegiatan, dan tanda "—" berarti layanan itu tidak ada di lokasi tersebut.
- **Monitoring** merinci keadaan input laporan harian terakhir, termasuk jam input tiap layanan.
- **Tabel foto** mendaftar foto terarsip periode berjalan menurut tanggal, dengan nomor arsip, pengirim atau komoditasnya, dan layanannya. Baris kuning menandai foto yang masih antre arsip.

Periode berjalan selalu Jumat sampai Kamis; kompilasi dokumen mingguan dilakukan pada hari Jumat berikutnya. Cap waktu pembaruan data tertulis di kop dan di bawah strip ringkasan.

## Isi repo

Satu berkas `index.html` mandiri (tanpa dependensi, tanpa JavaScript) yang diterbitkan lewat GitHub Pages. Warna mengikuti identitas Karantina Sumatera Selatan: hijau tua, kuning, dan aksen merah KITO PACAK, dengan siluet Jembatan Ampera pada kop halaman.
