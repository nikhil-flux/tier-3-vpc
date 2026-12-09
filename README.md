# Three-Tier VPC on AWS (Terraform)

Terraform module that builds a production-style three-tier network on AWS: public web tier, private application tier, and isolated database tier across multiple Availability Zones.

![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.5-7B42BC?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-VPC-FF9900?logo=amazonaws)
![CI](https://github.com/nikhil-flux/tier-3-vpc/actions/workflows/terraform.yml/badge.svg)

## Architecture

```
                      Internet
                          |
                  [Internet Gateway]
                          |
   +----------------------+----------------------+
   |  Public subnets (Web tier)  x3 AZs          |
   |  10.0.0.0/24, 10.0.1.0/24, 10.0.2.0/24      |
   |  NAT Gateways + web SG (80/443)             |
   +----------------------+----------------------+
                          | 8080 (web SG only)
   +----------------------+----------------------+
   |  Private subnets (App tier) x3 AZs          |
   |  10.0.3.0/24 - 10.0.5.0/24                  |
   |  Outbound via NAT                           |
   +----------------------+----------------------+
                          | 3306 (app SG only)
   +----------------------+----------------------+
   |  Private subnets (DB tier) x3 AZs           |
   |  10.0.6.0/24 - 10.0.8.0/24                  |
   |  No internet route                          |
   +---------------------------------------------+
```

## What it creates

| Resource | Details |
|---|---|
| VPC | `10.0.0.0/16`, DNS support and hostnames enabled |
| Subnets | 3 public, 3 private-app, 3 private-db (one per AZ) |
| Internet Gateway | Attached to the VPC, used by public subnets |
| NAT Gateways + EIPs | One per AZ |
| Route tables | Public (IGW), private-app (NAT), private-db (no internet) |
| Security groups | web (80/443 from internet), app (8080 from web SG), db (3306 from app SG) |

## Security design

- Traffic only flows down the tiers: internet -> web -> app -> db.
- App and DB security groups reference the previous tier's SG, not CIDR ranges.
- DB subnets have no route to the internet.

## Usage

```bash
git clone https://github.com/nikhil-flux/tier-3-vpc.git
cd tier-3-vpc
cp terraform.tfvars.example terraform.tfvars   # edit values
terraform init
terraform plan
terraform apply
```

Destroy when done to avoid NAT Gateway charges:

```bash
terraform destroy
```

## Inputs

| Name | Description | Default |
|---|---|---|
| `aws_region` | AWS region | `us-east-1` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `environment` | `dev`, `staging` or `production` | `dev` |
| `availability_zones` | AZs to spread subnets across (min 2) | `us-east-1a/b/c` |

## Outputs

`vpc_id`, `vpc_cidr_block`, `public_subnet_ids`, `private_app_subnet_ids`, `private_db_subnet_ids`, `internet_gateway_id`, `nat_gateway_ids`, route table IDs, and the three security group IDs.

## Cost note

Each NAT Gateway costs roughly $30-35/month plus data charges. This setup creates 3 of them, so run `terraform destroy` after testing.

## Author

Nikhil Gupta - [@nikhil-flux](https://github.com/nikhil-flux)