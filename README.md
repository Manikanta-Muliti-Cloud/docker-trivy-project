# Project 7: Docker + Trivy Security Scanning

## Overview

This project demonstrates containerization and security scanning of a calculator application using Docker and Trivy on AWS EC2.

## Architecture

GitHub Repository
      ↓
AWS EC2
      ↓
Docker Build
      ↓
Docker Image
      ↓
Trivy Security Scan
      ↓
Docker Container
      ↓
Browser Access

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Git & GitHub
- Docker
- Trivy
- Nginx

## Steps Performed

1. Launched Ubuntu EC2 Instance.
2. Connected to EC2 using SSH.
3. Installed Docker.
4. Cloned Calculator Application from GitHub.
5. Created Dockerfile.
6. Built Docker Image.
7. Scanned Image using Trivy.
8. Ran Docker Container.
9. Verified application through browser.

## Commands

### Build Docker Image

docker build -t calculator-app:v1 .

### Run Container

docker run -d -p 8081:80 --name calculator-container calculator-app:v1

### Trivy Scan

trivy image calculator-app:v1

## Outcome

Successfully containerized the application, performed vulnerability scanning, and deployed it on AWS EC2.
