# Virtual Private Cloud (VPC) with Secure Architecture

## Objective
Design and implement a secure AWS VPC architecture using public and private subnets.

## Architecture Overview
This project demonstrates a secure network architecture where:
- A Bastion Host is placed in a public subnet
- A Web Application is deployed in a private subnet
- Private resources are not directly exposed to the internet

## AWS Services Used
- Amazon VPC
- Public Subnet
- Private Subnet
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- EC2 Instances

## Implementation Details

### 1. VPC
- Created a custom VPC with CIDR block `10.0.0.0/16`

### 2. Subnets
- Public Subnet: Used for Bastion Host
- Private Subnet: Used for Web Application

### 3. Internet Gateway
- Attached to VPC to allow internet access for public subnet

### 4. NAT Gateway
- Deployed in public subnet
- Allows private subnet instances to access internet securely

### 5. Route Tables
- Public Route Table routes traffic to Internet Gateway
- Private Route Table routes traffic to NAT Gateway

### 6. Security Groups
- Bastion Host allows SSH only from my IP
- Private EC2 allows SSH only from Bastion Host

### 7. Bastion Host
- EC2 instance launched in public subnet
- Used to securely access private EC2 instance

### 8. Private Web Application
- EC2 instance launched in private subnet
- No public IP assigned

## Security Features
- No direct internet access to private subnet
- SSH access controlled via Bastion Host
- Strict Security Group rules

## Screenshots
Screenshots of AWS Console configuration are available in the `screenshots` folder.

## Reference
Architecture inspired by AWS VPC best practices and Terraform AWS VPC module