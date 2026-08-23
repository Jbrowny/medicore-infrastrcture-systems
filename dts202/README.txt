## Project Overview

This repository contains the design, deployment evidence, security configuration and compliance documentation for a secure AWS cloud infrastructure created for MediCore Health Systems.

MediCore is a fictional UK digital health organisation supporting three NHS Trusts and processing approximately 140,000 patient records. The infrastructure was designed to protect special-category health data and provide evidence supporting UK GDPR and NHS Data Security.

The deployment uses a three-tier AWS architecture consisting of:

- A public tier containing the Application Load Balancer and Bastion Host.
- A private tier containing the web/application instances.
- A restricted tier containing the database services.
- Private and encrypted storage for static files and backups.
- CloudWatch monitoring and SNS security notifications.
- Auto Scaling and load-balancing controls for resilience.


## Architecture Diagram

Found in /analysis

The infrastructure is deployed in the AWS Europe (London) Region:

- **AWS Region:** `eu-west-2`
- **VPC:** `medicore-vpc`
- **VPC CIDR:** `10.0.0.0/16`

### Network tiers

| Tier | AWS resources | Purpose |
|---|---|---|
| Public | Application Load Balancer and Bastion Host | Controlled external and administrative entry points |
| Private | Web/application EC2 instances and Auto Scaling Group | Runs the MediCore application without public IP addresses |
| Restricted | Database EC2 VM and Amazon RDS PostgreSQL | Protects patient-record storage from direct internet access |

---

## AWS Resources

| Resource | Name | Security purpose |
|---|---|---|
| VPC | `medicore-vpc` | Provides an isolated network boundary |
| Internet Gateway | `medicore-igw` | Internet connectivity for approved public resources |
| Bastion Host | `medicore-bastion-vm` | Controlled administrative entry point |
| Application Load Balancer | `medicore-web-alb` | Distributes application traffic to healthy targets |
| Target Group | `medicore-web-target-group` | Performs HTTP application health checks |
| Auto Scaling Group | `medicore-web-asg` | Maintains web-tier capacity and replaces failed instances |
| Web EC2 instances | Created by the Auto Scaling Group | Hosts the web/application workload |
| Database VM | `medicore-db-vm` | Dedicated database-tier Ubuntu VM |
| Managed database | `medicore-rds-db` | Encrypted PostgreSQL database |
| S3 bucket | `medicore-private-backups-[suffix]` | Private static-file and backup storage |
| SNS topic | `medicore-security-alerts` | Delivers monitoring notifications |

---

## Security Architecture

### Security groups

#### `medicore-sg-alb`

- Inbound HTTP `80` and HTTPS `443` from approved internet sources.
- Outbound HTTP `80` to `medicore-sg-web`.

#### `medicore-sg-bastion`

- Inbound SSH `22` from the approved administrator IP only.
- Outbound administrative access to private instances.

#### `medicore-sg-web`

- Inbound HTTP `80` from `medicore-sg-alb`.
- Inbound SSH `22` from `medicore-sg-bastion`.
- Outbound PostgreSQL `5432` to the database tier.

#### `medicore-sg-db`

- Inbound PostgreSQL `5432` from `medicore-sg-web` only.
- No database access from `0.0.0.0/0`.
- RDS is configured as not publicly accessible.

AWS security groups are allow-based and deny unsolicited inbound traffic unless a matching rule exists.

### Encryption

The following protection was configured or specified:

- RDS encryption at rest.
- S3 default encryption.
- EBS volume encryption.
- HTTPS/TLS for application traffic in transit.
- PostgreSQL TLS for the production-equivalent database connection.
- S3 Block Public Access enabled.
- S3 versioning enabled.
- RDS automated backup retention set to at least seven days.

Account Details of the AWS deployment do not need to be stored in this repository. Please note that the AWS account has been suspended due to the free trial, please let me know if you need the credentials of this account.

---

## IAM Role Separation

Five IAM roles were created to separate operational responsibilities:

| Role | Purpose |
|---|---|
| `clinical-read-only` | Read authorised clinical objects without modification rights |
| `clinical-write` | Create or update authorised clinical objects |
| `db-admin` | Manage the RDS configuration and database snapshots |
| `monitoring-only` | View CloudWatch metrics, alarms and logs |
| `backup-operator` | Operate approved backup and recovery processes |

AWS-managed policy was used in the assessment environment, the production recommendation is to replace it with a custom policy.

---

## Monitoring and Alerting

CloudWatch alarms monitor the health, utilisation and availability of the deployment.

| Alarm | Metric | Threshold | Initial response |
|---|---|---|---|
| `medicore-alert-web-cpu-high` | Web EC2 CPU utilisation | Greater than 70% for three minutes | Investigate abnormal load or possible denial-of-service activity |
| `medicore-alert-db-vm-cpu-high` | Database VM CPU utilisation | Greater than 70% for three minutes | Investigate abnormal database processing |
| `medicore-alert-ec2-status-check-failed` | EC2 status check | One or more failures | Begin availability incident triage |
| `medicore-alert-rds-cpu-high` | RDS CPU utilisation | Greater than 70% for three minutes | Investigate database workload and access patterns |
| `medicore-alert-rds-storage-low` | RDS free storage | Less than 2 GB | Protect database availability and backup capacity |

Alarm notifications are sent to:

`medicore-security-alerts`

The actions taken after an alert are documented in:

`/compliance/MediCore-IRP-v1.md`

---

## Scalability and High Availability

The web tier uses:

- An Application Load Balancer.
- An HTTP health check returning status code `200`.
- An Auto Scaling Group with a minimum of two instances.
- A maximum capacity of four instances.
- A target CPU utilisation threshold of 70%.
- Automatic replacement of unhealthy instances.
- Deployment across multiple Availability Zones where permitted by the assessment account.


## Container Security

The `/docker` directory contains:

- A multi-stage `Dockerfile`.
- A `docker-compose.yml` file.
- Docker secrets configuration.
- Trivy scanning evidence.
- `vulnerability-notes.md`.

All critical vulnerabilities were documented and justified in /docker/vulnerability-notes.txt

---

## Kubernetes Configuration

The `/kubernetes` directory contains:

- `deployment.yaml`
- `service.yaml`

---

## Data Visualisation and Analysis

The `/analysis` directory contains:

- The Power BI report.
- Written analysis and recommendations.

Synthetic Data was used in Power BI report

The analysis is referenced by the relevant risks in the MediCore Security Risk Register.

---

## Deployment Instructions

### Prerequisites

Before deploying, ensure access to:

- An AWS assessment or education account.
- AWS Region `eu-west-2`.
- GitHub.
- An approved SSH client or AWS Systems Manager Session Manager.
- Docker.
- Trivy.
- Grype.
- Power BI Desktop.
