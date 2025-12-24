# AWS WordPress Migration Project

## Overview
This project demonstrates a complete AWS infrastructure setup and WordPress deployment using Infrastructure as Code (IaC) principles. It simulates migrating a company's on-premises infrastructure to AWS cloud.

## Architecture
- **EC2 Instance**: Hosts WordPress application
- **RDS MySQL**: Database for WordPress and company data
- **VPC**: Isolated network environment
- **Security Groups**: Network access control
- **Internet Gateway**: Public internet access

## Technologies Used
- **Terraform**: Infrastructure provisioning
- **Ansible**: Configuration management and application deployment
- **AWS Services**: EC2, RDS, VPC, Security Groups
- **WordPress**: Web application platform
- **MySQL**: Database management

## Project Structure
```
├── terraform/           # Infrastructure as Code
│   ├── provider.tf     # AWS provider configuration
│   ├── networking.tf   # VPC, subnets, gateways
│   ├── security.tf     # Security groups
│   ├── ec2.tf         # EC2 instance configuration
│   ├── rds.tf         # RDS database setup
│   ├── outputs.tf     # Output values
│   ├── variables.tf   # Input variables
│   └── backup.sql     # Sample company database
├── ansible/            # Configuration management
│   ├── playbook.yml   # WordPress installation playbook
│   ├── inventory.ini  # Server inventory template
│   └── wp-config.php.j2 # WordPress configuration template
└── README.md          # This file
```

## Prerequisites
- AWS CLI configured with appropriate credentials
- Terraform installed
- Ansible installed
- SSH key pair created in AWS

## Deployment Instructions

### 1. Infrastructure Deployment
```bash
cd terraform/
terraform init
terraform plan
terraform apply
```

### 2. Application Configuration
```bash
cd ../ansible/
# Update inventory.ini with EC2 IP from Terraform output
# Update playbook.yml with RDS endpoint from Terraform output
ansible-playbook -i inventory.ini playbook.yml
```

### 3. Access Application
- WordPress site: `http://<EC2_PUBLIC_IP>`
- Complete WordPress setup through web interface

## Features Implemented
- ✅ Automated infrastructure provisioning
- ✅ Database migration (company employee data)
- ✅ WordPress installation and configuration
- ✅ Proper security group configuration
- ✅ Apache virtual host setup
- ✅ Database connectivity

## Security Considerations
- Database passwords should use AWS Secrets Manager or Ansible Vault
- SSH keys should be properly secured
- Security groups follow principle of least privilege
- RDS instance is in private subnet

## Cost Optimization
- Uses t2.micro instances (free tier eligible)
- RDS db.t3.micro for development
- Resources can be easily destroyed when not needed

## Cleanup
```bash
cd terraform/
terraform destroy
```

## Skills Demonstrated
- Infrastructure as Code (Terraform)
- Configuration Management (Ansible)
- Cloud Architecture (AWS)
- Database Management
- Web Server Configuration
- DevOps Best Practices

## Future Enhancements
- [ ] Add Docker containerization
- [ ] Implement CI/CD pipeline
- [ ] Add monitoring and logging
- [ ] Multi-environment setup (dev/staging/prod)
- [ ] Auto-scaling configuration
- [ ] Load balancer implementation

## Author
Built as part of AWS cloud migration learning project.