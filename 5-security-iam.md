# Security & IAM – AWS Interview Questions

## 1. What is IAM and roles, policies, groups
- **IAM (Identity and Access Management)**: Manages access to AWS resources.
- **Users**: Individual accounts.
- **Groups**: Collection of users.
- **Roles**: Temporary access permissions assigned to entities (e.g., EC2).
- **Policies**: JSON documents defining permissions.

---

## 2. Difference between instance role and user role
- **Instance Role**: Assigned to EC2 instance to allow AWS services access (no keys stored locally).
- **User Role**: Assigned to a person (developer, admin). Requires login and credentials.

---

## 3. Principle of least privilege
- Always grant the **minimum permissions required** to perform a task.
- Reduces security risks by limiting exposure.

---

## 4. How to rotate keys securely
- Use **AWS Secrets Manager** or **Systems Manager Parameter Store**.
- Automate rotation.
- Avoid hardcoding keys in code. Use environment variables or IAM roles instead.
