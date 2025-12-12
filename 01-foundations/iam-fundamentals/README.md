# Lab: IAM Fundamentals

## Objective

This lab focuses on **AWS Identity and Access Management (IAM)** and the correct separation between identities and permissions.

The objective is to understand how AWS authorization works and how to apply **least privilege principles** from the beginning.

---

## Architecture Overview

The lab includes:
- IAM users (for limited administrative scenarios)
- IAM roles (for AWS services)
- IAM policies (managed and inline)
- Trust relationships

No compute resources are deployed. The focus is purely on **identity and access design**.

*(See IAM model diagram in the `diagrams/` folder.)*

---

## Key Design Decisions

- IAM roles are preferred over long-lived credentials.
- Permissions are attached to roles, not users.
- Policies are scoped to the minimum required actions.
- Trust relationships are explicitly defined.

---

## Security Considerations

- Avoids the use of access keys where possible.
- Demonstrates separation of duties.
- Highlights common IAM anti-patterns (overly permissive policies).

---

## Cost Considerations

- IAM itself has no direct cost.
- Incorrect IAM design can indirectly increase costs by enabling misuse or overprovisioning.

---

## How to Deploy

```bash
cd terraform
terraform init
terraform apply
terraform destroy