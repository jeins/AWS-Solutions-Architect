# Module 02 — Architecture & Studi Kasus IAM

Contoh berikut menekankan keterkaitan konsep IAM dengan Java/Spring Boot, ECS/EC2, dan deployment melalui GitHub Actions. Semua ARN, bucket, account ID, dan repository adalah placeholder. Jangan menerapkan policy tanpa validasi dan pengujian.

## A. Trust Policy vs Permissions Policy dengan analogi sederhana

Sebuah perusahaan memiliki kartu akses server.

- **Trust Policy = siapa yang boleh menerima kartu?** (`Principal` + mekanisme AssumeRole).
- **Permissions Policy = pintu mana yang boleh dibuka dengan kartu?** (`Action`, `Resource`, `Condition`).

```mermaid
flowchart LR
    A[Trusted principal] -->|Apakah boleh assume?| B[Role Trust Policy]
    B -->|Jika diizinkan| C[IAM Role Session]
    C -->|Apa yang diizinkan?| D[Permissions Policy + kontrol lain]
    D -->|Allow| E[AWS Resource]
    D -->|Deny| F[AccessDenied]
```

Keduanya diperlukan untuk skenario Role umum. Sebagai tambahan, policy lain (SCP, bucket policy, KMS key policy, permissions boundary) dapat membatasi izin efektif.

## B. Spring Boot ECS Fargate → S3 invoice

**Kebutuhan:** Container Spring Boot perlu mengunggah dan membaca PDF dalam `invoices/`, tanpa boleh menghapus object.

```mermaid
flowchart LR
    A[ECS Fargate Task: Spring Boot] --> B[Task Role]
    B -->|s3:GetObject, s3:PutObject| C[S3 invoices/*]
    D[ECS/Fargate runtime] --> E[Task Execution Role]
    E --> F[ECR image / CloudWatch Logs]
```

Task Role dan Task Execution Role harus dibedakan. Task Role digunakan kode aplikasi; Execution Role digunakan layanan ECS/Fargate untuk kebutuhan platform.

**Task Role permissions**:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "InvoiceObjectsReadWrite",
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::example-invoices/invoices/*"
  }]
}
```

**Java 21 / AWS SDK for Java 2.x** (dependensi AWS SDK S3 harus tersedia):

```java
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;

public final class AwsClients {
    public static S3Client s3() {
        return S3Client.builder()
                .region(Region.AP_SOUTHEAST_3)
                .build(); // DefaultCredentialsProviderChain
    }
}
```

SDK mencari credentials dari provider chain. Jika environment menyediakan static AWS keys, key tersebut mungkin digunakan **alih-alih Task Role**. Pantau CloudTrail untuk mendeteksi identitas yang sebenarnya melakukan AWS API calls.

**Risiko aplikasi multi-tenant:** Task Role tidak mengetahui end-user yang login di Spring Security. Backend wajib memvalidasi tenant ownership sebelum membaca key invoice tertentu. IAM tidak menggantikan otorisasi bisnis.

## C. GitHub Actions → OIDC → STS → S3 → SSM → EC2

### C1. Tujuan dan komponen

Deployment jar Spring Boot ke EC2 tanpa menyimpan AWS access keys atau SSH private key di GitHub Secrets.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub Actions
    participant OIDC as GitHub OIDC
    participant STS as AWS STS
    participant S3 as S3 Artifacts
    participant SSM as AWS Systems Manager
    participant EC2 as EC2 + SSM Agent
    Dev->>GH: Push/merge ke branch yang disetujui
    GH->>GH: Build + test JAR
    GH->>OIDC: Minta signed OIDC JWT
    OIDC-->>GH: JWT dengan iss/aud/sub
    GH->>STS: AssumeRoleWithWebIdentity(JWT)
    STS->>STS: Validasi issuer, audience, subject & trust
    STS-->>GH: Temporary AWS credentials
    GH->>S3: PutObject release/<SHA>/app.jar
    GH->>SSM: SendCommand deploy untuk EC2 target
    SSM->>EC2: SSM Agent menerima command
    EC2->>S3: GetObject menggunakan EC2 Instance Role
    EC2->>EC2: Verifikasi + restart + health check
    EC2-->>SSM: Status eksekusi
    GH->>SSM: GetCommandInvocation / wait
```

**Bukan OIDC yang mengirim file ke EC2.** OIDC mengautentikasi workflow untuk mendapatkan sesi AWS sementara. Deployment dilakukan dengan izin API S3 dan SSM.

### C2. Dua IAM Roles yang berbeda

| Role | Trust | Permissions |
|---|---|---|
| `GitHubDeploymentRole` | Federated GitHub OIDC provider + claims | Upload artifact S3, invoke target SSM document/instance, baca status command |
| `EC2ApplicationRole` | EC2 service principal | Baca artifact S3, akses API SSM yang diperlukan agent |

**Trust Policy GitHub contoh (subject format legacy/konvensional):**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:example-org/invoice-service:ref:refs/heads/main"
      }
    }
  }]
}
```

**Penting:** GitHub dapat menggunakan format `sub` berbeda ketika GitHub Environments atau subject customization dipakai. Pastikan policy cocok dengan klaim aktual dari konfigurasi repository/organization, bukan copy-paste contoh. Terapkan protected branches, workflow approval, dan pembatasan trust yang ketat.

### C3. CI/CD workflow minimal (konseptual)

```yaml
name: Build and Deploy Spring Boot
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - run: ./mvnw -B clean verify
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubDeploymentRole
          aws-region: ap-southeast-3
      - run: aws sts get-caller-identity
      - name: Upload artifact
        run: aws s3 cp target/invoice-service.jar s3://example-artifacts/releases/${GITHUB_SHA}/app.jar
      - name: Request deployment
        run: |
          aws ssm send-command \
            --instance-ids i-0123456789abcdef0 \
            --document-name MyRestrictedDeploymentDocument \
            --parameters "commitSha=${GITHUB_SHA}"
```

**Bukan pipeline production siap pakai**: implementasikan dokumen SSM custom dengan parameter tervalidasi, integrity verification, `wait`/polling status, idempotency, health check, rollback, CI test gates, dan pembatasan izin yang ketat. Untuk production, pin GitHub Actions ke commit SHA terverifikasi dan gunakan versions yang telah ditinjau. S3 bucket/versioning, KMS, dan VPC endpoints dapat membutuhkan izin/config tambahan.

### C4. Troubleshooting authorization

| Gejala | Mulai periksa |
|---|---|
| STS `AssumeRoleWithWebIdentity` gagal | OIDC provider, issuer/audience/subject, role trust policy |
| STS sukses, `s3:PutObject` gagal | GitHub role permissions, S3 bucket policy, ARN, SCP, KMS |
| Upload sukses, `ssm:SendCommand` gagal | GitHub role permissions ke SSM document **dan** target instance, SCP/boundary |
| SSM sukses, EC2 tidak bisa unduh S3 | EC2 **instance role** permissions, bucket policy/KMS, connectivity |
| EC2 berstatus unmanaged/offline | SSM Agent, instance role, network endpoint routes |
| Deploy sukses tetapi aplikasi tidak sehat | logs aplikasi, JVM, port, konfigurasi secrets, health checks |

**Peringatan security:** SSM `AWS-RunShellScript` berpotensi mengeksekusi shell commands dengan privilege tinggi. Membatasi penggunaan SSM document dan target instance adalah keharusan. Pertimbangkan dokumen deployment khusus daripada arbitrarily executing shell.

### C5. Trade-off: SSM vs CodeDeploy

| Mekanisme | Kelebihan | Kekurangan |
|---|---|---|
| GitHub + S3 + SSM | Fleksibel, tanpa port SSH terbuka, mudah untuk satu instance | Perlu merancang script, health check, rollout, rollback sendiri |
| GitHub + CodeDeploy ke EC2 | Deployment lifecycle dan strategi lebih terstruktur | Tambahan layanan, konfigurasi, dan proses operasi |
| Immutable EC2 AMI + ASG | Mengurangi drift, cocok rolling replacement | Membutuhkan image pipeline dan orchestration lebih matang |

## D. S3 + KMS: GetObject AccessDenied meskipun punya Allow

Jika objek S3 memakai SSE-KMS customer managed key, operasi GetObject membutuhkan akses object yang sesuai **dan** otorisasi `kms:Decrypt` melalui kebijakan IAM/KMS yang berlaku. Jangan menonaktifkan Block Public Access untuk mengatasi error KMS.

## E. Least Privilege dan blast radius

Microservice InvoiceService yang hanya boleh Get/Put pada `invoices/*` tetap bisa membaca/menimpa data dalam prefix tersebut jika diretas. Permissions granular mengecilkan blast radius, bukan menghilangkannya. Gunakan application authorization, S3 versioning/retention bila sesuai, CloudTrail data events untuk kebutuhan audit object, dan hindari IAM policy `Action: "*"` pada workload aplikasi.

## Referensi teknis

- [AWS IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [AWS STS AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)
- [GitHub OIDC di AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [ECS Task Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)
- [ECS Task Execution Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)
- [AWS Systems Manager Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [Default credentials provider chain (Java 2.x)](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html)
