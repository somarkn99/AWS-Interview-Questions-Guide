# Storage – AWS Interview Questions

## 1. Difference between S3, EBS, and EFS
- **S3 (Simple Storage Service)**: Object storage. Highly durable, scalable, used for files, backups, media.
- **EBS (Elastic Block Store)**: Block storage. Attached to EC2, used as OS/data volumes.
- **EFS (Elastic File System)**: File storage. Shared, scalable, network file system.

---

## 2. S3 versioning and lifecycle policy
- **Versioning**: Keeps multiple versions of an object to protect against accidental deletion/overwrite.
- **Lifecycle Policy**: Automates moving objects between storage classes (e.g., S3 Standard → Glacier). Reduces cost.

---

## 3. How to secure S3 buckets
- Block public access by default.
- Use **bucket policies** and **IAM policies** for fine-grained access.
- Enable **encryption** (SSE-S3, SSE-KMS).
- Enable **logging and monitoring** (CloudTrail, CloudWatch).

---

## 4. Glacier and its use cases
- **S3 Glacier**: Archival storage with low cost but high retrieval time (minutes to hours).
- **Use cases**: Long-term backups, compliance data, rarely accessed archives.
