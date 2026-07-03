# Project Name

## AWS Auto Scaling Group (ASG) with Application Load Balancer (ALB) on EC2

# Project Introduction

This project explains how to deploy a web application on AWS using EC2 Instances, Auto Scaling Group (ASG), and Application Load Balancer (ALB).

The main goal of this project is to create a highly available, scalable, and fault-tolerant infrastructure.

Application Load Balancer (ALB) distributes traffic between multiple EC2 servers.
Auto Scaling Group (ASG) automatically launches or terminates EC2 instances based on traffic and health status.
This setup improves application performance and availability.

This project is very useful for learning AWS Cloud Infrastructure and DevOps basics.
---

# Tools & Technologies Used
| Service / Tool                  | Purpose                |
| ------------------------------- | ---------------------- |
| Amazon EC2                      | Virtual Server Hosting |
| Auto Scaling Group (ASG)        | Automatic Scaling      |
| Application Load Balancer (ALB) | Traffic Distribution   |
| Security Groups                 | Firewall & Security    |
| Target Group                    | Connect ALB to EC2     |
| Launch Template                 | EC2 Configuration      |
| Amazon Linux                    | Operating System       |
| Apache / Nginx                  | Web Server             |
| AWS Console                     | Cloud Management       |
---

# Architecture Diagram

----

# Project Steps

## Step 1: Create Launch Template
Open AWS Console
Go to EC2 → Launch Templates
Select created AMI
Choose instance type
Add Security Group
![alt text](IMG/LT-lounch.png)

---

## Step 2: Create Target Group
Open EC2 Dashboard
Create Target Group
Select:
Target Type → Instance
Protocol → HTTP
Port → 80
![alt text](<IMG/TG.png>)

---

## Step 3: Attached Target Group
![alt text](<IMG/attch TG.png>)

---


## Step 4: Create Application Load Balancer
Go to Load Balancer Section
Select Application Load Balancer
Add:
Availability Zones
Listener → HTTP : 80
Attach Target Group
u
![alt text](<IMG/create LB.png>)

---

## Step 5: Add rule
Go to your application load balancer and add this role
![](<IMG/add rule.png>)

---

## Step 6: Create ASG
Create 3 Auto Scalling Group
![alt text](IMG/ASG2.png) 

## Step 7: Check Instance
![alt text](IMG/instanc.png)

---

## Access Application
Open your browser turn on incogonto mode 
and access
![alt text](IMG/access.jpeg)

---
![alt text](IMG/access1.jpeg)

---

# Project Summary

This project successfully demonstrates how to build a scalable and highly available web application infrastructure using AWS services.

Using:

EC2 for hosting
ALB for traffic distribution
ASG for automatic scaling

The application becomes more reliable, secure, and production-ready.

This project helps students understand real-world cloud deployment architecture used in companies.