# Module 02 — Quiz IAM (18 Soal)

**Bahasa Indonesia | AWS SAA-C03 | Single-select A–D**

- **Bagian A (Q1–Q6):** Redaksi disempurnakan agar opsi tidak ambigu. Soal #5 pada sumber memiliki redaksi yang kurang konsisten; di sini difokuskan pada penggunaan IAM Group sesuai kunci konseptual sumber.
- **Bagian B (Q7–Q18):** Latihan orisinal tambahan dari pendalaman mentoring: permissions boundaries, SCIM, unused access, role chaining, data events, phishing-resistant MFA, PassRole, confused deputy, PrincipalOrgID, ABAC, SSE-KMS, SDK credentials chain.

**Instruksi:** Pilih satu jawaban terbaik untuk setiap soal. Jangan membuka [ANSWER-KEY.md](ANSWER-KEY.md) sebelum menjawab seluruhnya.

## Bagian A — Practice Questions Sumber (adaptasi)

### Q1 — EC2 membutuhkan S3

Aplikasi Spring Boot berjalan di EC2 dan harus membaca file pada private S3 bucket. Pendekatan mana paling aman untuk menyediakan AWS credentials?

- A. Simpan access keys permanen di source code.
- B. Buat IAM User dengan static access keys untuk EC2.
- C. Pasang IAM Role melalui EC2 Instance Profile dengan permission S3 minimal.
- D. Ubah S3 bucket menjadi public.

### Q2 — Enforcement MFA untuk IAM User legacy

Administrator ingin mensyaratkan konteks MFA pada API request IAM User legacy yang menggunakan sesi sementara saat mengakses data sensitif di S3. Fitur IAM apa yang paling tepat?

- A. IAM Groups tanpa kondisi tambahan.
- B. IAM Policy Conditions yang mengevaluasi MFA pada request.
- C. IAM Access Analyzer.
- D. SCP tanpa IAM Policy Conditions.

### Q3 — Explicit Deny

Satu IAM policy mengizinkan operasi tertentu. Policy lain yang berlaku secara eksplisit menolaknya pada resource yang sama. Tidak ada kondisi pengecualian. Apa hasilnya?

- A. Operasi diperbolehkan oleh Allow.
- B. Operasi ditolak oleh explicit Deny.
- C. Kedua policy menjadi invalid.
- D. Policy yang dipasang terakhir menentukan hasil.

### Q4 — Corporate identity

Perusahaan ingin karyawan menggunakan login corporate Active Directory tanpa membuat IAM User di setiap AWS account. Protokol federation apa yang digunakan dalam skenario enterprise ini?

- A. Membuat IAM Users satu per satu.
- B. Social web identity menggantikan Active Directory.
- C. SAML 2.0 federation dengan corporate IdP.
- D. Berbagi root account credentials.

### Q5 — Kelompok IAM Users

Admin ingin mengelompokkan 40 IAM Users berdasarkan pekerjaan dan memberikan policy yang sama kepada seluruh anggota kelompok dengan satu attachment. Entitas apa yang digunakan?

- A. IAM User individual.
- B. IAM Group.
- C. IAM Role yang memiliki nested IAM Users.
- D. IAM Policy sebagai tempat keanggotaan user.

### Q6 — Mitra eksternal

Perusahaan ingin mitra dari AWS Account berbeda dapat membaca objek S3 tertentu selama tujuh hari tanpa berbagi access keys permanen. Solusi paling tepat?

- A. IAM User perusahaan dengan static access keys yang dibagikan.
- B. Buat bucket public selama tujuh hari.
- C. Buat cross-account IAM Role dengan trust kepada principal mitra, izin S3 minimal, dan cabut akses di akhir periode.
- D. Berikan password AWS Account.

## Bagian B — Bonus Intermediate–Advanced

### Q7 — Permissions Boundary

Identity policy IAM Role mengizinkan `s3:GetObject` dan `s3:PutObject`, tetapi permissions boundary hanya mengizinkan `s3:GetObject`. Tidak ada faktor otorisasi lain. Izin efektif role?

- A. Keduanya karena identity policy.
- B. Hanya GetObject.
- C. Hanya PutObject.
- D. Keduanya ditolak karena ada boundary.

### Q8 — SAML vs SCIM

SSO karyawan melalui Microsoft Entra ID dan IAM Identity Center telah berjalan. Sekarang administrator ingin user dan group otomatis dibuat, diperbarui, dan dinonaktifkan mengikuti perubahan di Entra ID. Solusi?

- A. SAML assertion.
- B. AWS STS AssumeRole.
- C. SCIM provisioning.
- D. IAM Credential Report.

### Q9 — Unused access

Tim keamanan ingin laporan temuan IAM Roles dan permissions yang tidak digunakan selama periode analisis. Fitur apa yang paling sesuai?

- A. IAM Credential Report saja.
- B. CloudTrail Event History yang otomatis mengeluarkan unused-permissions findings.
- C. AWS Config tanpa analyzer IAM.
- D. IAM Access Analyzer untuk unused access.

### Q10 — Role chaining

Sebuah pipeline telah memakai temporary credentials suatu IAM Role, lalu memanggil `AssumeRole` untuk role kedua. Role tujuan mengizinkan durasi sesi hingga 12 jam. Batas maksimum sesi kedua saat role chaining melalui CLI/API?

- A. 15 menit.
- B. 1 jam.
- C. 4 jam.
- D. 12 jam.

### Q11 — Audit S3 GetObject

CloudTrail hanya mencatat management events. Security perlu mengetahui principal AWS yang memanggil `GetObject` untuk PDF tertentu. Perubahan yang diperlukan?

- A. Aktifkan CloudTrail S3 data events.
- B. Gunakan AWS Config untuk mendeteksi seluruh pembacaan object.
- C. Tambah metric CPU pada CloudWatch.
- D. Tidak perlu konfigurasi karena management events sudah mencakup GetObject.

### Q12 — Phishing-resistant MFA

Akun administrator production ingin dilindungi dari phishing OTP real-time. Metode paling sesuai?

- A. TOTP smartphone.
- B. SMS OTP.
- C. FIDO2 security key/passkey yang didukung.
- D. Hardware TOTP token.

### Q13 — iam:PassRole

DevOps Engineer memiliki `lambda:CreateFunction` dan ingin membuat Lambda memakai execution role tertentu, tetapi kekurangan `iam:PassRole`. Solusi least privilege?

- A. Tambah `sts:AssumeRole` untuk engineer.
- B. Tambah `lambda:InvokeFunction`.
- C. Izinkan `iam:PassRole` hanya pada ARN execution role dan batasi `iam:PassedToService` ke Lambda.
- D. Tambah `AdministratorAccess` pada execution role.

### Q14 — Confused deputy

Penyedia SaaS menggunakan cross-account roles milik banyak pelanggan. Perlindungan trust policy agar SaaS tidak keliru menggunakan role pelanggan lain?

- A. AdministratorAccess pada SaaS.
- B. `sts:ExternalId` unik bagi pelanggan sesuai integrasi SaaS.
- C. CloudTrail saja.
- D. Session duration 15 menit saja.

### Q15 — Semua akun dalam Organization

S3 bucket policy ingin mengizinkan principal dari anggota AWS Organization yang sama, termasuk akun baru, tanpa mendata Account IDs. Condition key yang tepat untuk menguji asal organisasi principal?

- A. `aws:SourceAccount`.
- B. `aws:ResourceOrgID`.
- C. `aws:PrincipalAccount` bernilai satu akun.
- D. `aws:PrincipalOrgID`.

### Q16 — ABAC

Role dan EC2 instance memiliki tag `Project`. Agar `ec2:StartInstances` hanya diizinkan jika tag pada principal sama dengan tag pada instance, condition apa yang tepat (tag hanya dikelola admin terpercaya)?

- A. `StringEquals` pada `ec2:ResourceTag/Project` terhadap `${aws:PrincipalTag/Project}`.
- B. `aws:PrincipalAccount` terhadap tag Project.
- C. `aws:RequestTag/Project` terhadap tag principal pada StartInstances.
- D. `aws:ResourceAccount` terhadap tag Project.

### Q17 — SSE-KMS

Spring Boot di ECS telah memiliki izin `s3:GetObject`, tetapi pembacaan S3 object yang dienkripsi menggunakan customer-managed KMS key ditolak pada `kms:Decrypt`. Apa yang dibutuhkan?

- A. Berikan `s3:ListBucket` saja.
- B. Matikan Block Public Access.
- C. Izinkan `kms:Decrypt` bagi role melalui IAM/KMS key policy yang sesuai.
- D. Berikan `s3:PutObject`.

### Q18 — Credentials provider chain

Spring Boot di ECS memakai AWS SDK for Java v2 default chain. Task Role sudah benar, tetapi CloudTrail menunjukkan IAM User lama karena container mendefinisikan `AWS_ACCESS_KEY_ID` dan `AWS_SECRET_ACCESS_KEY`. Solusi?

- A. Berikan S3 permissions ke ECS Task Execution Role.
- B. Hapus static credentials dari environment dan gunakan Task Role.
- C. Buat S3 bucket public.
- D. Berikan WebIdentity permission ke Task Execution Role.

---

**Selanjutnya:** [Kunci dan pembahasan](ANSWER-KEY.md). Penjelasan dalam file kunci singkat; perdalam topik melalui [studi kasus](ARCHITECTURE.md).
