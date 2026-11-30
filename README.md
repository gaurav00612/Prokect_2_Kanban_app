# Project-02: Automated CI/CD Deployment using Docker, Jenkins & AWS EC2

## 1. Project Overview

This project demonstrates an automated CI/CD pipeline for deploying a React-based Kanban Dashboard application using Docker, Jenkins, Docker Hub and AWS EC2.

The objective is to automate the complete deployment process from GitHub source code to a production Docker container.

The project also implements Blue-Green Deployment to minimize application downtime during releases.

**Application Repository:** https://github.com/gaurav00612/Prokect_2_Kanban_app

## 2. Project Objectives

- Containerize the application using Docker.
- Create a multi-stage Dockerfile.
- Apply Docker security best practices.
- Store versioned Docker images in Docker Hub.
- Configure Jenkins for automated CI/CD.
- Host Jenkins and Docker on a single AWS EC2 instance.
- Automate deployment through GitHub Webhooks.
- Implement application health checks.
- Implement Blue-Green deployment.
- Implement rollback on deployment failure.
- Configure Docker resource limits.
- Validate and monitor production deployments.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| React + Vite | Frontend application |
| Docker | Application containerization |
| Docker Hub | Docker image registry |
| Jenkins | CI/CD automation |
| AWS EC2 | Cloud infrastructure |
| Ubuntu 24.04 | Operating system |
| Nginx | Reverse proxy and traffic switching |
| GitHub | Source code management |
| GitHub Webhook | Automatic pipeline triggering |

## 4. Architecture

The entire deployment infrastructure runs on a single AWS EC2 instance.

### Infrastructure Components

- Jenkins: Installed on EC2, port 8080.
- Docker Engine: Builds and runs application containers.
- Nginx: Reverse proxy listening on port 80.
- Blue Container: Runs on localhost port 8081.
- Green Container: Runs on localhost port 8082.
- Docker Hub: Stores versioned application images.

### Architecture Diagram

```text
                 Developer
                     |
                     v
                GitHub Repo
                     |
                     v
               GitHub Webhook
                     |
                     v
              Jenkins (8080)
                     |
              Checkout Source
                     |
              Docker Build
                     |
              Docker Image
                     |
                     v
                 Docker Hub
                     |
                     v
              Pull New Image
                     |
              Deploy Candidate
                     |
              Health Check
                     |
                     v
             Nginx Reverse Proxy
                  Port 80
                     |
              ----------------
              |              |
              v              v
          BLUE:8081       GREEN:8082
              |              |
              ----------------
                     |
               Production App
```

**Infrastructure:** Jenkins, Docker, Nginx and both application containers run on the same EC2 instance.

## 5. AWS EC2 Configuration

| Configuration | Value |
|---|---|
| Instance Name | Jenkins-Docker-Server |
| Operating System | Ubuntu 24.04 LTS |
| Instance Type | t3.medium |
| vCPU | 2 |
| RAM | 4 GB |
| Storage | 30 GB gp3 |
| Jenkins Port | 8080 |
| Application Port | 80 |
| Blue Container Port | 8081 |
| Green Container Port | 8082 |

### Security Group Rules

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| Jenkins | 8080 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

Blue and Green application ports are bound to 127.0.0.1 and are not publicly exposed.

## 6. Application Setup

Clone the repository:

```bash
git clone https://github.com/gaurav00612/Prokect_2_Kanban_app

cd kanban-dashboard
```

Install dependencies:

```bash
npm install
```

Run locally:

```bash
npm run dev
```

Create production build:

```bash
npm run build
```

The production build is generated inside the `dist/` directory.

## 7. Docker Containerization

A multi-stage Dockerfile is used to separate the application build environment from the production runtime environment.

### Dockerfile

The build stage uses Node.js to install dependencies and generate production assets.

The runtime stage uses Nginx to serve the production application.

### Docker Security

- Multi-stage Docker build.
- Alpine-based images.
- Non-root container user.
- Docker HEALTHCHECK.
- `.dockerignore` configuration.
- No credentials or secrets embedded in image layers.
- Restricted container ports.
- Docker memory and CPU limits.

### Build Image

```bash
docker build -t kanban-dashboard:v1 .
```

### Run Container

```bash
docker run -d \
  --name kanban-dashboard \
  -p 8080:8080 \
  kanban-dashboard:v1
```

## 8. Docker Hub Registry

Docker Hub is used to store versioned application images.

Dubhub repo: https://hub.docker.com/repository/docker/gn006/kanban-dashboard/general

Repository:

```text
gn006/kanban-dashboard
```


Image versioning format:

```text
BUILD_NUMBER-GIT_SHA
```

Example:

```text
gn006/kanban-dashboard:10-d60a587
```

Push image:

```bash
docker push gn006/kanban-dashboard:10-d60a587
```

Pull image:

```bash
docker pull gn006/kanban-dashboard:10-d60a587
```

## 9. Jenkins Configuration

Jenkins is installed directly on the AWS EC2 instance.

### Required Jenkins Plugins

- Git
- Pipeline
- Docker Pipeline
- Credentials Binding
- GitHub Integration

### Jenkins Credentials

Docker Hub credentials are stored securely in Jenkins Credentials Store.

Credential ID:

```text
dockerhub-creds
```

No Docker Hub passwords or access tokens are stored in the GitHub repository or Jenkinsfile.

### Jenkins Pipeline Stages

1. Checkout Source Code
2. Build Docker Image
3. Push Image to Docker Hub
4. Identify Active Environment
5. Deploy New Container
6. Health Check Candidate
7. Switch Nginx Traffic
8. Production Validation
9. Retire Old Container
10. Rollback on Failure

## 10. Blue-Green Deployment

Blue-Green deployment is implemented using two Docker containers on the same EC2 instance.

### Blue Environment

```text
Container: kanban-blue
Host Port: 8081
Status: Previous production version
```

### Green Environment

```text
Container: kanban-green
Host Port: 8082
Status: New deployment candidate
```

### Deployment Process

1. Jenkins identifies the currently active environment.
2. Jenkins builds and pushes a new Docker image.
3. The new container starts on the inactive port.
4. Jenkins verifies Docker container health.
5. Jenkins validates the HTTP response.
6. Nginx switches traffic to the new environment.
7. Jenkins validates production.
8. The previous container is stopped and retained for rollback.

### Traffic Switching

Nginx forwards requests to either:

```nginx
proxy_pass http://127.0.0.1:8081;
```

or:

```nginx
proxy_pass http://127.0.0.1:8082;
```

Nginx configuration is validated before reloading.

### Rollback Strategy

If candidate health validation fails, production traffic remains on the existing environment.

If production validation fails after switching, Jenkins:

1. Restarts the previous container.
2. Switches Nginx to the previous port.
3. Removes the failed candidate container.
4. Marks the pipeline as failed.

The previous image tag is retained in Docker Hub for recovery.

**Note:** This is a single-EC2 Blue-Green implementation. It reduces deployment downtime but does not protect against EC2 instance or host-level failure.

## 11. Docker Resource Limits

Application containers use the following resource limits:

```bash
--memory=512m
--cpus=1.0
```

These limits prevent an individual application container from consuming unlimited host resources.

## 12. Health Checks and Validation

Docker container status:

```bash
docker ps
```

Container health:

```bash
docker inspect kanban-blue \
  --format='{{.State.Health.Status}}'
```

Container logs:

```bash
docker logs kanban-blue
```

Application validation:

```bash
curl -I http://localhost/
```

JavaScript and CSS asset validation:

```bash
curl -I http://localhost/assets/index-D-5HsAqe.js

curl -I http://localhost/assets/index-CvfkmKRM.css
```

## 13. GitHub Webhook

GitHub Webhook is configured to trigger Jenkins automatically when new commits are pushed to the main branch.

Webhook endpoint:

```text
http://EC2-PUBLIC-IP:8080/github-webhook/
```

For a production deployment, use HTTPS and restrict Jenkins access.

## 14. Application Access

Jenkins:

```text
http://EC2-PUBLIC-IP:8080
```

Kanban Dashboard:

```text
http://EC2-PUBLIC-IP
```

Replace `EC2-PUBLIC-IP` with the actual public IPv4 address of your instance.

## 15. Monitoring and Troubleshooting

Check Docker containers:

```bash
docker ps -a
```

Check images:

```bash
docker images
```

Check container logs:

```bash
docker logs kanban-green
```

Monitor resource usage:

```bash
docker stats
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

Check Nginx configuration:

```bash
sudo nginx -t
```

Check Jenkins service:

```bash
sudo systemctl status jenkins
```

Application URL: http://43.204.227.179/

---

**Project:** Docker + Jenkins + AWS EC2 CI/CD Deployment

**Application:** Kanban Dashboard

**GitHub:** https://github.com/Vennilavanguvi/kanban-dashboard
