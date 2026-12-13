# CI/CD Java App Pipeline Learning Lab

> A hands-on repository for DevOps engineers to learn, practice, and master CI/CD pipeline construction — from scratch to production-ready.

[![Java](https://img.shields.io/badge/Java-1.8+-orange)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.3.0-brightgreen)](https://spring.io/projects/spring-boot)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue)](https://www.docker.com/)

---

## Table of Contents

- [What is This?](#what-is-this)
- [Learning Path](#learning-path)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Local Setup](#local-setup)
- [CI/CD Concepts](#cicd-concepts)
- [Pipeline Stages](#pipeline-stages)
  - [Stage 1: Source & Build](#stage-1-source--build)
  - [Stage 2: Test](#stage-2-test)
  - [Stage 3: Security Scan](#stage-3-security-scan)
  - [Stage 4: Package & Push](#stage-4-package--push)
  - [Stage 5: Deploy](#stage-5-deploy)
- [Tool-Specific Guides](#tool-specific-guides)
  - [Azure Pipelines](#azure-pipelines)
  - [GitHub Actions](#github-actions)
  - [Jenkins](#jenkins)
  - [GitLab CI](#gitlab-ci)
- [Docker & Containerization](#docker--containerization)
- [Best Practices](#best-practices)
- [Contributing](#contributing)

---

## What is This?

This repository is a **learning lab** designed for DevOps engineers who want to understand and build CI/CD pipelines from the ground up. It contains a simple Spring Boot application paired with example pipeline configurations and step-by-step instructions.

By the end of this lab, you will be able to:

- Understand the core concepts of CI/CD (Continuous Integration & Continuous Delivery)
- Write pipeline configurations for multiple tools
- Containerize a Java application with Docker
- Implement security scanning in your pipeline
- Deploy to staging and production environments

---

## Learning Path

| Step | Topic | Difficulty |
|------|-------|------------|
| 1 | Local development & Docker build | Beginner |
| 2 | Basic CI pipeline (build + test) | Beginner |
| 3 | Multi-stage pipeline with security scanning | Intermediate |
| 4 | Container image push to a registry | Intermediate |
| 5 | Deploy to cloud environments | Advanced |
| 6 | Add approval gates & rollback strategies | Advanced |

---

## Prerequisites

Before getting started, ensure you have the following installed:

| Tool | Purpose |
|------|---------|
| [Java 8+](https://www.oracle.com/java/technologies/downloads/) | Compile and run the application |
| [Maven 3.6+](https://maven.apache.org/download.cgi) | Build the project |
| [Docker](https://docs.docker.com/get-docker/) | Containerize the application |
| [Git](https://git-scm.com/downloads) | Version control |
| A CI/CD tool (Azure Pipelines, GitHub Actions, Jenkins, or GitLab CI) | Pipeline orchestration |

---

## Project Structure

```
.
├── pom.xml                  # Maven build configuration (Spring Boot + OWASP scan)
├── Dockerfile               # Docker image definition
├── azure-pipelines.yml      # Azure DevOps pipeline example (starter)
├── src/
│   └── main/
│       └── java/
│           └── com/example/ # Spring Boot application source
└── target/                  # Build output (gitignored)
```

> **Your task:** Add your own pipeline files — `.github/workflows/ci-cd.yml` (GitHub Actions), `Jenkinsfile` (Jenkins), or `.gitlab-ci.yml` (GitLab CI). See the [Tool-Specific Guides](#tool-specific-guides) section for templates.

---

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/Hassan-Eid-Hassan/java-app.git
cd java-app
```

### 2. Build with Maven

```bash
./mvnw clean install
```

### 3. Run locally

```bash
./mvnw spring-boot:run
```

The application will be available at `http://localhost:8080`.

### 4. Build and run with Docker

```bash
docker build -t java-app:latest .
docker run -d -p 8080:8080 --name java-app java-app:latest
```

Visit `http://localhost:8080` to verify.

---

## CI/CD Concepts

### What is CI/CD?

- **Continuous Integration (CI)** — Automatically building and testing code changes every time they are committed. Catch bugs early.
- **Continuous Delivery/Deployment (CD)** — Automatically releasing validated code to staging or production environments. Ship faster with confidence.

### Why Automate?

| Manual Process | Automated Pipeline |
|----------------|-------------------|
| Prone to human error | Consistent & repeatable |
| Slow feedback loop | Immediate feedback |
| No audit trail | Full traceability |
| Hard to scale | Scales with your team |

---

## Pipeline Stages

A production-grade pipeline typically includes these stages. Each section below shows how to implement them.

### Stage 1: Source & Build

- Pull the latest code from the repository
- Resolve dependencies
- Compile the application

```yaml
# Example: Maven build step
- task: Maven@3
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'clean compile'
```

### Stage 2: Test

- Run unit tests
- Run integration tests
- Generate test reports

```yaml
# Example: Run tests with Maven
- task: Maven@3
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'test'
```

### Stage 3: Security Scan

- Scan dependencies for known vulnerabilities
- Fail the build if critical issues are found

This project includes the **OWASP Dependency Check** plugin in `pom.xml`:

```bash
./mvnw dependency-check:check
```

### Stage 4: Package & Push

- Package the application into a JAR
- Build a Docker image
- Push the image to a container registry (Docker Hub, ACR, ECR, etc.)

```yaml
# Example: Build and push Docker image
- task: Docker@2
  inputs:
    command: buildAndPush
    dockerfile: '$(Build.SourcesDirectory)/Dockerfile'
    repository: myregistry/java-app
    tags: |
      $(Build.BuildId)
      latest
```

### Stage 5: Deploy

- Deploy to a staging environment for validation
- Run smoke/health checks
- Promote to production (with or without manual approval)

```yaml
# Example: Deploy to Azure App Service
- task: AzureRmWebAppDeployment@4
  inputs:
    ConnectionType: 'AzureRM'
    appType: 'webAppLinux'
    packageName: '$(Pipeline.Workspace)/**/*.jar'
    runtimeStack: 'JAVA|1.8-JAVA8'
```

---

## Tool-Specific Guides

### Azure Pipelines

A starter pipeline is provided in `azure-pipelines.yml`. It demonstrates:

- Trigger on `master` branch pushes
- Maven build with JDK 8
- Docker image build

**To extend it**, add test, security scan, and deployment stages as shown above.

**Key Azure DevOps tasks used:**

| Task | Purpose |
|------|---------|
| `Maven@3` | Build and test with Maven |
| `Docker@2` | Build and push Docker images |
| `AzureRmWebAppDeployment@4` | Deploy to Azure App Service |
| `CopyFiles@2` | Copy artifacts between stages |

### GitHub Actions

Create `.github/workflows/ci-cd.yml` in this repo. Start with:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up JDK 8
        uses: actions/setup-java@v4
        with:
          java-version: '8'
          distribution: 'temurin'
          cache: maven
      - name: Build with Maven
        run: mvn clean install
      - name: Build Docker image
        run: docker build -t java-app:${{ github.run_number }} .
```

### Jenkins

Create a `Jenkinsfile` in this repo with a declarative pipeline:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t java-app:${BUILD_NUMBER} .'
            }
        }
    }
}
```

### GitLab CI

Create `.gitlab-ci.yml` in this repo:

```yaml
stages:
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - mvn clean install

test:
  stage: test
  script:
    - mvn test

deploy:
  stage: deploy
  script:
    - docker build -t java-app:$CI_PIPELINE_ID .
  only:
    - master
```

---

## Docker & Containerization

The `Dockerfile` in this repo uses a multi-stage-ready approach:

```dockerfile
FROM openjdk:11.0.11-slim
COPY ./target/demo1-0.0.1-SNAPSHOT.jar demo1-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "demo1-0.0.1-SNAPSHOT.jar"]
```

### Docker best practices to explore:

1. **Multi-stage builds** — Reduce final image size by separating build and runtime
2. **Layer caching** — Order Dockerfile instructions to maximize cache hits
3. **Non-root user** — Run the container as a non-privileged user
4. **Distroless images** — Use minimal base images for production

### Try it:

```bash
# Build
docker build -t java-app:latest .

# Run
docker run -d -p 8080:8080 --name java-app java-app:latest

# Test
curl http://localhost:8080

# Cleanup
docker stop java-app && docker rm java-app
```

---

## Best Practices

| Practice | Why It Matters |
|----------|---------------|
| **Pipeline as Code** | Version-controll your pipelines alongside application code |
| **Small, focused jobs** | Easier to debug, faster to execute |
| **Fail fast** | Run the cheapest checks first (lint, security, unit tests) |
| **Immutable artifacts** | Build once, promote the same artifact through all environments |
| **Environment parity** | Staging should mirror production as closely as possible |
| **Rollback strategy** | Always have a quick way to revert to the previous known-good release |
| **Secrets management** | Never hardcode credentials; use vaults or built-in secret managers |
| **Notifications** | Alert the team on pipeline failures and deployments |

---

## Contributing

Contributions are welcome! Whether it's adding a new pipeline example, improving documentation, or extending the application — feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-pipeline`)
3. Commit your changes
4. Open a pull request

---

## License

This project is open source and available for learning purposes.

---

*Happy pipeline building! 🚀*
