# Lab 6 – Scale and Load Balance Your Architecture
## Title

Scale and Load Balance Your Architecture
## NAME : DEEPIKA G   Reg no : 212224040060   Date : 26-11-26

---
## Objective
The objective of this lab is to understand how to design a scalable and highly available architecture on AWS using Auto Scaling and Elastic Load Balancing. This experiment focuses on distributing incoming traffic across multiple EC2 instances, automatically scaling resources based on demand, and validating fault tolerance.

---
## Prerequisites
* Basic knowledge of Amazon EC2 and VPC
* Completion of previous labs (IAM, EC2, EBS, Database Server)
* AWS Academy Lab access
* Stable internet connection

---
## Tools Used
* AWS Management Console
* Amazon EC2
* Elastic Load Balancer (ELB / ALB)
* Auto Scaling Groups (ASG)
* Amazon CloudWatch

---

## Tasks Performed

### Task 1: Review Existing Architecture

Students review the existing EC2-based application architecture created in previous experiments.

### Task 2: Create a Launch Template

Students create a launch template that defines the EC2 instance configuration including AMI, instance type, security group, and user data.

### Task 3: Create an Auto Scaling Group

Students create an Auto Scaling Group using the launch template and configure minimum, maximum, and desired instance capacity.

### Task 4: Configure an Application Load Balancer

Students create an Application Load Balancer and configure target groups for routing traffic to EC2 instances.

### Task 5: Register Auto Scaling Group with Load Balancer

Students attach the Auto Scaling Group to the target group of the load balancer.

### Task 6: Configure Scaling Policies

Students configure scaling policies based on CPU utilization using Amazon CloudWatch alarms.

### Task 7: Test Load Balancing and Scaling

Students test the setup by generating traffic and observing automatic scaling and load distribution.

---

## Workflow (To be filled by Student)

Describe step-by-step how you performed this experiment in your own words.

---

## Output Screenshots:

<img width="1917" height="1035" alt="Screenshot 2026-11-26 134639" src="https://github.com/user-attachments/assets/009f4eb1-cb3e-4e2b-a76c-0b9c0c60bdb8" />
<img width="1918" height="1027" alt="Screenshot 2026-11-26 134238" src="https://github.com/user-attachments/assets/5d080d68-5c4b-464b-afa9-d22524ab2fdb" />
<img width="1908" height="1033" alt="Screenshot 2026-11-26 133029" src="https://github.com/user-attachments/assets/7bde841b-32b3-4d6b-b94a-80d775cda0f1" />
<img width="1918" height="1027" alt="Screenshot 2026-11-26 133900" src="https://github.com/user-attachments/assets/1c818198-1217-4af2-9449-227a70c6f4bb" />

## Result:
This experiment demonstrated how to build a scalable and fault-tolerant cloud architecture using Auto Scaling Groups and Elastic Load Balancing. The system automatically adjusted resources based on workload and ensured continuous service availability by distributing traffic across multiple instances.
