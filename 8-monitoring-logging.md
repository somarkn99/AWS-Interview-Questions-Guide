# Monitoring & Logging – AWS Interview Questions

## 1. What is CloudWatch and CloudTrail
- **CloudWatch**: Monitoring service for logs, metrics, and alarms.
- **CloudTrail**: Records API calls and user activity for auditing.

---

## 2. Setting up alarms and notifications in CloudWatch
- Create metrics (CPU, memory, latency).
- Set alarm thresholds.
- Integrate with **SNS** for notifications (email, SMS, Lambda triggers).

---

## 3. How to monitor EC2, RDS, and Lambda performance
- **EC2**: CPU, memory, disk I/O, network traffic via CloudWatch.
- **RDS**: Query performance, connections, replication lag, storage.
- **Lambda**: Execution duration, concurrency, errors, throttles via CloudWatch & X-Ray.
