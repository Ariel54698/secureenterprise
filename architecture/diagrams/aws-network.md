# AWS Network Design

## 1. Overview

Customer360 will be deployed inside a dedicated production VPC.

The network design separates internet-facing, application, database, and
management-related components.

The architecture will use two Availability Zones to support high availability.

## 2. VPC Address Range

Production VPC:

- CIDR: 10.20.0.0/16
- Region: eu-central-1
- Availability Zones:
  - eu-central-1a
  - eu-central-1b

The /16 range provides sufficient address space for future growth.

## 3. Subnet Design

| Subnet Name | Availability Zone | CIDR | Purpose |
|---|---|---|---|
| public-a | eu-central-1a | 10.20.10.0/24 | Public load balancer and NAT Gateway |
| public-b | eu-central-1b | 10.20.11.0/24 | Public load balancer and NAT Gateway |
| application-a | eu-central-1a | 10.20.20.0/24 | Private application servers |
| application-b | eu-central-1b | 10.20.21.0/24 | Private application servers |
| database-a | eu-central-1a | 10.20.30.0/24 | Private database resources |
| database-b | eu-central-1b | 10.20.31.0/24 | Private database resources |
| management-a | eu-central-1a | 10.20.40.0/24 | Security and management services |
| management-b | eu-central-1b | 10.20.41.0/24 | Security and management services |

## 4. Public Subnets

Public subnets will contain only components that require direct internet
connectivity.

Approved components:

- Internet-facing Application Load Balancer
- NAT Gateway
- Network security services where required

Application servers and databases must not be placed in public subnets.

## 5. Application Subnets

Application servers will be deployed in private subnets.

Requirements:

- No public IP addresses
- Inbound traffic only from the Application Load Balancer
- Outbound traffic through controlled NAT or VPC endpoints
- Administrative access through AWS Systems Manager
- No direct SSH or RDP access from the internet

## 6. Database Subnets

Database resources will be deployed in isolated private subnets.

Requirements:

- No public IP address
- No direct internet route
- Inbound traffic only from approved application security groups
- Encryption using AWS KMS
- Automated backups
- Multi-AZ deployment

## 7. Management Subnets

Management subnets will support security and operational services.

Possible components:

- Logging collectors
- Internal security tools
- Directory integration services
- Monitoring components

Direct administrative access will primarily use AWS Systems Manager Session
Manager instead of bastion hosts.

## 8. Internet Connectivity

The Internet Gateway will be attached to the VPC.

Only public subnet route tables will contain a direct route to the Internet
Gateway.

Example:

- 0.0.0.0/0 → Internet Gateway

Private application subnets may use a NAT Gateway for outbound access.

Database subnets will not have a default internet route.

## 9. Cost-Controlled Lab Design

The enterprise target design includes one NAT Gateway in each Availability
Zone.

For the hands-on lab, the implementation may use:

- One temporary NAT Gateway
- VPC endpoints
- Temporary internet access during deployment
- Resource deletion after validation

This reduces project costs while preserving the enterprise design in the
documentation.

## 10. VPC Endpoints

The following VPC endpoints should be considered:

- Amazon S3
- AWS Systems Manager
- SSM Messages
- EC2 Messages
- AWS Secrets Manager
- Amazon CloudWatch Logs
- AWS KMS

VPC endpoints reduce dependency on public internet access.

## 11. On-Premises Connectivity

The target architecture includes a Site-to-Site VPN between:

- On-premises network: 10.10.0.0/16
- AWS production VPC: 10.20.0.0/16

The VPN will support approved communication only.

Examples:

- Active Directory integration
- Internal application communication
- Centralized monitoring
- Administrative services

The VPN must not provide unrestricted access to the entire AWS environment.

## 12. Routing Principles

### Public Route Table

- Local VPC route
- 0.0.0.0/0 → Internet Gateway

### Application Route Table

- Local VPC route
- 0.0.0.0/0 → NAT Gateway
- On-premises routes → VPN Gateway

### Database Route Table

- Local VPC route
- Approved on-premises routes where required
- No default internet route

### Management Route Table

- Local VPC route
- Approved on-premises routes
- Controlled outbound route if required

## 13. Network Security Principles

The network will follow these principles:

1. Default deny
2. Least privilege
3. No direct database exposure
4. No direct administrative access from the internet
5. Segmentation between application tiers
6. Controlled outbound access
7. Centralized network logging
8. Redundant architecture across two Availability Zones
9. Security groups used as the primary workload firewall
10. Network ACLs used only for broad subnet-level controls

## 14. Logging Requirements

The following network logs will be enabled:

- VPC Flow Logs
- Application Load Balancer access logs
- AWS WAF logs
- VPN logs
- Route and configuration changes through CloudTrail

Logs will be forwarded to a centralized logging location.