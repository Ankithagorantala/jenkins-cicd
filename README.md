# Jenkins CI/CD Pipeline Using Docker

## Project Overview
This project demonstrates how to create a simple CI/CD pipeline using Jenkins and Docker. The pipeline automates the build, test, and deployment process of a simple web application.

## Objectives
- Create a simple web application.
- Build a Docker image using a Dockerfile.
- Configure a Jenkins pipeline using a Jenkinsfile.
- Automate Build, Test, and Deploy stages.
- Run the application inside a Docker container.

## Technologies Used
- Jenkins
- Docker
- Git and GitHub
- HTML
- Nginx
- VS Code

## Project Structure

```text
jenkins-cicd/
├── app/
│   └── index.html
├── Screenshots/
│   ├── 01-github-repo.png
│   ├── 02-docker-image.png
│   ├── 03-docker-cont.png
│   ├── 04-pipeline-stages.png
│   ├── 05-jenkins-success.png
│   └── 06-application-output.png
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## CI/CD Pipeline Stages

1. **Build:** Builds the Docker image.
2. **Test:** Checks whether the application HTML file exists inside the image.
3. **Deploy:** Runs the application in a Docker container.
4. **Post Actions:** Displays the pipeline completion status.

## Docker Commands

Build Docker image:

```bash
docker build -t jenkins-cicd:v1 .
```

Run Docker container:

```bash
docker run -d -p 8081:80 --name jenkins-app jenkins-cicd:v1
```

Check running containers:

```bash
docker ps
```

## Application Output

Open the following URL in your browser:

http://localhost:8081

Expected output:

**Hello! Jenkins CI/CD Pipeline**

My first Jenkins deployment is successful.

## Project Screenshots

### 1. GitHub Repository
![GitHub Repository](Screenshots/01-github-repo.png)

### 2. Docker Image
![Docker Image](Screenshots/02-docker-image.png)

### 3. Docker Container
![Docker Container](Screenshots/03-docker-cont.png)

### 4. Jenkins Pipeline Stages
![Pipeline Stages](Screenshots/04-pipeline-stages.png)

### 5. Jenkins Build Success
![Jenkins Success](Screenshots/05-jenkins-success.png)

### 6. Application Output
![Application Output](Screenshots/06-application-output.png)

## Result

Successfully created and executed a simple Jenkins CI/CD pipeline to build, test, and deploy a web application using Docker.

## Author

Ankitha Gorantala
