# Serverless & Lambda – AWS Interview Questions

## 1. What is AWS Lambda and use cases
- **AWS Lambda**: Serverless compute service. Runs code without managing servers.
- **Use cases**: API backends, file processing, event-driven tasks, cron jobs.

---

## 2. Event sources for Lambda
- **S3 events** (file upload).
- **DynamoDB Streams**.
- **API Gateway**.
- **CloudWatch Events / EventBridge**.
- **SNS/SQS messages**.

---

## 3. Difference between Lambda and EC2
- **Lambda**: Event-driven, short-lived, no server management, pay-per-execution.
- **EC2**: Full VM, long-running processes, requires server management.

---

## 4. How to monitor Lambda functions
- Use **CloudWatch Logs** for execution logs.
- Use **CloudWatch Metrics** for duration, errors, throttles.
- Use **X-Ray** for tracing performance bottlenecks.
