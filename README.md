# DevOps CI/CD Pipeline Project

## Project Description
A beginner-friendly DevOps capstone project using
Docker, Jenkins and GitHub Actions.

## Technologies Used
- Linux
- Git
- GitHub
- Docker
- Jenkins
- GitHub Actions
- Nginx

## Project Workflow
1. Create HTML application.
2. Build Docker image.
3. Run Docker container.
4. Configure Jenkins pipeline.
5. Configure GitHub Actions.
6. Automate Docker image building.

## Docker Commands

Build:
docker build -t devops-web-app:1.0 .

Run:
docker run -d -p 8080:80 --name devops-app devops-web-app:1.0

Check:
docker ps

GitHub Actions CI test
