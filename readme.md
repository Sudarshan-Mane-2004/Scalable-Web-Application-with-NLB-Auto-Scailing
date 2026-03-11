# 🚀 Scalable Web Application using NLB & Auto Scaling on AWS

## 📌 Project Overview

This project demonstrates how to build a **scalable and highly available web application architecture on AWS** using the following services:

- Amazon VPC
- Amazon EC2
- Network Load Balancer (NLB)
- Target Groups
- Launch Templates
- Auto Scaling Groups
- Security Groups

The architecture distributes incoming traffic across multiple EC2 instances and automatically replaces failed servers using Auto Scaling.

---

# 🏗 Architecture

```
               Internet
                   │
                   ▼
        Network Load Balancer (NLB)
                   │
                   ▼
             Target Group
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
    EC2 Server 1         EC2 Server 2
        │                     │
        └──── Auto Scaling Group ────┘
```

---

# ☁ AWS Services Used

| Service | Purpose |
|-------|--------|
| VPC | Create isolated cloud network |
| Subnets | Network segmentation |
| EC2 | Web servers |
| Security Groups | Firewall rules |
| Network Load Balancer | Distribute incoming traffic |
| Target Groups | Register backend servers |
| Launch Templates | Template for EC2 configuration |
| Auto Scaling Groups | Automatically scale instances |

---

# ⚙ Step 1 — Create VPC

Navigate to:

AWS Console → VPC → Create VPC

Configuration

Name: Project-VPC  
CIDR Block: 10.0.0.0/16

---

# ⚙ Step 2 — Create Subnets

Create two **public subnets**.

| Subnet | CIDR |
|------|------|
| Public-Subnet-1 | 10.0.1.0/24 |
| Public-Subnet-2 | 10.0.2.0/24 |

---

# ⚙ Step 3 — Create Internet Gateway

Navigate to:

VPC → Internet Gateways

Steps

1 Create Internet Gateway  
2 Attach it to **Project-VPC**

---

# ⚙ Step 4 — Configure Route Table

Edit route table and add:

Destination: 0.0.0.0/0  
Target: Internet Gateway

Associate both public subnets with this route table.

---

# ⚙ Step 5 — Create Security Group

Navigate to:

EC2 → Security Groups → Create Security Group

Configuration

Name: web-server-sg

Inbound Rules

| Type | Port | Source |
|----|----|----|
| SSH | 22 | My IP |
| HTTP | 80 | Anywhere |

---

# ⚙ Step 6 — Launch EC2 Instances

Navigate to:

EC2 → Launch Instance

Configuration

AMI: Ubuntu Server  
Instance Type: t2.micro  
Key pair: wordpress  
Security Group: web-server-sg  

Create two instances:

Server 1  
Server 2

---

# ⚙ Step 7 — Connect to EC2 Instance

```
ssh -i wordpress.pem ubuntu@<public-ip>
```

---

# ⚙ Step 8 — Install Nginx Web Server

Update packages

```
sudo apt update
```

Install nginx

```
sudo apt install nginx -y
```

Check service

```
sudo systemctl status nginx
```

---

# ⚙ Step 9 — Configure Web Page

Edit default web page

```
sudo nano /var/www/html/index.html
```

Server 1 content

```
<h1>Hello from Server 1</h1>
```

Server 2 content

```
<h1>Hello from Server 2</h1>
```

Restart nginx

```
sudo systemctl restart nginx
```

---

# ⚙ Step 10 — Create Target Group

Navigate to

EC2 → Target Groups → Create Target Group

Configuration

Target Type: Instance  
Protocol: TCP  
Port: 80  
VPC: Project-VPC

Register targets

Server 1  
Server 2

---

# ⚙ Step 11 — Create Network Load Balancer

Navigate to

EC2 → Load Balancers → Create Load Balancer

Select

Network Load Balancer

Configuration

Scheme: Internet-facing

Subnets:

Public-Subnet-1  
Public-Subnet-2

Listener

TCP : 80

Attach Target Group

Web-App-TG

---

# ⚙ Step 12 — Create Launch Template

Navigate to

EC2 → Launch Templates → Create Launch Template

Configuration

Template Name: demo-temp  
AMI: Ubuntu  
Instance Type: t2.micro  
Key pair: wordpress  
Security Group: web-server-sg

---

# ⚙ Step 13 — Create Auto Scaling Group

Navigate to

EC2 → Auto Scaling Groups → Create

Configuration

Launch Template: demo-temp

Desired Capacity: 2  
Minimum Capacity: 2  
Maximum Capacity: 4  

Attach Target Group

Web-App-TG

---

# 🧪 Testing

Copy the **Network Load Balancer DNS name**

Open browser

```
http://<NLB-DNS>
```

Refresh multiple times.

Expected result

```
Hello from Server 1
Hello from Server 2
```

Traffic will be distributed between both servers.

---

# 🔄 Auto Scaling Test

Terminate one EC2 instance.

EC2 → Instances → Terminate

Auto Scaling will automatically launch a new instance.

---

# 💻 Commands Used

```
sudo apt update
sudo apt install nginx -y
sudo systemctl restart nginx
sudo systemctl status nginx
sudo nano /var/www/html/index.html
```

---

# ⚠ Problems Faced

### Target Instances Unhealthy

Cause  
Web server not installed

Solution

Install nginx and restart service

---

### Target Group showing unused

Cause  
Target group not attached to load balancer

Solution  
Attach target group while creating load balancer

---

### Same server response every refresh

Cause  
Load balancer health check issue

Solution  
Verify security groups and health checks

---

# 📸 Project Screenshots

## EC2 Instances

<img width="1919" height="1079" alt="Screenshot 2026-03-11 161243" src="https://github.com/user-attachments/assets/b4f40561-8fbe-4f97-8671-91ad88bd05a9" />

---

## Target Group

<img width="1919" height="1079" alt="Screenshot 2026-03-11 161309" src="https://github.com/user-attachments/assets/1023fb4b-4585-4f1f-b60b-1c3295d160e6" />

---

## Network Load Balancer

<img width="1919" height="1079" alt="Screenshot 2026-03-11 161319" src="https://github.com/user-attachments/assets/b4e5c58a-587b-4d5e-9106-80cf4e369cff" />

---

## VPC Configuration

<img width="1919" height="1079" alt="Screenshot 2026-03-11 161351" src="https://github.com/user-attachments/assets/c4f43ba0-d213-47eb-9034-bd144f62c03c" />

---

## Launch Template

<img width="1919" height="1079" alt="Screenshot 2026-03-11 161406" src="https://github.com/user-attachments/assets/3bc36dd6-58d5-47cb-904e-eab47a3c8d81" />

---

## Application Output

<img width="1919" height="1077" alt="Screenshot 2026-03-11 161412" src="https://github.com/user-attachments/assets/d4bb9111-ec25-49de-8508-304407555451" />

---

# 🎯 Conclusion

This project demonstrates how to deploy a **highly available and scalable web application architecture on AWS**.

Key benefits:

✔ High availability  
✔ Fault tolerance  
✔ Load distribution  
✔ Automatic instance replacement  
✔ Horizontal scalability

This architecture is commonly used in **real-world cloud production environments**.

---
