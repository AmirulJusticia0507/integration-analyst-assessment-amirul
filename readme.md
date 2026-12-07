Jawaban Pertanyaan no. 1:

**SOA (Service-Oriented Architecture)**

**Peran:** Bertindak sebagai lapisan integrasi (middleware / orkestrator) yang menghubungkan aplikasi mobile PT. XYZ (serta microservices berbasis Spring Boot) dengan sistem internal seperti Core Banking System maupun layanan pihak ketiga (misalnya SLIK OJK / credit scoring, e-KYC, dan payment gateway).

**Fungsi di Pinjol:** Memecah proses bisnis pinjaman—seperti registrasi, analisis kelayakan kredit, pencairan dana, hingga pembayaran cicilan—menjadi layanan-layanan terpisah yang dapat digunakan kembali (reusable), terstandarisasi, dan mudah dikelola tanpa membebani sistem inti secara langsung.

**Core Banking System (CBS)**

**Peran:** Sistem pusat (back-end utama) yang mengelola seluruh pencatatan transaksi keuangan, pembukuan (general ledger), rekening nasabah/virtual account, perhitungan bunga, tenor, denda keterlambatan, dan status pelunasan.

**Fungsi di Pinjol:** Ketika pengajuan pinjaman disetujui di lapisan aplikasi, Core Banking System mengeksekusi pembuatan fasilitas kredit, mencatat pencairan dana (disbursement) ke rekening peminjam, serta memperbarui saldo pokok dan jadwal angsuran setiap kali nasabah melakukan pembayaran.

**OpenAPI 3.1**

**Peran:** Standar spesifikasi industri (berbasis format YAML atau JSON) untuk mendefinisikan kontrak antarmuka pemrograman aplikasi (RESTful API).

**Fungsi di Pinjol:** Menjadi acuan tunggal (single source of truth) antara tim Mobile Apps (frontend), tim Backend/Integration, dan mitra eksternal. OpenAPI 3.1 memastikan struktur request/response (seperti format nominal pinjaman, tenor, kode error, dan skema autentikasi) terdokumentasi secara baku, konsisten, dan mendukung validasi skema JSON terbaru.

**Kibana**

**Peran:** Platform visualisasi data dan analitik real-time (bagian dari ELK Stack: Elasticsearch, Logstash, Kibana) yang membaca data dari penyimpanan log terpusat.

**Fungsi di Pinjol:** Digunakan oleh Integration Analyst dan tim operasional untuk memantau lalu lintas API (API traffic), melacak error atau timeout saat integrasi ke Core Banking maupun pihak ketiga (tracing melalui correlation_id), serta mendeteksi anomali transaksi secara cepat agar kendala pencairan atau pembayaran segera tertangani.
