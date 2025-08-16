# Databases – AWS Interview Questions

## 1. Differences between RDS, Aurora, DynamoDB, and Redshift
- **RDS**: Managed relational database (supports MySQL, PostgreSQL, etc.).
- **Aurora**: AWS proprietary relational DB, MySQL/Postgres-compatible. Faster & more scalable.
- **DynamoDB**: NoSQL database. Fully managed, key-value and document store.
- **Redshift**: Data warehouse optimized for analytics and BI.

---

## 2. Multi-AZ deployment in RDS
- Provides **high availability** by automatically replicating data to a standby instance in another AZ.
- Failover happens automatically during outages or maintenance.

---

## 3. When to choose NoSQL over SQL in AWS
- Use **NoSQL (DynamoDB)** when:
    - Data is unstructured or semi-structured.
    - Applications need high scalability and low-latency reads/writes.
    - Example: Gaming leaderboards, IoT data, real-time apps.
