# VProfile Application – Java Web Application (AWS DevOps CI/CD Project)

## Overview

VProfile is a Java-based multi-tier web application built using the Spring Framework. This repository contains the application source code and supporting configurations used to build, package, and prepare the application for deployment.

The project demonstrates how a Java web application can be integrated with modern DevOps practices, including version control, automated CI/CD pipelines, containerization, code quality analysis, and GitOps-based deployment.

It serves as the application layer for the broader VProfile AWS DevOps project, where application delivery is automated using GitHub Actions, Amazon ECR, Kubernetes, Helm, and Argo CD.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 17 |
| Framework | Spring Framework, Spring Security |
| Build Tool | Apache Maven |
| Packaging | WAR |
| Database | MySQL |
| ORM | Hibernate, Spring Data JPA |
| Message Broker | RabbitMQ |
| Caching | Memcached |
| Search Engine | Elasticsearch |
| Containerization | Docker |
| Code Quality | SonarQube |
| Code Style | Checkstyle |
| CI/CD Automation | GitHub Actions |
| Container Registry | Amazon ECR |
| Container Orchestration | Kubernetes, Amazon EKS |
| Deployment Configuration | Kubernetes Manifests, Helm |
| GitOps | Argo CD |
| Version Control | Git, GitHub |

## Application Architecture

The VProfile application follows a multi-tier architecture with separate components responsible for application processing, data storage, caching, messaging, and search functionality.

```text
              User
                |
                v
        Web / Presentation Layer
                |
                v
        Java Application Layer
        (Spring Framework)
                |
       +--------+---------+
       |        |         |
       v        v         v
     MySQL   RabbitMQ  Memcached
       |                  |
       v                  v
   Data Storage      Caching

       Elasticsearch
       (Search Services)
```

### Application Components

- **Java Application:** Handles application logic and user requests.
- **MySQL:** Relational database for persistent application data.
- **RabbitMQ:** Message broker for asynchronous communication.
- **Memcached:** In-memory caching to improve application performance.
- **Elasticsearch:** Search and indexing capabilities.

## Repository Structure

```text
vprofile-app/
│
├── .github/
│   └── workflows/           # GitHub Actions CI/CD workflows
│
├── Docker-files/            # Docker-related configurations
│
├── src/
│   ├── main/                # Application source code
│   └── test/                # Test source code
│
├── pom.xml                  # Maven dependencies and build configuration
│
├── sonar-project.properties # SonarQube configuration
│
└── README.md                # Project documentation
```

## CI/CD Pipeline Implementation

The project uses GitHub Actions to automate application validation, container image creation, and deployment configuration updates.

The pipeline follows a controlled Git branching strategy with Pull Request-based code integration and a protected `main` branch.

### CI/CD Workflow Architecture

```text
             Developer
                 |
                 v
          GitHub Repository
                 |
                 v
          Feature Branch
                 |
                 v
           Pull Request
                 |
                 v
        GitHub Actions - CI
                 |
        +--------+---------+
        |        |         |
        v        v         v
      Maven  Checkstyle  SonarQube
      Build   Analysis    Analysis
        |        |         |
        +--------+---------+
                 |
                 v
          Quality Validation
                 |
                 v
          Pull Request Review
                 |
                 v
       Protected Main Branch
                 |
          Approval & Merge
                 |
                 v
        GitHub Actions - CD
                 |
                 v
           Docker Build
                 |
                 v
             Amazon ECR
                 |
                 v
       Update Kubernetes Deployment
          Manifest / Helm Values
                 |
                 v
          Separate Git Repository
                 |
                 v
              Argo CD
                 |
                 v
            Amazon EKS
                 |
                 v
        Application Deployment
```

### 1. Source Code Management and Branching Strategy

The project follows a feature branch-based Git workflow.

- Application development takes place in separate feature branches.
- Developers create Pull Requests to merge changes into the `main` branch.
- The `main` branch is protected to prevent direct commits.
- Changes are integrated only after the required review and validation process.

### 2. Continuous Integration – Pull Request Validation

When a Pull Request is created targeting the `main` branch, GitHub Actions executes the CI workflow.

The CI pipeline performs the following tasks:

- **Maven Build:** Compiles the Java application and executes configured tests.
- **Checkstyle:** Checks Java coding standards and code formatting.
- **SonarQube:** Performs static code analysis and evaluates code quality.
- **Quality Validation:** Validates the configured checks before changes are merged.

After successful validation, the Pull Request can proceed through the required review and approval process.

### 3. Protected Main Branch and Code Integration

The `main` branch is protected to maintain code quality and controlled application integration.

- Direct pushes to `main` are restricted.
- Developers submit changes through Pull Requests.
- Required CI checks must pass before merging, as configured in branch protection.
- Pull Requests undergo review and approval.
- Once approved, changes are merged into `main`.

### 4. Continuous Deployment – Main Branch Merge

After approved changes are merged into `main`, the CD workflow is triggered.

The deployment pipeline performs the following tasks:

- **Docker Image Build:** Builds a new container image using the application source code and Docker configuration.
- **Amazon ECR:** Authenticates with AWS and pushes the newly built Docker image to the Amazon ECR repository.
- **Kubernetes Manifest Update:** Updates the application image reference in the separate deployment configuration repository.
- **GitOps Integration:** The updated deployment configuration becomes available for Argo CD synchronization.

### 5. GitOps Deployment Using Argo CD

The project follows a GitOps-based deployment approach.

- Kubernetes deployment configurations are maintained in a separate Git repository.
- GitHub Actions updates the application image reference after publishing the new Docker image.
- Argo CD monitors the deployment repository.
- Argo CD detects configuration changes and synchronizes the desired application state with the Amazon EKS cluster.
- Kubernetes manages the application deployment based on the updated configuration.

## Build and Package Application

### Prerequisites

- Java JDK 17
- Apache Maven 3.x
- Git

### 1. Clone Repository

```bash
git clone https://github.com/patilpreet21/vprofile-app.git

cd vprofile-app
```

### 2. Verify Java and Maven

```bash
java -version

mvn -version
```

### 3. Build Application

```bash
mvn clean package
```

This command cleans previous build artifacts, compiles the source code, executes configured tests, and packages the application as a WAR file.

### 4. Verify Build Artifact

```bash
ls -lh target/*.war
```

The generated WAR artifact can be used for deployment to a compatible Java application server or packaged into a container image.

## Related Project Repositories

This application is part of a broader AWS DevOps implementation.

| Repository | Purpose |
|---|---|
| [vprofile-app](https://github.com/patilpreet21/vprofile-app) | Application source code and CI/CD pipeline |
| [vprofile-infra](https://github.com/patilpreet21/vprofile-infra) | AWS infrastructure provisioning using Terraform |
| [vprofile-helm](https://github.com/patilpreet21/vprofile-helm)  | Helm charts and Kubernetes deployment configuration |


## Key DevOps Implementation Highlights

- Implemented automated CI/CD using GitHub Actions.
- Integrated Maven for Java application build and testing.
- Implemented Checkstyle and SonarQube for code quality validation.
- Followed feature branch and Pull Request-based development.
- Protected the `main` branch to maintain controlled code integration.
- Automated Docker image creation and publishing to Amazon ECR.
- Automated Kubernetes deployment configuration updates in a separate Git repository.
- Integrated GitOps-based deployment using Argo CD.
- Managed Kubernetes application deployment on Amazon EKS.
- Used Terraform for AWS infrastructure provisioning.

## Author

**Preet Patil**

AWS DevOps Engineer | AWS | Kubernetes | Docker | Terraform | CI/CD

**GitHub:** [patilpreet21](https://github.com/patilpreet21) | **LinkedIn:** [Preet Patil](https://www.linkedin.com/in/preet-patil/)
---

*This project demonstrates hands-on implementation of CI/CD automation, containerization, and GitOps-based application delivery on AWS.*

*This project demonstrates hands-on implementation of CI/CD automation and GitOps-based application delivery on AWS.*
