# Automated-CI-CD-Pipeline-Using-Jenkins-GitHub-Docker-and-AWS


## Project Overview

This project demonstrates an automated CI/CD pipeline using Jenkins, GitHub, Docker, and AWS EC2.

Whenever a developer pushes code changes to GitHub, a GitHub Webhook triggers the Jenkins pipeline. Jenkins fetches the source code, builds a Docker image using a Dockerfile, and pushes the image to Docker Hub. The Docker image is then deployed as a container on an Ubuntu EC2 instance.

## Project Objectives

- Automate the CI/CD process using Jenkins.
- Manage source code using Git and GitHub.
- Configure GitHub Webhooks to trigger Jenkins builds.
- Build Docker images automatically.
- Store Docker images in Docker Hub.
- Deploy the application on an AWS EC2 instance.

## Technologies Used

- **AWS EC2:** Provides the cloud-based Ubuntu server for deployment.
- **Linux (Ubuntu):** Operating system used to host the application.
- **Git:** Version control system for tracking source code changes.
- **GitHub:** Remote repository for storing application code.
- **GitHub Webhook:** Triggers Jenkins when code changes are pushed.
- **Jenkins:** Automates the CI/CD pipeline.
- **Docker:** Packages the application into a container.
- **Dockerfile:** Defines the instructions to build the Docker image.
- **Docker Hub:** Stores and manages Docker images.

## Architecture


Developer
   |
Git / GitHub
   |
GitHub Webhook
   |
Jenkins
   |
Checkout Source Code
   |
Build Docker Image
   |
Push Image to Docker Hub
   |
AWS EC2 (Ubuntu)
   |
Pull Docker Image
   |
Run Docker Container
   |
Web Application



## Implementation Steps

1. Launch an Ubuntu EC2 instance on AWS.
2. Connect to the EC2 instance using SSH or PuTTY.
3. Install and configure Java and Jenkins.
4. Install Docker on the EC2 instance.
5. Create a GitHub repository for the application.
6. Create a Dockerfile to package the web application.
7. Configure Docker Hub credentials in Jenkins.
8. Create a Jenkins Pipeline job connected to the GitHub repository.
9. Configure a GitHub Webhook to trigger Jenkins when code is pushed.
10. Create a Jenkins pipeline with Checkout, Build Docker Image, and Push to Docker Hub stages.
11. Deploy the Docker image on the Ubuntu EC2 instance.
12. Test the pipeline by modifying the application code and pushing the changes to GitHub.

## CI/CD Workflow

1. Developer pushes code changes to GitHub.
2. GitHub Webhook triggers the Jenkins pipeline.
3. Jenkins fetches the latest source code.
4. Jenkins builds the Docker image.
5. Jenkins pushes the image to Docker Hub.
6. The latest image is pulled and deployed on the EC2 instance.
7. The application runs inside a Docker container.

##  Outcome

Successfully configured a Jenkins-based CI/CD pipeline that automates source code checkout, Docker image creation, and image publishing. The application is deployed on an AWS EC2 Ubuntu instance and can be accessed through its public IP address.

