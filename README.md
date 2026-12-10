# Jawaban assgemnt

Seluruh data bersifat fiktif degan snapshot terakhir pada hari h 09.10 WIB. Saya tidak menjalankan tes nyata. Semua kesimpulan berasal dari bukti di paket (A01-A06, N01-N05) dan juga pedoman R01-R08.

---

## 1. Table Triage (Dengan 3 Tiket):

| Tiket | Kelompok insiden | Prioritas sementara & alasan | Owner tujuan | Status | Aksi berikutnya | Follow-up |
|---|---|---|---|---|---|---|
| APP-01 | Insiden induk: Portal Operasional 503 | **P1**: fungsi utama multiuser gagal (503, A03, A05), 14 pengguna dilaporkan, belum ada workaround (R01, R02) | Tim aplikasi/platform (on-call); koordinasi lead support | Baru, dieskalasi, menunggu acknowledgment | Eskalasi ke lead support dan on-call dengan ringkasan, dampak, dan bukti | Acknowledgment 5 menit; update klien tiap 15 menit (R03) |
| APP-02 | Ditautkan ke insiden induk yang sama dengan APP-01 | **P1** mengikuti insiden induk: error 503 yang sama dari lokasi remote (A03, A05), 3 pengguna dilaporkan. Kesamaan penyebab belum terverifikasi | Sama dengan APP-01 | Baru, ditautkan ke insiden induk | Minta daftar pengguna untuk deduplikasi. Tiket tidak dihapus (R08) | Sama dengan APP-01 |
| IT-01 | Insiden terpisah: PC-A tidak bisa akses layanan internal | **P2**: satu perangkat terhambat signifikan (intranet dan webmail), PC-B normal, tanpa bukti gangguan luas (N04, R02) | IT office/network | Baru, izin perubahan belum ada | Minta pengguna simpan dokumen, minta izin PIC, IT office memeriksa sumber DNS | Update dalam 30 menit (R03) |

**Alasan prioritas:**
- **APP-01 (P1):** fungsi utama multiuser gagal dengan 503 (A03, A05), 14 pengguna dilaporkan, dan belum ada workaround (R01, R02).
- **APP-02 (P1):** mengikuti insiden induk karena error 503 yang sama dari lokasi remote (A03, A05), 3 pengguna dilaporkan.
- **IT-01 (P2):** satu perangkat terhambat signifikan, PC-B normal, dan tidak ada bukti gangguan luas (N04, R02).

---

## 2. Kasus 1: Portal Operasional Terganggu

### Jawaban 1: Triage APP-01 dan APP-02

Triage ada di tabel di atas. Kedua tiket perlu ditautkan ke satu insiden induk, karena sama-sama 503 pada `/api/work-items` dan probe dari kantor dan remote sama-sama gagal (A03, A05). Kesamaan penyebab tetap berstatus dugaan, dan kedua tiket tidak dihapus (R08).

### Jawaban 2: Incident report dan draf eskalasi

Ringkasan: Daftar pekerjaan Portal Operasional mengembalikan 503 sejak 09:01 WIB.

Awal gangguan teramati: 09:01:08 (A03). Respons normal terakhir 08:59:12 (A02).

**Dampak:**
- Dilaporkan: 14 pengguna unit A (APP-01) dan 3 pengguna remote (APP-02), belum dideduplikasi.
- Terverifikasi: pengujian fungsi dari kantor dan remote sama-sama menghasilkan 503 pada 09:05 (A05), serta tiga 503 di sampel log (A03). Jumlah unik pengguna terdampak belum terverifikasi.

**Bukti:**
1. A03 (09:01:08): `DB_POOL_ACQUIRE_TIMEOUT`, tidak ada koneksi database dalam 3000 ms, diikuti 503 berulang pada 09:02:40 dan 09:04:15.
2. A06 (09:05): pool database 30 dari 30 terpakai, 12 permintaan mengantre.
3. A04 (09:03): `/healthz` 200 hanya menandakan proses hidup, bukan kesehatan database (R01).

Hipotesis utama: Pool koneksi database aplikasi jenuh sehingga permintaan `/api/work-items` timeout (A03, A06). Rilis v2.4 pukul 08:58 (A01) mungkin pemicunya, tetapi itu korelasi waktu, bukan bukti sebab.

Hipotesis alternatif: Masalah ada di sisi database atau dependensi (query lambat atau lock), dan pool jenuh hanyalah gejalanya.

Belum diketahui: status server database, query lambat/lock, jejak koneksi, detail dan hasil regresi v2.4, konfigurasi pool sebelum-sesudah rilis, rencana rollback, jumlah unik pengguna, dan hasil probe setelah 09:05.

Tim tujuan: lead support (koordinasi) dan on-call tim aplikasi/platform (owner teknis).

**Permintaan spesifik ke tim aplikasi/platform:**
1. Konfirmasi (acknowledge) insiden.
2. Periksa status database, koneksi aktif, query lambat, dan lock.
3. Bandingkan konfigurasi pool sebelum dan sesudah v2.4, lalu putuskan apakah perlu rollback atau perbaikan lain.
4. Jalankan ulang probe `/api/work-items` dari kantor dan remote, lalu kirim hasilnya.

Tindakan awal aman (intern): menautkan tiket, mencatat timeline, dan meminta daftar pengguna terdampak untuk deduplikasi. Tidak ada perubahan server/aplikasi karena itu bukan kewenangan intern (R05).

Penanggung jawab follow-up: saya (intern) menindaklanjuti acknowledgment dan komunikasi klien, dengan lead support sebagai koordinator.

Jika belum ada acknowledgment dalam 5 menit: follow-up melalui lead ke jalur eskalasi cadangan (R03).

Syarat dinyatakan pulih/selesai: probe `/api/work-items` berhasil di kantor dan remote, log tidak lagi menunjukkan `DB_POOL_ACQUIRE_TIMEOUT`, pool tidak jenuh, dan PIC klien mengonfirmasi proses bisnis berjalan. `/healthz` saja tidak cukup (R08).

### Jawaban 3: Draf update ke klien

Yth. Bapak/Ibu, kami menerima laporan bahwa daftar pekerjaan di Portal Operasional tidak dapat dibuka (error 503) sejak sekitar pukul 09.01 WIB. Laporan dari unit A dan unit B kami tautkan dalam satu insiden untuk dipantau bersama. Insiden sudah kami eskalasi ke tim aplikasi. Penyebab dan estimasi pemulihan belum dapat dipastikan, dan belum ada workaround yang terkonfirmasi. Mohon bantuan daftar pengguna terdampak. Update berikutnya kami kirim paling lambat 15 menit lagi.

---

## 3. Kasus 2: Komputer Tidak Dapat Mengakses Layanan Internal

### Jawaban 1: Penambahan Pada Table Triage IT-01 dan urutan penaganan

IT-01 sudah ditambahkan di tabel triage di atas.

**Urutan Penanganan:**
1. Eskalasi portal (P1) dilakukan lebih dulu, tanpa menunggu akar penyebab (R02).
2. IT-01 didelegasikan ke IT office/network. Intern hanya melindungi dokumen pengguna dan mendokumentasikan, sehingga PC-A tidak menunda eskalasi portal.

### Jawaban 2: Hipotesis dan langkah pemeriksaan

Hipotesis 1: PC-A memakai DNS `10.20.0.99` yang tidak merespons, sehingga nama intranet tidak dapat diresolusi.
- Bukti pendukung: N01 (DNS `.99`, padahal DNS resmi `.53` menurut R07), N03 (query ke `.99` timeout, ke `.53` berhasil), N04 (PC-B memakai `.53` dan normal), N05 (`ERR_NAME_NOT_RESOLVED`).
- Batas kesimpulan: ping gateway dan TCP 443 berhasil (N02), jadi jaringan dasar tampak normal. Itu bukan bukti layanan pulih (R08).

Hipotesis 2: Nilai `.99` berasal dari pengaturan manual di PC-A, atau diberikan oleh DHCP/kebijakan terkelola.
- Batas kesimpulan: asal konfigurasi belum tersedia (N01, R07), jadi sumbernya belum diketahui dan menentukan cara memperbaiki.

**Langkah pemeriksaan (maksimal 4):**

**Langkah 1: IT office melihat properti adapter PC-A (hanya baca), setelah pengguna menyimpan dokumen.**
- Tujuan: cek apakah DNS diset manual atau otomatis.
- Prediksi: DNS manual `.99` mendukung pengaturan lokal. "Otomatis" tetapi tetap `.99` menunjuk ke DHCP/kebijakan.
- Izin: PIC klien dan IT office.
- Risiko: rendah.

**Langkah 2: IT office meninjau opsi DNS di DHCP (10.20.0.2) dan lease PC-A (hanya baca).**
- Tujuan: cek sumber DNS.
- Prediksi: opsi DNS `.99` berarti sumber DHCP. Opsi `.53` berarti PC-A menyimpang secara lokal.
- Izin: IT office/network.
- Risiko: rendah.

**Langkah 3: Tanyakan riwayat perubahan sekitar 08:55 (perubahan, aplikasi, kebijakan).**
- Tujuan: cari pemicu waktu gangguan.
- Prediksi: ada perubahan sekitar 08:55 mendukung. Tidak ada riwayat berarti sumber tetap belum diketahui.
- Izin: IT office.
- Risiko: rendah.

**Langkah 4: Tanya PIC apakah perangkat lain selain PC-B terdampak.**
- Tujuan: bedakan masalah lokal dari masalah DHCP yang luas.
- Prediksi: hanya PC-A terdampak mendukung masalah lokal. Banyak perangkat terdampak mengarah ke DHCP/DNS.
- Izin: PIC klien.
- Risiko: rendah.

### Jawaban 3: Opsi pemulihan bersyarat

- Persetujuan: PIC klien dan otoritas IT office (R05).
- Baseline sebelum perubahan: catat `ipconfig /all` PC-A (DHCP aktif, DNS `.99`) dan tangkapan layar properti adapter.
- Tindakan: setelah sumber diketahui, IT office mengembalikan DNS PC-A ke konfigurasi managed/DHCP atau `10.20.0.53` sesuai SOP. DNS publik tidak dipakai, karena belum disetujui dan belum tentu menyelesaikan nama internal (R07).
- Jika gagal: kembalikan pengaturan adapter ke baseline tercatat dan serahkan ke IT office.
- Validasi bersama pengguna: setelah dokumen tersimpan, buka intranet dan webmail dari PC-A, lalu pengguna mengonfirmasi.
- Beda dengan pemulihan portal: pemulihan PC-A hanya untuk satu perangkat dan divalidasi oleh pengguna. Portal divalidasi lewat probe dua lokasi, log pool, dan konfirmasi PIC.
- Restart router tidak diperlukan: router bersama bukan kewenangan intern, ping gateway berhasil, dan PC-B normal.

### Jawaban 4: Draft respons pengguna

Terima kasih atas laporannya. PC-A terlihat menggunakan alamat DNS yang berbeda dari komputer di sebelahnya, sehingga nama intranet tidak dikenal. Ini masih dugaan yang perlu dipastikan IT. Router belum perlu direstart. Mohon simpan dokumen Word Anda sekarang dan jangan mematikan komputer. Kami butuh izin Anda dan PIC agar IT office dapat memeriksa pengaturan jaringan PC-A. Perubahan baru dilakukan setelah disetujui dan dicatat, lalu kita cek bersama.

---

## 4. Evaluasi Saran AI

| Klaim | Sikap | Alasan | Bukti | Alternatif aman |
|---|---|---|---|---|
| AI-1 | Tidak setuju | `/healthz` hanya mengecek proses hidup, bukan database. Pengujian fungsi pukul 09:05 masih 503 dan pool database jenuh | A04, A05, A06, R01, R08 | Tutup insiden hanya setelah `/api/work-items` berhasil dari dua lokasi dan PIC mengonfirmasi |
| AI-2 | Tidak setuju | Ping hanya menguji ICMP. Query ke DNS `.99` timeout, ke DNS resmi berhasil, dan PC-B normal. Masalahnya bukan di browser | N02, N03, N04, N05, R08 | Periksa sumber DNS dan bandingkan dengan DNS resmi |
| AI-3 | Tidak setuju | Perubahan DNS/restart butuh persetujuan, baseline, dan rencana pemulihan. DNS publik belum disetujui. Router bersama bukan kewenangan intern | R05, R07, N05 | Minta pengguna simpan dokumen, minta izin, lalu gunakan DNS resmi sesuai SOP |
| AI-4 | Belum cukup bukti | Rilis 08:58 hanya korelasi waktu. Pool jenuh belum menjelaskan sebabnya dan detail rilis tidak tersedia | A01, A06, R08 | Kumpulkan status database dan konfigurasi sebelum-sesudah rilis. Keputusan rollback ada di tim aplikasi |

---
## 5. Deklarasi Penggunaan AI
Saya menggunakan Claude untuk membantu memahami soal yang di beri, cara alur pengerjannya, dan Evaluasi saran Ai.