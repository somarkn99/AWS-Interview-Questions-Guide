# DevOps & CI/CD – AWS Interview Questions

## 1. Explain CodePipeline, CodeBuild, and CodeDeploy
- **CodePipeline**: Automates CI/CD workflow (source → build → deploy).
- **CodeBuild**: Builds and tests code.
- **CodeDeploy**: Deploys applications to EC2, Lambda, or on-premises.

---

## 2. Implementing blue-green deployments in AWS
- Deploy new version in a separate environment (green) while old version (blue) is live.
- Switch traffic using **Route 53**, **ALB**, or **CodeDeploy**.
- Ensures zero-downtime deployments.

---

## 3. What is CloudFormation and why it’s useful
- **CloudFormation**: Infrastructure as Code (IaC) service to define and provision resources via templates.
- Useful for automation, consistency, version control, repeatable deployments.

---

## 4. Difference between CloudFormation and Terraform
- **CloudFormation**: AWS-native IaC. Works only on AWS.
- **Terraform**: Open-source, multi-cloud IaC tool. Supports AWS and other providers.
