# ECS Fargate Infrastructure with Terraform

This project provisions an **ECS Fargate** environment on AWS using **Terraform**. It sets up a complete infrastructure to run containerized applications in a scalable and secure manner.

---

##  Features
- **VPC with 2 Subnets** (for high availability)
- **Internet Gateway & Route Tables** for public networking
- **Security Group** with inbound/outbound rules
- **Application Load Balancer (ALB)** with target group & listener
- **ECS Cluster & Fargate Service**
- **ECS Task Definition** for running containerized workloads
- **IAM Roles & Policies** for ECS tasks and services

---

##  Terraform Resources
The following resources are managed in the Terraform state:

- **Networking**
  - `aws_vpc.vpc`
  - `aws_subnet.subnet1`, `aws_subnet.subnet2`
  - `aws_internet_gateway.IG`
  - `aws_route_table.RT`
  - `aws_route_table_association.RTA1`, `aws_route_table_association.RTA2`
  - `aws_security_group.SG`

- **Load Balancer**
  - `aws_lb.LB`
  - `aws_lb_target_group.TG`
  - `aws_alb_listener.Listener`

- **ECS & IAM**
  - `aws_ecs_cluster.ECS`
  - `aws_ecs_task_definition.TD`
  - `aws_ecs_service.ECS-Service`
  - `aws_iam_role.iam-role`
  - `aws_iam_role_policy.iam-policy`

---

##  Prerequisites
- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= 1.0
- AWS CLI configured with valid credentials
- Docker (for building and pushing images to ECR)

---

## ⚙️ Usage

1. **Clone the repository**
```bash
   git clone https://github.com/edwarddume55/aws_ecs_fargate_tf.git
   cd EcsFarget_Iac
```
2. **Initialize Terraform**
```bash
terraform init
```
3. **Validate configuration**
```bash
terraform validate
```
4. **Plan the infrastructure**
```bash
terraform plan
```
5. **Apply changes**
```bash
terraform apply -auto-approve
```
6. **Destroy resources (when no longer needed)**
```bash
terraform destroy -auto-approve
```
---
## Deployment Workflow
1. **Build Docker Image**
```bash
docker build -t my-app:latest .
```
2. **Tag & Push to ECR**

```bash
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account_id>.dkr.ecr.<region>.amazonaws.com
docker tag my-app:latest <account_id>.dkr.ecr.<region>.amazonaws.com/my-app:latest
docker push <account_id>.dkr.ecr.<region>.amazonaws.com/my-app:latest
```
3. **Update Task Definition with the new image**
4. **Re-deploy ECS Service via Terraform or AWS CLI**
---