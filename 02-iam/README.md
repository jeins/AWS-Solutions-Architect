# Module 02 — Identity and Access Management (IAM)

**Sertifikasi:** AWS Certified Solutions Architect – Associate (SAA-C03)  
**Bahasa:** Indonesia; nama layanan, API, dan istilah AWS tetap dalam bahasa Inggris  
**Audiens:** Backend Developer / Senior Software Engineer, khususnya Java dan Spring Boot  
**Status:** Materi modul dan latihan tersedia.
**Navigasi:** [Quiz utama + 12 bonus](QUIZ.md) · [Kunci dan pembahasan](ANSWER-KEY.md) · [Architecture & studi kasus](ARCHITECTURE.md)

## Tujuan pembelajaran

Setelah modul ini, pembaca dapat: menjelaskan IAM Users/Groups/Roles/Policies; membedakan authentication dan authorization; mengelola MFA dan least privilege; membaca policy JSON dan mengevaluasi deny; menggunakan temporary credentials; mengonfigurasi federation dan akses lintas akun; serta menganalisis deployment GitHub Actions → AWS → EC2 tanpa static access keys.

## 1. IAM Overview (1.1–1.3)

**AWS Identity and Access Management (IAM)** mengatur identitas dan izin pada resource AWS.

| Konsep         | Pertanyaan                                           | Contoh                                   |
| -------------- | ---------------------------------------------------- | ---------------------------------------- |
| Authentication | Siapa Anda?                                          | Login melalui identitas perusahaan + MFA |
| Authorization  | Apa yang boleh Anda lakukan?                         | `s3:GetObject` di prefix tertentu        |
| IAM User       | Identitas dalam satu AWS Account                     | User legacy `operator-01`                |
| IAM Group      | Kumpulan IAM Users                                   | `Operators`                              |
| IAM Role       | Identitas yang dapat diasumsikan principal tepercaya | `InvoiceServiceRole`                     |
| IAM Policy     | Dokumen aturan izin                                  | Allow `s3:GetObject` pada ARN tertentu   |

**IAM adalah layanan global**, tetapi perubahan IAM dapat memerlukan waktu untuk terpropagasi (_eventual consistency_). Jangan mengasumsikan perubahan policy selalu efektif seketika.

**Model mental:** _Berhasil login bukan berarti otomatis diizinkan menghapus database._ Authentication dan authorization adalah pemeriksaan berbeda.

## 2. IAM Users (2.1–2.3)

IAM User dapat mempunyai password untuk AWS Console dan/atau access keys untuk akses programatik. Access keys IAM User merupakan kredensial jangka panjang dan membutuhkan pengelolaan, pengamanan, serta rotasi. Maksimum dua access keys per IAM User memudahkan migrasi dari key lama ke key baru.

**Yang perlu diprioritaskan:** Untuk workforce, AWS merekomendasikan IAM Identity Center/federation dengan temporary credentials. Untuk aplikasi yang berjalan di AWS, gunakan IAM Role. IAM User tetap relevan untuk memahami sistem legacy dan kebutuhan tertentu.

```bash
# Contoh akses CLI developer dengan IAM Identity Center
aws configure sso --profile development
aws sso login --profile development
aws sts get-caller-identity --profile development
```

Jangan menyimpan secret access keys di source code, container image, `.env` yang di-commit, atau log. Jangan menganggap environment variables aman hanya karena tidak terlihat pada kode.

## 3. IAM Groups (3.1–3.3)

IAM Group digunakan untuk memberikan permissions bersama kepada beberapa IAM Users dalam satu AWS Account.

- IAM User boleh menjadi anggota beberapa groups; group tidak bisa berisi group lain (_no nested groups_).
- Group bukan identitas yang bisa login atau menjalankan `AssumeRole` sendiri.
- Policies dilampirkan ke group; seluruh anggota memperoleh izin terkait, selama tidak ada pembatasan lain.
- Gunakan nama sesuai tugas, misalnya `Developers` atau `Auditors`, dan audit membership secara rutin.

**IAM Group berbeda dari IAM Identity Center group.** IAM Identity Center digunakan untuk mengatur workforce access lintas akun menggunakan permission sets/account assignments. Untuk organisasi multi-account, pendekatan ini umumnya lebih sesuai daripada menduplikasi IAM Users.

## 4. IAM Roles (4.1–4.4)

**IAM Role** tidak memiliki password atau access keys permanen. Principal terpercaya menggunakan role melalui sesi sementara.

### 4.1 Komponen dasar

| Komponen               | Pertanyaan                     | Contoh                          |
| ---------------------- | ------------------------------ | ------------------------------- |
| **Trust Policy**       | **WHO** dapat assume role?     | Mempercayai `ec2.amazonaws.com` |
| **Permissions Policy** | **WHAT** dapat dilakukan role? | `s3:GetObject` pada object ARN  |

**Trust Policy** untuk EC2:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Permissions Policy** untuk membaca invoice:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-invoices/invoices/*"
    }
  ]
}
```

**Analogi:** Trust Policy menentukan siapa yang boleh mendapatkan kartu akses; Permissions Policy menentukan pintu apa yang boleh dibuka memakai kartu itu.

### 4.2 Contoh penggunaan Role

| Workload                                          | Role yang digunakan kode aplikasi                                            |
| ------------------------------------------------- | ---------------------------------------------------------------------------- |
| EC2                                               | EC2 Role melalui **Instance Profile**                                        |
| ECS/Fargate                                       | **ECS Task Role**                                                            |
| Lambda                                            | **Lambda Execution Role**                                                    |
| ECS/Fargate untuk menarik image dan mengirim logs | **Task Execution Role** (kebutuhan platform, bukan izin utama kode aplikasi) |
| Cross-account                                     | Role pada account tujuan dengan trust kepada principal sumber                |
| GitHub Actions CI/CD                              | Role yang mempercayai identitas OIDC GitHub                                  |

Untuk cross-account biasanya ada dua sisi: role tujuan mempercayai principal sumber lewat trust policy, dan principal sumber diizinkan melakukan `sts:AssumeRole`. Sesudah assume, role tujuan menentukan permissions sesi tersebut.

## 5. IAM Policies (5.1–5.5)

Policy biasanya berupa dokumen JSON dengan `Version`, `Statement`, `Effect`, `Action`, `Resource`, dan opsional `Condition`/`Sid`.

### 5.1 Jenis policy berdasarkan pengelolaan

| Jenis            | Keunggulan                                 | Risiko/trade-off                                      |
| ---------------- | ------------------------------------------ | ----------------------------------------------------- |
| AWS-managed      | Mudah, dipelihara AWS                      | Dapat terlalu luas; AWS dapat memperbaruinya          |
| Customer-managed | Reusable, dapat dirancang khusus           | Perlu pemeliharaan dan pengujian                      |
| Inline           | Unik dan terkait satu identitas/group/role | Kurang reusable dan lebih sulit diaudit jika menyebar |

### 5.2 ARN bucket vs object

| Action                         | Resource ARN                               |
| ------------------------------ | ------------------------------------------ |
| `s3:ListBucket`                | `arn:aws:s3:::example-invoices`            |
| `s3:GetObject`, `s3:PutObject` | `arn:aws:s3:::example-invoices/invoices/*` |

**Kesalahan klasik:** `s3:GetObject` diberi ARN bucket (tanpa `/*`) → tidak cocok dengan object resource. `s3:ListBucket` diberi ARN object → juga tidak cocok. Keduanya bisa menghasilkan `AccessDenied` meskipun ada `Effect: Allow`.

Contoh policy minimal InvoiceService:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadWriteInvoices",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::example-invoices/invoices/*"
    }
  ]
}
```

Tidak ada `s3:DeleteObject` dan tidak ada `s3:ListBucket`, karena hanya akses key yang sudah diketahui dibutuhkan. Jika aplikasi membutuhkan list berdasarkan prefix, tambahkan statement `s3:ListBucket` pada bucket ARN dengan condition `s3:prefix` yang sesuai.

### 5.3 Permission evaluation

1. Secara default tidak ada izin: **implicit deny**.
2. Jika ada **explicit deny** yang berlaku dari policy atau guardrail: **deny**.
3. Jika ada allow yang sesuai dan semua batas izin relevan terpenuhi: **allow**.
4. Memiliki `AdministratorAccess` tidak mengalahkan explicit deny pada SCP.

**Nuansa:** Identity-based policies, resource-based policies, permissions boundaries, SCP, dan session policies memiliki aturan interaksi khusus. Tidak semua kasus dapat dijelaskan dengan satu rumus himpunan sederhana, tetapi applicable explicit deny selalu menentukan penolakan.

### 5.4 Policy variables & ABAC

`${aws:username}` berguna pada konteks IAM User tetapi tidak tersedia pada seluruh jenis principal, termasuk role session. Untuk akses dinamis berdasarkan atribut yang dikelola tepercaya, gunakan `aws:PrincipalTag/<Key>` bersama resource tags yang relevan.

Contoh kondisi yang membandingkan proyek pada principal dengan EC2 instance:

```json
"Condition": {
  "StringEquals": {
    "ec2:ResourceTag/Project": "${aws:PrincipalTag/Project}"
  }
}
```

Pastikan principal tidak dapat sesuka hati mengubah tag yang menjadi dasar authorization.

## 6. Multi-Factor Authentication (MFA) (6.1–6.4)

**MFA** menggunakan lebih dari satu kategori faktor autentikasi: sesuatu yang diketahui, dimiliki, atau merupakan karakteristik biometrik. Password + PIN bukan otomatis MFA jika keduanya kategori pengetahuan.

| Metode                     | Sifat penting                                                            |
| -------------------------- | ------------------------------------------------------------------------ |
| Authenticator TOTP         | Praktis, tetapi kode masih berisiko phishing real-time                   |
| Hardware TOTP token        | OTP dari perangkat khusus; masih bisa di-phish                           |
| FIDO2 security key/passkey | Autentikasi kriptografis yang tahan phishing pada layanan yang mendukung |

Lindungi root user dan akses administrator dengan MFA kuat. MFA bukan pengganti least privilege. Untuk IAM User legacy yang menggunakan CLI, `sts:GetSessionToken` bisa mengeluarkan sesi sementara berbasis OTP, lalu IAM Condition yang sesuai dapat memastikan operasi sensitif memerlukan konteks MFA. Pemanggilan `GetSessionToken` saja **tidak** otomatis menerapkan MFA ke seluruh AWS API calls.

```bash
# Contoh ilustratif untuk legacy IAM User, bukan rekomendasi umum bagi workload
aws sts get-session-token \
  --serial-number arn:aws:iam::123456789012:mfa/legacy-user \
  --token-code 123456 \
  --duration-seconds 3600
```

**Jangan memaksa proses OTP interaktif pada workload ECS/EC2.** Gunakan IAM Role dan temporary credentials untuk aplikasi.

## 7. IAM Best Practices (7.1–7.3)

Delapan praktik dalam sumber: (1) lindungi root, (2) least privilege, (3) gunakan groups jika memakai IAM Users, (4) roles untuk aplikasi, (5) kelola/rotasi kredensial, (6) MFA, (7) policy conditions, (8) monitor activity.

Prioritas praktik modern: **hindari long-term credentials jika memungkinkan**, gunakan Identity Center untuk manusia, roles untuk workload, dan audit unused permissions.

Kenali managed policies `AdministratorAccess`, `PowerUserAccess`, `ReadOnlyAccess`, `IAMFullAccess`, `AmazonS3ReadOnlyAccess`, dan `AmazonEC2FullAccess`. Jangan menyimpulkan `ReadOnlyAccess` aman untuk semua data sensitif: membaca data rahasia juga dapat berbahaya. `PowerUserAccess` tidak sama dengan semua layanan selain IAM tanpa pengecualian; selalu periksa isi managed policy versi terbaru.

**Least Privilege ≠ hanya temporary credentials.** Sesi sementara yang memegang `s3:*` tetap berpotensi menyebabkan kerusakan selama sesi aktif. Batasi **Action**, **Resource**, **Condition**, dan secara berkala periksa _unused access_ dengan IAM Access Analyzer serta audit CloudTrail.

## 8. Identity Federation (8.1–8.3)

Federation memungkinkan identitas di luar AWS memperoleh akses AWS tanpa membuat IAM User pada setiap account.

| Mekanisme              | Kegunaan                                                                   |
| ---------------------- | -------------------------------------------------------------------------- |
| SAML 2.0               | Corporate login / enterprise federation                                    |
| OIDC                   | Web identity dan workload federation (mis. GitHub Actions)                 |
| IAM Identity Center    | Workforce SSO, groups, permission sets, multi-account access               |
| SCIM                   | Provisioning/deprovisioning identitas dan groups; **bukan** protokol login |
| Custom identity broker | Integrasi khusus ketika protokol standar tidak memenuhi kebutuhan          |

**AWS STS** menyediakan temporary credentials; komponen umumnya adalah `AccessKeyId`, `SecretAccessKey`, `SessionToken`, dan `Expiration`.

| API STS                     | Penggunaan                                  |
| --------------------------- | ------------------------------------------- |
| `AssumeRole`                | Role lintas akun / role switching           |
| `AssumeRoleWithSAML`        | Federation langsung berbasis SAML assertion |
| `AssumeRoleWithWebIdentity` | Federation berdasarkan web/OIDC token       |
| `GetSessionToken`           | Sesi IAM User termasuk konteks MFA          |
| `GetFederationToken`        | Kasus identity broker tertentu              |

**Pola GitHub Actions:** Workflow meminta JWT dari GitHub OIDC provider → AWS STS memvalidasi trust → mengeluarkan temporary credentials role → workflow memakai izin yang ditetapkan untuk deployment. OIDC JWT **bukan** AWS Access Key. Contoh lengkap ada di [ARCHITECTURE.md](ARCHITECTURE.md).

## 9. Exam Tips / Quick Reference

| Frasa pada soal                           | Jawaban yang dievaluasi                             |
| ----------------------------------------- | --------------------------------------------------- |
| EC2 perlu baca S3                         | EC2 IAM Role melalui Instance Profile               |
| ECS aplikasi perlu akses S3               | ECS Task Role                                       |
| ECS butuh menarik image ECR               | ECS Task Execution Role                             |
| Siapa boleh AssumeRole                    | Trust Policy                                        |
| Apa yang boleh dilakukan role             | Permissions Policy                                  |
| Corporate directory                       | SAML / Identity Center                              |
| Group/provisioning otomatis dari Entra ID | SCIM                                                |
| GitHub Actions tanpa static AWS keys      | OIDC + AWS STS + IAM Role                           |
| Deny vs Allow                             | Applicable Explicit Deny menang                     |
| Membaca daftar objek S3                   | `s3:ListBucket` pada bucket ARN                     |
| Membaca file S3                           | `s3:GetObject` pada object ARN                      |
| Audit `GetObject` S3                      | CloudTrail **S3 data events** (perlu dikonfigurasi) |
| Menemukan izin lama tidak dipakai         | IAM Access Analyzer unused access                   |

## Latihan dan pemahaman

Kerjakan [QUIZ.md](QUIZ.md) terlebih dahulu tanpa melihat [ANSWER-KEY.md](ANSWER-KEY.md). Quiz berisi **6 soal adaptasi dari modul sumber** dan **12 soal bonus berdasarkan pendalaman mentoring**. Soal bukan materi resmi dari penyelenggara ujian AWS.

## Sumber

- [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [AWS STS](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html)

> Dokumen pembelajaran tidak memberikan jaminan keamanan production. Lakukan review security, biaya, standar terkini, dan pengujian izin sebelum menerapkan contoh.
