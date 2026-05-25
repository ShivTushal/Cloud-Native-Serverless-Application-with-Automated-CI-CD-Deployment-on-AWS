# Cloud-Native Serverless Application with Automated CI/CD Deployment on AWS

## Project Overview

This project demonstrates a distributed cloud-native architecture integrating DevOps automation, containerization, serverless backend processing, and high-availability deployment on AWS.

The application accepts a year input from users (example: `2022`), converts it into a short year format (`22`), and stores both original and transformed values in DynamoDB using an event-driven asynchronous backend architecture.

The project also includes a complete CI/CD pipeline using Jenkins, Docker, AWS ECR, AWS Systems Manager (SSM), and Application Load Balancer (ALB) for automated multi-instance deployments.

---

# Architecture

```text
                    GitHub
                       ↓
                   Jenkins
                       ↓
                Docker Build
                       ↓
                    AWS ECR
                       ↓
                 AWS SSM Deploy
                       ↓
        ┌─────────────────────────┐
        ↓                         ↓
     EC2 #1                   EC2 #2
 Docker + Flask           Docker + Flask
 Frontend Website         Frontend Website
        ↓                         ↓
        └──────── ALB ────────────┘
                    ↓
                 Users
                    ↓
               API Gateway
                    ↓
             Producer Lambda
                    ↓
                  SQS Queue
                    ↓
             Consumer Lambda
                    ↓
                 DynamoDB
```

---

# Features

## Frontend & Application Layer

- Flask-based frontend application
- Dockerized deployment
- Hosted on multiple EC2 instances
- Load balanced using AWS Application Load Balancer (ALB)

## CI/CD & DevOps Automation

- Automated Jenkins CI/CD pipeline
- Automatic Docker image build on code changes
- Docker image push to AWS ECR
- Automated deployment to multiple EC2 instances using AWS SSM
- Multi-instance deployment architecture

## Serverless Backend

- API Gateway HTTP API integration
- AWS Lambda producer-consumer architecture
- Event-driven asynchronous processing using Amazon SQS
- Data persistence using Amazon DynamoDB

## Security & Infrastructure

- IAM role-based access management
- SSH key-based authentication
- Security Group and ALB networking configuration
- CloudWatch logging and monitoring

---

# AWS Services Used

| Service | Purpose |
|---|---|
| Amazon EC2 | Application hosting |
| AWS Application Load Balancer | Traffic distribution |
| Amazon ECR | Docker image registry |
| AWS Systems Manager (SSM) | Automated deployments |
| AWS Lambda | Serverless processing |
| Amazon API Gateway | API endpoint |
| Amazon SQS | Asynchronous message queue |
| Amazon DynamoDB | NoSQL database |
| IAM | Permissions and access control |
| CloudWatch | Logging and debugging |

---

# Deployment Workflow

```text
GitHub Push
    ↓
Jenkins Trigger
    ↓
Docker Image Build
    ↓
Push Image To AWS ECR
    ↓
Trigger AWS SSM
    ↓
All EC2 Instances Pull Latest Image
    ↓
Containers Restart Automatically
```

---

# Key Concepts Demonstrated

- Cloud-Native Architecture
- Distributed Systems
- Event-Driven Processing
- CI/CD Automation
- Containerization with Docker
- Infrastructure Automation
- High Availability Architecture
- Load Balancing
- Multi-Instance Deployment
- Serverless Backend Design
- AWS Cloud Integration

---

# Technologies Used

- Python
- Flask
- Docker
- Jenkins
- AWS EC2
- AWS Lambda
- AWS API Gateway
- Amazon SQS
- Amazon DynamoDB
- AWS ECR
- AWS Systems Manager (SSM)
- AWS Application Load Balancer (ALB)
- IAM
- CloudWatch

---

# Future Improvements

- Rolling deployments for near-zero downtime
- Kubernetes / Amazon EKS integration
- Terraform Infrastructure as Code (IaC)
- HTTPS with Route53 + ACM
- Auto Scaling Groups
- Monitoring with Prometheus & Grafana
- Blue-Green deployment strategy
