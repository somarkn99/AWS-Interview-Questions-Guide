# EC2 & Compute – AWS Interview Questions

## 1. Differences between On-Demand, Reserved, and Spot instances
- **On-Demand**: Pay-as-you-go, no commitment. Flexible but most expensive.
- **Reserved**: Commit for 1 or 3 years. Much cheaper (up to 75% off). Best for predictable workloads.
- **Spot**: Use spare AWS capacity at huge discounts (up to 90%). Can be interrupted anytime. Best for flexible/batch workloads.

---

## 2. What is an AMI? How to create a custom AMI
- **AMI (Amazon Machine Image)**: A template that contains OS, software, and configurations to launch EC2 instances.
- **Creating a custom AMI**:
    1. Launch and configure an EC2 instance.
    2. Install required applications.
    3. Create an image from the instance (via console or CLI).
    4. Use this AMI to launch identical instances.

---

## 3. How Auto Scaling works
- Auto Scaling automatically **adjusts the number of EC2 instances** based on demand.
- Uses **launch templates/configurations** and **scaling policies**.
- Ensures:
    - High availability (adds instances during peak).
    - Cost efficiency (removes instances when demand drops).

---

## 4. Difference between vertical and horizontal scaling
- **Vertical Scaling**: Increasing instance size (e.g., t2.micro → m5.large). Limited by hardware capacity.
- **Horizontal Scaling**: Adding more instances (scaling out). Works well with load balancers. Supports high availability & fault tolerance.
