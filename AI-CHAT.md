# AI Chat

- Alat yang digunakan adalah Claude, lewat antarmuka chat claude.ai
- Bagian yang di bantu AI: memahami isi soal, menyusun langkah pengerjaan, dan penjelasan tentang kasus yang diberi.

---

### 1. Memahami Soal
Prompt: Melampirkan soal dan maksud di soal di atas apa yang perlu saya lakukan.
Respons: AI menjelaskan bahwa soal adalah assessment IT support dengan dua kasus fiktif (Portal Operasional 503 dan PC-A tidak bisa mengakses intranet), merangkum aturan R01–R08, empat klaim AI yang harus dikritik, dan cara pengumpulan lewat repository GitHub.

### 2. Cara mengerjakanya
Prompt: Cara pengerjannya bagaimana.
Respons: kerangka README, Kasus 1 (triage, incident report, draft klien), Kasus 2 (hipotesis, langkah pemeriksaan, pemulihan bersyarat, draft pengguna), tabel evaluasi empat klaim AI, lalu pengumpulan.

### 3. Penjelasan Tentang Kasus yang diberi
Prompt: Maksud dari kasus 1 itu bagaimana:
Respons: sebuah portal kerja sedang bermasalah, dan Anda berperan sebagai intern support yang menerima laporannya. Tugas Anda bukan memperbaiki server, tetapi mencatat, memilah, menganalisis bukti, lalu mengeskalasi ke tim yang berwenang.

Prompt: Coba kamu jelaskan kasus 2.
Respons: satu komputer (PC-A) tidak bisa membuka layanan internal kantor, sedangkan komputer di sebelahnya (PC-B) bisa membuka intranet. Pengguna bertanya apakah router perlu langsung direstart.

Prompt: Coba kamu jelaskan apa yang dimaksud pada soal dengan klaim ai disini.
Respons: klaim AI adalah empat pernyataan contoh yang ditulis seolah-olah saran atau kesimpulan dari AI, lalu Anda diminta mengkritiknya. Itu bahan ujian, bukan petunjuk yang harus diikuti. Label "belum diverifikasi" artinya pernyataan itu belum tentu benar, dan sebagian sengaja dibuat gegabah. Tujuannya menguji apakah Anda mengecek saran terhadap bukti atau langsung percaya.