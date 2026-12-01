# Module 02 — Kunci Jawaban & Pembahasan IAM

**Cakupan:** 6 soal utama adaptasi sumber + 12 soal bonus orisinal. Redaksi Q5 diperjelas karena pertanyaan asli menyebut entitas yang “mendefinisikan permissions” tetapi kuncinya menyebut IAM Groups; versi ini menguji fungsi yang benar: _grouping users and attaching policy_. Tidak ada jawaban pengguna atau skor pribadi yang diterbitkan di dokumen publik.

## Bagian A — 6 soal utama

| Soal | Kunci | Alasan inti                                                                                                                               |
| ---- | :---: | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Q1   | **C** | EC2 Instance Profile menyediakan IAM Role dengan temporary credentials; tidak perlu static access keys di source code.                    |
| Q2   | **B** | IAM Policy Conditions dapat memeriksa konteks MFA pada sesi IAM User legacy. MFA Console tidak otomatis berlaku pada static CLI keys.     |
| Q3   | **B** | Applicable Explicit Deny mengalahkan Allow, tidak dipengaruhi urutan policy.                                                              |
| Q4   | **C** | SAML 2.0 mendukung federation corporate IdP; praktik umum multi-account melalui IAM Identity Center.                                      |
| Q5   | **B** | IAM Group mengelompokkan IAM Users; attached policies diwarisi anggota, dan group tidak dapat di-nest.                                    |
| Q6   | **C** | Cross-account Role + Trust Policy + izin S3 minimal memungkinkan mitra menggunakan temporary credentials. Cabut trust setelah tujuh hari. |

**Catatan Q2:** Condition `aws:MultiFactorAuthPresent` tidak selalu hadir untuk seluruh jenis credential/request. Desain policy, pemakaian `BoolIfExists` untuk Deny tertentu, dan pilihan federation perlu divalidasi sesuai skenario; jangan menempel policy contoh secara universal.

**Catatan Q6:** Role session tidak berlaku tujuh hari dalam sekali penerbitan. Akses tersedia selama periode yang ditentukan melalui sesi-sesi sementara; pada akhir periode, hapus/ubah trust atau kontrol akses, dan pertimbangkan sesi aktif saat melakukan pencabutan akses.

## Bagian B — 12 soal bonus

| Soal | Kunci | Alasan inti                                                                                                                 |
| ---- | :---: | --------------------------------------------------------------------------------------------------------------------------- |
| Q7   | **B** | Permissions boundary menetapkan maksimum izin; tanpa Allow di boundary untuk PutObject, izin PutObject tidak efektif.       |
| Q8   | **C** | SCIM menyinkronkan siklus hidup user/group; SAML digunakan untuk federation/login.                                          |
| Q9   | **D** | IAM Access Analyzer jenis unused access menghasilkan temuan izin dan peran yang tidak digunakan.                            |
| Q10  | **B** | STS role chaining membatasi durasi sesi role kedua hingga satu jam.                                                         |
| Q11  | **A** | Pembacaan object S3 adalah CloudTrail data events, perlu diaktifkan secara sesuai.                                          |
| Q12  | **C** | FIDO2 security key/passkey lebih tahan phishing daripada kode OTP.                                                          |
| Q13  | **C** | Engineer memerlukan `iam:PassRole` agar dapat meneruskan execution role ke Lambda; perlu target role dan layanan spesifik.  |
| Q14  | **B** | `sts:ExternalId` membatasi konteks trust ketika SaaS melayani banyak pelanggan, membantu mencegah confused deputy.          |
| Q15  | **D** | `aws:PrincipalOrgID` menguji organisasi asal principal untuk kebijakan resource.                                            |
| Q16  | **A** | ABAC membandingkan tag pada principal dan resource untuk otorisasi berbasis atribut.                                        |
| Q17  | **C** | Object terenkripsi SSE-KMS memerlukan otorisasi KMS Decrypt di samping izin S3; pastikan key policy/IAM sesuai.             |
| Q18  | **B** | Environment AWS keys mendahului ECS Task Role dalam default credentials chain; hapus static keys yang mengesampingkan role. |

## Salah kaprah yang sering muncul

**Trust Policy vs Permissions Policy** — Trust menentukan WHO boleh assume; permission menentukan WHAT yang boleh dilakukan setelah assume. Policy dengan Allow S3 tidak membantu EC2 jika role tidak bisa digunakan EC2.

**IAM Group vs IAM Role** — Group untuk kumpulan IAM Users di satu account. Role dipakai melalui trust relationship untuk principal yang dipercaya; role tidak menerima anggota seperti group.

**IAM Identity Center vs SAML vs SCIM** — Identity Center adalah layanan pengelolaan workforce access; SAML protokol federation; SCIM sinkronisasi identitas. Ketiganya dapat saling melengkapi.

**Temporary Credentials vs Least Privilege** — Credential sementara membatasi durasi; least privilege membatasi tindakan/resource. Keduanya dibutuhkan.

**Resource ARN pada S3** — `s3:ListBucket` memakai ARN bucket, `s3:GetObject`/`PutObject` memakai ARN object.

**AccessDenied sesudah AssumeRole sukses** — Umumnya mulai pemeriksaan pada permission action+resource+condition, lalu cek SCP, boundary, resource policy, key policy, dan explicit deny lain.

**Audit AWS vs audit aplikasi** — CloudTrail mencatat aktivitas AWS API sesuai konfigurasi, bukan otomatis semua keputusan bisnis user Spring Security.

## References

- [AWS IAM policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [STS AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
- [AWS IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
