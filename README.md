# VProfile Application – AWS DevOps CI/CD Project

![Java](https://img.shields.io/badge/Java-17-orange)
![Maven](https://img.shields.io/badge/Build-Maven-blue)
![Docker](https://img.shields.io/badge/Container-Docker-blue)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-black)
![AWS ECR](https://img.shields.io/badge/Registry-Amazon_ECR-orange)
![SonarQube](https://img.shields.io/badge/Code_Quality-SonarQube-blue)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-blue)
![Helm](https://img.shields.io/badge/Deployment-Helm-0F1689)

## Overview

VProfile is a Java-based multi-tier web application integrated with an automated DevOps CI/CD pipeline using GitHub Actions and AWS services.

This repository contains the application source code and CI/CD workflow configurations used to automate application building, testing, code quality analysis, Docker image creation, and publishing to Amazon Elastic Container Registry (ECR).

The pipeline also updates Helm deployment values in a separate Git repository, supporting the GitOps-based deployment workflow.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 17 |
| Framework | Spring Framework |
| Build Tool | Apache Maven |
| Database | MySQL |
| Messaging | RabbitMQ |
| Caching | Memcached |
| Search | Elasticsearch |
| CI/CD | GitHub Actions |
| Code Quality | SonarQube |
| Code Style | Checkstyle |
| Containerization | Docker |
| Container Registry | Amazon ECR |
| Deployment Configuration | Helm |
| Orchestration | Kubernetes / Amazon EKS |
| Infrastructure | AWS, Terraform |
| Version Control | Git, GitHub |

## CI/CD Pipeline Architecture

The project uses GitHub Actions to automate the application delivery process.

### Pipeline Workflow

```text
       Developer
           |
           v
     GitHub Repository
           |
           v
     GitHub Actions
           |
           v
   Build, Test & Analysis
           |
     +-----+------+
     |            |
     v            v
   Maven       Checkstyle
   Build       SonarQube
     |            |
     +-----+------+
           |
           v
     Docker Build
           |
           v
       Amazon ECR
           |
           v
    Update Helm Values
     Separate Git Repo
           |
           v
      GitOps Workflow
           |
           v
       Argo CD / EKS
```

## CI/CD Pipeline Stages

### 1. Source Code Management

- Application source code is maintained in GitHub.
- GitHub Actions workflows automate the CI/CD process based on repository events.
- Changes are managed through feature branches and pull requests.

### 2. Build and Test

- Uses Apache Maven to compile and package the Java application.
- Executes configured application tests.
- Performs Checkstyle analysis for code formatting and coding standards.

### 3. Code Quality Analysis

- Integrates SonarQube for static code analysis.
- Analyzes application code quality.
- Helps identify code quality issues and potential technical debt.

### 4. Docker Image Build and Push

- Builds a Docker image containing the application.
- Authenticates with Amazon ECR using AWS credentials.
- Pushes the generated Docker image to the Amazon ECR repository.

### 5. Helm Values Update

- Updates the image configuration in a separate Helm Git repository.
- Maintains application deployment configuration independently from application source code.
- Supports the GitOps deployment workflow.

### 6. Kubernetes Deployment

The Helm configuration is maintained separately for deploying the application to Kubernetes.

Argo CD can use the updated Helm repository to synchronize the desired application state with the Amazon EKS cluster.

## Repository Structure

```text
vprofile-app/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── Docker-files/
│
├── src/
│   ├── main/
│   └── test/
│
├── pom.xml
│
├── sonar-project.properties
│
└── README.md
```

## Application Build Instructions

### Prerequisites

- Java JDK 17
- Apache Maven
- Git
- Docker (for container image creation)

### Clone Repository

```bash
git clone https://github.com/patilpreet21/vprofile-app.git

cd vprofile-app
```

### Verify Java and Maven

```bash
java -version
mvn -version
```

### Build Application

```bash
mvn clean package
```

### Verify WAR Artifact

```bash
ls -lh target/*.war
```

## Related Project Repositories

This application is part of a broader AWS DevOps implementation.

| Repository | Purpose |
|---|---|
| [vprofile-app](https://github.com/patilpreet21/vprofile-app) | Application source code and CI/CD pipeline |
| [vprofile-infra](https://github.com/patilpreet21/vprofile-infra) | AWS infrastructure provisioning using Terraform |
| vprofile-helm | Helm charts and Kubernetes deployment configuration |

## Key DevOps Implementation Highlights

- Automated CI/CD using GitHub Actions.
- Maven-based Java application build and testing.
- Integrated SonarQube code quality analysis.
- Checkstyle integration.
- Docker image creation and publishing to Amazon ECR.
- Automated Helm values updates in a separate Git repository.
- GitOps-oriented application deployment workflow.
- AWS EKS infrastructure provisioning using Terraform.

## Author

**Preet Patil**

AWS DevOps Engineer | AWS | Kubernetes | Terraform | Docker | CI/CD

GitHub: https://github.com/patilpreet21

---

*This project demonstrates hands-on implementation of CI/CD automation and GitOps-based application delivery on AWS.*
