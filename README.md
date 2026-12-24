
# NovaTech Solutions - Company Landing Page

## 1. Application Overview

NovaTech Solutions is a professional and responsive company
landing page developed using HTML5 and CSS3.

The website provides information about company services,
business values, and contact information.

It is designed to work across desktop, tablet, and mobile devices.

### Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- Git and GitHub
- Docker Hub

No frontend frameworks, backend services, databases,
or external APIs are required.

---

## 2. Project Structure

```text
company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md
```

### File Description

| File | Description |
|------|-------------|
| index.html | Main website structure and content |
| style.css | Website styling and responsive design |
| Dockerfile | Docker image configuration |
| Jenkinsfile | Jenkins CI/CD pipeline |
| README.md | Project documentation |

---

## 3. Website Sections

The landing page contains:

1. Navigation bar
2. Hero section
3. About Us
4. Services
5. Why Choose Us
6. Contact section
7. Footer

### Design Features

- Modern professional design
- Responsive layouts
- CSS hover effects
- Smooth scrolling
- Professional typography
- Reusable CSS variables
- Mobile-friendly navigation

---

## 4. Run Locally

Clone the repository:

```bash
git clone https://github.com/USERNAME/company-website.git
```

Navigate into the project:

```bash
cd company-website
```

Open the website:

```text
index.html
```

You can also use a local development server:

```bash
python3 -m http.server 8000
```

Open:

```text
http://localhost:8000
```

---

## 5. Docker Implementation

Docker is used to package the static website
inside an Nginx container.

### Build Docker Image

```bash
docker build -t company-website .
```

### Run Docker Container

```bash
docker run -d \
  --name company-website \
  -p 9090:80 \
  company-website
```

### Access Application

Open:

```text
http://localhost:9090
```

### Check Running Container

```bash
docker ps
```

### View Container Logs

```bash
docker logs company-website
```

### Stop Container

```bash
docker stop company-website
```

### Remove Container

```bash
docker rm company-website
```

---

## 6. Docker Hub Configuration

Create a repository in Docker Hub.

Example:

```text
mycompany/company-website
```

Authenticate:

```bash
docker login
```

Build the image:

```bash
docker build \
  -t mycompany/company-website:latest .
```

Push the image:

```bash
docker push mycompany/company-website:latest
```

---

## 7. Jenkins CI/CD Implementation

The project uses a Jenkins Declarative Pipeline
to automate Docker image creation and deployment.

### Pipeline Architecture

```text
              GitHub Repository
                      |
                      |
                Jenkins Pipeline
                      |
                      |
             Build Agent
             build-server
                      |
               Git Checkout
                      |
                Docker Build
                      |
                Docker Login
                      |
                Docker Push
                      |
                      v
                 Docker Hub
                      |
                      |
             Deployment Agent
             deploy-server
                      |
                Docker Pull
                      |
             Stop Old Container
                      |
              Remove Old Container
                      |
               Run New Container
                      |
              Verify HTTP Response
                      |
                      v
             Application Running
                Port 9090
```

### Jenkins Agent Requirements

#### Build Agent

Label:

```text
build-server
```

Required software:

- Docker Engine
- Git

Responsibilities:

- Clone GitHub repository
- Build Docker image
- Authenticate with Docker Hub
- Push Docker image

#### Deployment Agent

Label:

```text
deploy-server
```

Required software:

- Docker Engine
- curl

Responsibilities:

- Pull Docker image
- Stop previous application container
- Remove previous container
- Run new container
- Verify deployment

The Jenkins controller is not used to build or deploy the application.

---

## 8. Jenkins Credentials Configuration

Navigate to:

```text
Jenkins Dashboard
    → Manage Jenkins
    → Credentials
    → System
    → Global credentials
    → Add Credentials
```

Select:

```text
Kind: Username with password
```

Enter:

```text
Username: Your Docker Hub username
Password: Your Docker Hub access token
ID: dockerhub-credentials
```

Never store Docker Hub passwords or access tokens
directly inside the Jenkinsfile.

---

## 9. Configure Jenkinsfile Placeholders

Replace the following placeholders:

### Docker Hub Username

```groovy
DOCKERHUB_USERNAME = 'mycompany'
```

### Docker Hub Repository

```groovy
DOCKERHUB_REPOSITORY = 'company-website'
```

### Jenkins Credential ID

```groovy
credentialsId: 'dockerhub-credentials'
```

### GitHub Repository URL

```groovy
url: 'https://github.com/mycompany/company-website.git'
```

Ensure that the repository contains the following files:

```text
index.html
style.css
Dockerfile
Jenkinsfile
README.md
```

The pipeline assumes the GitHub default branch is named `main`.

---

## 10. Jenkins Pipeline Execution

Create a Jenkins Pipeline job.

Steps:

1. Open Jenkins Dashboard.
2. Select New Item.
3. Enter `Company-Landing-Page`.
4. Select Pipeline.
5. Configure the Git repository and pipeline script.
6. Save the job.
7. Select Build Now.

The pipeline performs the following operations:

### Stage 1: Build and Push Docker Image

Runs on:

```text
build-server
```

Operations:

- Checkout GitHub repository.
- Build Docker image.
- Login to Docker Hub.
- Push versioned image.
- Push latest image.

### Stage 2: Deploy Application

Runs on:

```text
deploy-server
```

Operations:

- Pull Docker image.
- Stop previous container.
- Remove previous container.
- Start the new application container.
- Verify HTTP response.

---

## 11. Verify Deployment

After a successful Jenkins pipeline execution,
open the deployment server:

```text
http://DEPLOYMENT_SERVER_IP:9090
```

Check the container:

```bash
docker ps
```

Check application logs:

```bash
docker logs company-website
```

Test HTTP availability:

```bash
curl -I http://localhost:9090
```

Expected response:

```text
HTTP/1.1 200 OK
Server: nginx
```

---

## 12. Security Considerations

- Never hardcode Docker Hub passwords.
- Store credentials in Jenkins Credentials.
- Use Docker Hub access tokens.
- Restrict access to Jenkins agents.
- Keep Docker Engine updated.
- Use unique Docker image tags.
- Restrict access to deployment server ports.
- Use HTTPS and a reverse proxy when exposing
  the application publicly.
- Configure appropriate Docker permissions
  for Jenkins agent users.

---

## 13. Application Access

Local development:

```text
http://localhost:8000
```

Docker:

```text
http://localhost:9090
```

Remote deployment:

```text
http://DEPLOYMENT_SERVER_IP:9090
```

---

## 14. Future Enhancements

Possible improvements:

- Custom domain configuration
- HTTPS using Let's Encrypt
- Nginx reverse proxy
- Automated rollback
- Docker image vulnerability scanning
- Jenkins notifications
- Monitoring and logging
- Separate staging and production environments

---

## 15. License

This project is intended for educational,
demonstration, and company website development purposes.
