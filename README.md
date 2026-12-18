# AWS EC2 Linux Web Server Deployment and Network Troubleshooting

## 1. Project Overview

This project demonstrates how to deploy a Linux-based web server on AWS EC2 and configure network connectivity using AWS networking services.

The main objective is to understand Linux administration, AWS EC2 configuration, network connectivity, and troubleshooting.

## 2. Project Objectives

- Launch an Ubuntu Linux EC2 instance.
- Configure AWS Security Groups.
- Connect to EC2 using SSH.
- Install and configure Nginx web server.
- Host a custom HTML webpage.
- Practice Linux networking commands.
- Troubleshoot network connectivity.

## 3. Technologies Used

- AWS EC2
- Ubuntu Linux
- Nginx
- AWS VPC
- Security Groups
- SSH
- Linux Networking Commands
- GitHub

## 4. Project Architecture

Internet → Internet Gateway → VPC → Public Subnet → Security Group → EC2 Ubuntu → Nginx Web Server

## 5. Implementation Steps

1. Created an Ubuntu EC2 instance.
2. Configured Security Group inbound rules.
3. Connected to EC2 using SSH / EC2 Instance Connect.
4. Updated Linux packages.
5. Installed and configured Nginx.
6. Created a custom HTML webpage.
7. Tested network connectivity using Linux commands.
8. Accessed the website using the EC2 Public IP address.

## 6. Security Group Configuration

| Type | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote Linux access |
| HTTP | 80 | Website access |

SSH access is restricted to my IP address.

## 7. Linux Networking Commands

| Command | Description |
|---|---|
| ip addr | Displays IP configuration |
| ip route | Displays routing table |
| ping | Tests network connectivity |
| nslookup | Checks DNS resolution |
| ss -tulnp | Displays listening ports |
| curl | Tests HTTP response |

## 8. Project Results

Successfully deployed a custom Nginx web server on an Ubuntu EC2 instance and verified website accessibility through its public IP address.

## 9. Learning Outcomes

- Learned AWS EC2 instance management.
- Understood basic Linux administration.
- Practiced networking commands.
- Learned Security Group configuration.
- Understood web server deployment.
- Practiced basic network troubleshooting.

## 10. Author

AWS and DevOps Learner

