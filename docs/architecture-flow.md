# Architecture Flow: Pengajuan Pinjaman Online

Dokumen ini menjelaskan alur integrasi end-to-end untuk fitur
**pengajuan pinjaman online** melalui endpoint:

- **Method:** `POST`
- **Path:** `/v1/loans/applications`
- **Kontrak API:** [openapi.yaml](../openapi.yaml)

## 1. Komponen dan Tanggung Jawab

```mermaid
flowchart LR
    Mobile["Mobile App<br/>Nasabah"]
    Gateway["SOA / API Gateway<br/>Spring Boot + Camel"]
    Queue["Message Broker<br/>Asynchronous Queue"]
    Worker["Service Worker"]
    SLIK["SLIK OJK /<br/>Credit Scoring"]
    CBS["Core Banking System"]
    ELK["ELK Stack / Kibana"]

    Mobile -->|"HTTP POST + JWT"| Gateway
    Gateway -->|"Publish loan event"| Queue
    Queue --> Worker
    Worker -->|"Credit check"| SLIK
    SLIK -->|"Score dan eligibility"| Worker
    Worker -->|"Loan creation & disbursement"| CBS
    Gateway -.->|"Structured logs"| ELK
    Worker -.->|"Structured logs"| ELK
    CBS -.->|"Transaction logs"| ELK
```

| Komponen | Tanggung jawab |
|---|---|
| Mobile App | Mengirim request pengajuan beserta JWT, `X-Correlation-ID`, dan `X-Idempotency-Key`. |
| SOA / API Gateway | Memvalidasi autentikasi, skema request, idempotency, dan koordinasi antar-layanan. |
| Message Broker | Menyimpan event pengajuan untuk diproses secara asinkron oleh Service Worker. |
| Service Worker | Menjalankan pemeriksaan kredit, evaluasi hasil, pencatatan status, dan pencairan. |
| SLIK OJK / Credit Scoring | Menilai kelayakan nasabah berdasarkan data kredit dan e-KYC. |
| Core Banking System | Memvalidasi rekening, membuat fasilitas pinjaman, mencatat transaksi, dan mencairkan dana. |
| ELK Stack / Kibana | Mengumpulkan log terstruktur untuk monitoring dan pelacakan transaksi. |

## 2. Urutan Alur Pengajuan

```mermaid
sequenceDiagram
    autonumber
    actor Nasabah as Mobile App
    participant Gateway as SOA / API Gateway
    participant Queue as Message Broker
    participant Worker as Service Worker
    participant Credit as SLIK / Credit Scoring
    participant CBS as Core Banking System
    participant ELK as ELK / Kibana

    Nasabah->>+Gateway: POST /v1/loans/applications
    Note right of Nasabah: Bearer JWT<br/>X-Correlation-ID<br/>X-Idempotency-Key

    Gateway->>ELK: Log request diterima

    alt Request tidak valid atau duplikat
        Gateway->>ELK: Log validasi atau idempotency gagal
        Gateway-->>Nasabah: 400 Bad Request atau 409 Conflict
    else Request valid
        Gateway->>Gateway: Validasi request dan simpan status idempotency
        Gateway->>Queue: Publish LoanApplicationSubmitted
        Queue-->>Gateway: Event diterima
        Gateway->>ELK: Log pengajuan diterima
        Gateway-->>-Nasabah: 201 Created<br/>SUBMITTED / UNDER_REVIEW
    end

    Queue->>+Worker: Consume LoanApplicationSubmitted
    Worker->>ELK: Log pemrosesan dimulai

    Worker->>+Credit: Request credit score dan kelayakan
    Credit-->>-Worker: Credit score dan eligibility
    Worker->>ELK: Log hasil credit scoring

    alt Nasabah memenuhi syarat
        Worker->>+CBS: Cek rekening dan buat fasilitas pinjaman
        CBS-->>-Worker: Loan account dan loan reference
        Worker->>+CBS: Eksekusi pencairan dana
        CBS-->>-Worker: Disbursement success dan transaction reference
        Worker->>ELK: Log pinjaman disetujui dan dicairkan
        Worker-->>Nasabah: Notifikasi pinjaman disetujui
    else Nasabah tidak memenuhi syarat
        Worker->>ELK: Log pengajuan ditolak
        Worker-->>Nasabah: Notifikasi pengajuan ditolak
    end

    Worker-->>-Queue: Ack event setelah pemrosesan selesai
```

## 3. Kontrak Header dan Request

Setiap permintaan wajib membawa:

| Item | Wajib | Fungsi |
|---|---:|---|
| `Authorization: Bearer <JWT>` | Ya | Mengautentikasi nasabah. |
| `X-Correlation-ID` | Ya | Menghubungkan satu transaksi pada seluruh log dan panggilan sistem. |
| `X-Idempotency-Key` | Ya | Mencegah pemrosesan dan pencatatan duplikat akibat retry. |
| Body JSON | Ya | Memuat `customer_id`, `product_code`, `loan_amount`, `tenor_months`, dan `disbursement_account`. |

Contoh kunci idempotency:

```text
req-loan-CUST-202600891-20261207
```

Kombinasi payload dan `X-Idempotency-Key` yang sama harus menghasilkan respons yang sama atau mengarah ke hasil transaksi yang sama. Jendela penyimpanan dan masa berlaku idempotency perlu dikonfigurasi berdasarkan kebijakan operasional.

## 4. Mapping Status dan HTTP Response

| Kondisi | HTTP response | Status aplikasi |
|---|---:|---|
| Request diterima untuk diproses | `201 Created` | `SUBMITTED` atau `UNDER_REVIEW` |
| Skema, field wajib, atau nilai tidak valid | `400 Bad Request` | Tidak ada transaksi baru |
| Request berulang dengan key yang sama | `409 Conflict` | Mengembalikan/mengacu pada pengajuan sebelumnya |
| Nasabah tidak memenuhi validasi kelayakan pada respons sinkron | `422 Unprocessable Entity` | `REJECTED` |
| Gangguan internal atau sistem hilir | `500 Internal Server Error` | Pemrosesan ditunda atau ditandai untuk rekonsiliasi |

Keputusan kredit yang diperoleh melalui proses asinkron sebaiknya dilaporkan melalui mekanisme status atau push notification, bukan sebagai perubahan balasan `201` yang sudah dikirim sebelumnya.

## 5. Penanganan Error dan Keandalan

| Risiko | Mekanisme | Tujuan |
|---|---|---|
| Mobile mengalami retry saat jaringan terputus | Idempotency key pada gateway | Mencegah pengajuan, pencatatan, dan pencairan ganda. |
| Sistem hilir lambat atau tidak tersedia | Timeout, retry terbatas, dan circuit breaker | Membatasi kegagalan beruntun serta beban pada sistem hilir. |
| Pencairan gagal setelah fasilitas dibuat | Status komitmen, DLQ, dan proses rekonsiliasi | Memisahkan hasil fasilitas dan pencairan untuk ditangani dengan jelas. |
| Event worker tidak dapat diproses | Dead Letter Queue (DLQ) beserta correlation ID | Menghindari data hilang dan mendukung investigasi serta retry manual. |
| Satu transaksi perlu ditelusuri lintas sistem | Propagasi `X-Correlation-ID` pada HTTP dan event broker | Memungkinkan pencarian satu jejak end-to-end di Kibana. |

## 6. Observability dan Audit

Setiap log harus menggunakan format terstruktur dan sekurang-kurangnya memuat:

- `timestamp`
- `X-Correlation-ID`
- `application_id`
- `customer_id`
- nama layanan atau service
- event atau operation
- status
- durasi pemrosesan
- error code dan pesan ringkas ketika gagal

Log pencairan juga harus dapat direkonsiliasi dengan referensi transaksi CBS dan tidak boleh memuat rahasia, nomor rekening penuh, atau data sensitif yang tidak diperlukan untuk operasional.
