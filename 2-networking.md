# Networking – AWS Interview Questions

## 1. What is a VPC and why it’s used
- **VPC (Virtual Private Cloud)**: A logically isolated network within AWS.
- Used to define **IP ranges, subnets, routing, and gateways**.
- Provides full control over network configuration and security.

---

## 2. Difference between Security Groups and NACLs
- **Security Groups**: Operate at instance level. Stateful (responses are automatically allowed). Default deny all inbound, allow all outbound.
- **NACLs (Network ACLs)**: Operate at subnet level. Stateless (rules apply both ways). Can explicitly allow or deny traffic.

---

## 3. Public vs Private subnet
- **Public Subnet**: Connected to the internet through an Internet Gateway. Instances get public IPs.
- **Private Subnet**: No direct internet access. Instances connect via NAT Gateway for outbound traffic.

---

## 4. What is an Internet Gateway and NAT Gateway
- **Internet Gateway**: Allows VPC resources to communicate with the internet. Required for public subnets.
- **NAT Gateway**: Allows private subnet instances to access the internet **without exposing them** to inbound traffic.
