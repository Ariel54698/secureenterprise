# Security Group Matrix

## 1. Overview

Security groups will enforce communication between system components.

Rules will reference security groups instead of broad IP ranges whenever
possible.

## 2. Security Groups

### SG-ALB

Purpose:

Protect the internet-facing Application Load Balancer.

Inbound:

| Source | Protocol | Port | Purpose |
|---|---|---:|---|
| Internet | TCP | 443 | HTTPS access |
| Internet | TCP | 80 | Redirect to HTTPS |

Outbound:

| Destination | Protocol | Port | Purpose |
|---|---|---:|---|
| SG-APP | TCP | 8080 | Forward traffic to application |

### SG-APP

Purpose:

Protect the private application servers.

Inbound:

| Source | Protocol | Port | Purpose |
|---|---|---:|---|
| SG-ALB | TCP | 8080 | Application traffic |

Outbound:

| Destination | Protocol | Port | Purpose |
|---|---|---:|---|
| SG-RDS | TCP | 5432 | PostgreSQL database access |
| VPC Endpoints | TCP | 443 | AWS service access |
| Approved Internet Destinations | TCP | 443 | Controlled updates |

### SG-RDS

Purpose:

Protect the private database.

Inbound:

| Source | Protocol | Port | Purpose |
|---|---|---:|---|
| SG-APP | TCP | 5432 | Application database connection |

Outbound:

No unrestricted outbound access is required.

### SG-MANAGEMENT

Purpose:

Protect internal management and security services.

Inbound:

| Source | Protocol | Port | Purpose |
|---|---|---:|---|
| On-Prem Management Network | TCP | 443 | Approved management access |
| Approved Internal Systems | TCP | Required ports only | Monitoring and security services |

Outbound:

Restricted to approved AWS and internal services.

## 3. Prohibited Rules

The following rules are prohibited:

- SSH from 0.0.0.0/0
- RDP from 0.0.0.0/0
- Database access from 0.0.0.0/0
- All traffic between all security groups
- Broad access from vendor networks
- Permanent administrative access from personal IP addresses

## 4. Administrative Access

Administrative access will use:

- AWS IAM Identity Center
- MFA
- Temporary IAM roles
- AWS Systems Manager Session Manager

Direct inbound SSH and RDP rules will not be created for normal administration.

## 5. Review Requirements

Security group rules must include:

- Business purpose
- Owner
- Source
- Destination
- Port
- Protocol
- Expiration date where temporary
- Approval reference

Rules must be reviewed periodically.