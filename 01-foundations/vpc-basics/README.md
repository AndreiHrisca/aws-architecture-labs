# Lab: VPC Basics

## Objective

This lab focuses on understanding the **fundamental networking building blocks in AWS**.

The goal is to design and deploy a basic but well-structured VPC that clearly demonstrates how traffic flows in and out of AWS resources, and how network-level security is enforced.

---

## Architecture Overview

The architecture includes:
- A custom VPC
- A public subnet
- Internet Gateway
- Route Table
- Security Group
- A single EC2 instance for validation

This lab intentionally avoids unnecessary complexity to keep the focus on **network fundamentals**.

*(See architecture diagram in the `diagrams/` folder.)*

---

## Key Design Decisions

- A **custom VPC** is used instead of the default VPC to fully control networking.
- The subnet is configured as **public** to simplify initial access and testing.
- **Security Groups** are used as the primary network security mechanism.
- Network ACLs are left open to avoid overlapping responsibilities at this stage.

---

## Security Considerations

- Only required inbound ports are allowed.
- Security Groups are stateful and scoped to the VPC.
- No hardcoded credentials are used.
- SSH access should be restricted further in real environments.

---

## Cost Considerations

- Uses a single EC2 instance with a small instance type.
- No NAT Gateway is deployed to avoid unnecessary cost.
- Designed to stay within AWS free tier where possible.

---

## How to Deploy

```bash
cd terraform
terraform init
terraform apply
terraform destroy