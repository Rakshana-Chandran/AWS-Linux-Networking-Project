# Project Architecture

## AWS EC2 Linux Web Server Deployment Architecture

This project demonstrates how to deploy a Linux web server using AWS EC2 and configure basic network connectivity.

## Architecture Flow

Internet  
↓  
Internet Gateway  
↓  
AWS VPC  
↓  
Public Subnet  
↓  
Security Group  
↓  
Ubuntu EC2 Instance  
↓  
Nginx Web Server  
↓  
Hosted Website

## Components Used

1. **AWS VPC:** Provides an isolated virtual network.
2. **Public Subnet:** Allows the EC2 instance to communicate with the internet.
3. **Internet Gateway:** Enables internet connectivity.
4. **Security Group:** Controls inbound and outbound traffic.
5. **EC2 Instance:** Runs the Ubuntu Linux operating system.
6. **Nginx:** Hosts the web application.

## Network Configuration

- SSH – Port 22 (restricted to My IP)
- HTTP – Port 80 (allows public web access)

## Project Workflow

1. Launch an Ubuntu EC2 instance.
2. Configure the security group.
3. Connect to the instance using SSH.
4. Install and configure Nginx.
5. Execute Linux networking commands.
6. Access the hosted website using the EC2 public IP.

## Expected Result

Successfully deploy a Linux web server on AWS EC2 and access the hosted website through a web browser.

