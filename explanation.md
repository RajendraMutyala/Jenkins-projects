# 🚀 Jenkins CI/CD Pipeline for a Java Web Application

> Commit Java code. Jenkins builds it, packages it in Docker, deploys it, and verifies it — automatically.

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Apache-Maven-C71A36?logo=apachemaven&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Source-181717?logo=github&logoColor=white)

---

## 📖 Overview

This project shows a complete CI/CD pipeline for a small Java web application using Jenkins and Docker. Jenkins watches the GitHub repository, builds the application with Maven, creates a Docker image, replaces the running container, and checks that the app responds over HTTP.

The application itself is intentionally simple: a Java 17 HTTP server built on `com.sun.net.httpserver` that returns a small HTML welcome page. The focus of the project is the automation around it, not the app.

**Every two minutes, Jenkins checks for changes. If the code changed, a new version is built and deployed with no manual steps.**

### ✨ What the Pipeline Does

- ⏱️ Polls GitHub for changes every two minutes
- 📥 Clones the `main` branch and verifies the source file exists
- 🔨 Builds the JAR with Maven and archives it
- 🐳 Builds a fresh Docker image with no cache
- 🏷️ Tags the image with the build number and `latest`
- 🔄 Replaces the running container with the new image
- 🌐 Verifies the deployment with a retrying cURL request
- 📊 Prints clear success and failure messages in the Jenkins console

---

## 🏗️ Pipeline Architecture

```mermaid
flowchart LR
    G[🐙 GitHub Repository<br/>main branch] -->|pollSCM every 2 min| J[🔧 Jenkins Pipeline]
    J --> C[📥 Git Clone]
    C --> M[🔨 Maven Build<br/>mvn clean package]
    M --> JAR[📦 target/*.jar]
    JAR --> D[🐳 Docker Build<br/>jenkins-projects:BUILD_NUMBER]
    D --> R[🔄 Replace Container<br/>jenkins-projects-app]
    R --> V[✅ cURL Check<br/>localhost:8081]
    V --> U[🌍 Running App]
```

### 🔄 Stage-by-Stage Flow

1. **Trigger** — Jenkins polls the Git repository every two minutes.
2. **Git Clone** — Checks out `main` and confirms `App.java` exists.
3. **Maven Build** — Runs `mvn -B clean package` and verifies the JAR was created.
4. **Docker Image** — Builds the image with `--pull --no-cache` and tags it twice.
5. **Deployment** — Removes the old container, starts the new one, and tests it with cURL.
6. **Post actions** — Prints stage-appropriate success, failure, or completion messages.

---

## 🛠️ Tools Used

| Tool | Role |
|---|---|
| Jenkins | Runs the declarative pipeline |
| GitHub | Hosts the source code |
| Apache Maven | Builds and packages the Java application |
| Java 17 | Compiles and runs the app |
| Docker | Builds and runs the container image |
| cURL | Verifies the deployed app responds |

---

## 📁 Project Structure

```text
Jenkins-projects/
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── example/
│                   └── App.java
├── screenshots/
│   └── pipeline and deployment images
├── Dockerfile
├── Jenkinsfile
├── pom.xml
└── Readme.md
```

---

## ☕ The Java Application

`App.java` starts an HTTP server on port `8080` by default, or the value of the `PORT` environment variable. Every request to `/` returns a small HTML page.

```java
package com.example;

import com.sun.net.httpserver.HttpServer;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;

public class App {
    public static void main(String[] args) throws Exception {
        int port = Integer.parseInt(
            System.getenv().getOrDefault("PORT", "8080")
        );

        HttpServer server = HttpServer.create(
            new InetSocketAddress("0.0.0.0", port), 0
        );

        server.createContext("/", exchange -> {
            String html = """
                <!DOCTYPE html>
                <html>
                <head>
                    <title>Jenkins Docker App</title>
                </head>
                <body>
                    <h1>Hello there, welcome to jenkins</h1>
                </body>
                </html>
                """;

            byte[] response = html.getBytes(StandardCharsets.UTF_8);
            exchange.getResponseHeaders().set(
                "Content-Type", "text/html; charset=UTF-8"
            );
            exchange.sendResponseHeaders(200, response.length);

            try (OutputStream out = exchange.getResponseBody()) {
                out.write(response);
            }
        });

        server.start();
        System.out.println("Web application listening on port " + port);
    }
}
```

### Key Details

- No Spring Boot and no external dependencies — just the JDK HTTP server.
- Binds to `0.0.0.0`, so the container port is reachable from outside.
- Defaults to port `8080`, which matches the Docker port mapping.
- The pipeline's cURL check hits the root path `/`, which this handler serves.

---

## 📦 pom.xml

Maven produces the exact JAR the Dockerfile expects.

| Setting | Value |
|---|---|
| Group ID | `com.example` |
| Artifact ID | `jenkins-projects` |
| Version | `1.0.0` |
| Java release | `17` |
| Main class | `com.example.App` |
| Compiler plugin | `3.13.0` |
| JAR plugin | `3.4.2` |

The final artifact is `target/jenkins-projects-1.0.0.jar`. The JAR plugin writes the `Main-Class` entry into the manifest, which is why `java -jar app.jar` starts the application without extra flags.

---

## 🐳 Dockerfile

```dockerfile
# Use Java 17 runtime
FROM eclipse-temurin:17-jre

# Set working directory inside container
WORKDIR /app

# Copy Maven-generated JAR into container
COPY target/jenkins-projects-1.0.0.jar app.jar

# Run the Java application
CMD ["java", "-jar", "app.jar"]
```

### Why This Dockerfile Works

- The JRE image is smaller than a full JDK and is enough to run the JAR.
- `WORKDIR /app` keeps the container filesystem tidy.
- The JAR is copied from `target/`, so the image build must happen **after** the Maven stage.
- No `EXPOSE` instruction is required; the port is published at runtime with `-p`.

---

## 🔧 Jenkinsfile

The pipeline is declarative and defines all configuration in one `environment` block.

```groovy
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        GIT_URL = 'https://github.com/RajendraMutyala/Jenkins-projects.git'
        GIT_BRANCH = 'main'
        DOCKER_IMAGE = 'jenkins-projects'
        CONTAINER_NAME = 'jenkins-projects-app'
        APP_PORT = '8081'
    }

    stages {
        stage('Git Clone') {
            steps {
                git branch: "${GIT_BRANCH}", url: "${GIT_URL}"
                sh '''
                    set -eu
                    test -f src/main/java/com/example/App.java
                    git log -1 --oneline
                '''
            }
        }

        stage('Maven Build') {
            steps {
                sh '''
                    set -eu
                    mvn -B clean package
                    test -s target/jenkins-projects-1.0.0.jar
                '''
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Docker Image') {
            steps {
                sh '''
                    set -eu
                    docker build --pull --no-cache \
                        -t "$DOCKER_IMAGE:$BUILD_NUMBER" .
                    docker tag "$DOCKER_IMAGE:$BUILD_NUMBER" "$DOCKER_IMAGE:latest"
                '''
            }
        }

        stage('Deployment') {
            steps {
                sh '''
                    set -eu
                    docker rm -f "$CONTAINER_NAME" 2>/dev/null || true
                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        --restart unless-stopped \
                        -p "$APP_PORT:8080" \
                        "$DOCKER_IMAGE:$BUILD_NUMBER"
                    sleep 3
                    curl --fail --retry 5 --retry-delay 2 \
                        http://127.0.0.1:$APP_PORT/
                '''
            }
        }
    }

    post {
        success { echo 'Application URL: http://YOUR_SERVER_PUBLIC_IP:8081' }
        failure { echo 'Pipeline failed. Check Console Output.' }
        always  { echo 'Jenkins pipeline execution finished.' }
    }
}
```

> The excerpt above keeps the important behavior of the real `Jenkinsfile`. The original also prints extra status messages and the full Docker build and run commands.

### Pipeline Configuration

| Variable | Value | Meaning |
|---|---|---|
| `GIT_URL` | Repository URL | Source location |
| `GIT_BRANCH` | `main` | Branch to build |
| `DOCKER_IMAGE` | `jenkins-projects` | Local image name |
| `CONTAINER_NAME` | `jenkins-projects-app` | Running container name |
| `APP_PORT` | `8081` | Host port exposed to users |

### Why `--pull --no-cache`

- `--pull` fetches the newest base image, which includes security fixes.
- `--no-cache` rebuilds every layer, so stale layers cannot hide a problem.
- The tradeoff is a slower build, which is acceptable for a small app.

### Why the Tag Uses `$BUILD_NUMBER`

Each build produces a unique tag such as `jenkins-projects:12`, and `latest` points to the newest image. The container runs the numbered tag, so you can trace exactly which build is live.

---

## 🚀 Setup Guide

### Prerequisites

- A Linux server or EC2 instance with Jenkins installed
- Java 17 on the Jenkins agent
- Maven installed
- Docker installed and usable by the Jenkins user
- Port `8081` open in the security group or firewall

### 1. Install the Required Tools

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk maven docker.io curl
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Logging out and back in, or restarting Jenkins, applies the Docker group change.

### 2. Install Jenkins Plugins

- Git plugin
- Pipeline plugin
- Docker Pipeline (optional)
- Credentials Binding (optional)

### 3. Create the Pipeline Job

1. New Item → **Pipeline**
2. Pipeline script from SCM → **Git**
3. Repository URL: `https://github.com/RajendraMutyala/Jenkins-projects.git`
4. Branch: `*/main`
5. Script path: `Jenkinsfile`
<img width="1440" height="900" alt="Screenshot 2026-10-22 at 5 07 25 PM" src="https://github.com/user-attachments/assets/4d7b307d-e108-4a0b-b4c2-13998171db7c" />

### 4. Run the Build

Click **Build Now**. The console should show the clone, Maven build, Docker build, container start, and a successful cURL response.
<img width="1440" height="900" alt="Screenshot 2026-10-22 at 5 35 52 PM" src="https://github.com/user-attachments/assets/047608da-9aba-41f9-a435-642a564d5f03" />

### 5. Open the Application

```text
http://YOUR_SERVER_PUBLIC_IP:8081
```

You should see the welcome page with "Hello there, welcome to jenkins".
<img width="1440" height="900" alt="Screenshot 2026-10-22 at 7 55 17 PM" src="https://github.com/user-attachments/assets/3c024a89-75d5-4b01-90b7-a3095e2b1286" />

---

## 🧪 Testing Checklist

| Test | Expected Result |
|---|---|
| Jenkins polls the repo | A build starts within two minutes of a push |
| Git Clone stage | Commit hash is printed and `App.java` is found |
| Maven Build stage | `target/jenkins-projects-1.0.0.jar` exists |
| Artifacts | The JAR appears in the build artifacts |
| Docker Image stage | Two tags exist: build number and `latest` |
| Deployment stage | Container is running and cURL returns success |
| Browser check | Welcome page loads on port `8081` |
| Push a change | A new build number and container replace the old one |

---

## 🧩 Troubleshooting

- **`permission denied` on Docker socket:** Add the `jenkins` user to the `docker` group and restart Jenkins.
- **`mvn: command not found`:** Install Maven on the agent or configure a Maven tool in Jenkins.
- **`release version 17 not supported`:** The Jenkins agent is running an older JDK. Install and select Java 17.
- **`COPY failed: target/...jar not found`:** The Docker stage ran before the Maven build, or the package failed.
- **cURL check fails:** The app may need more than three seconds to start, or the container crashed. Check `docker logs jenkins-projects-app`.
- **Port already in use:** Another process is using `8081`. Change `APP_PORT` or stop the conflicting service.
- **App unreachable from a browser:** Open port `8081` in the security group, and confirm the container is running.
- **Old container keeps running:** The `docker rm -f` command must run before `docker run`.
- **Builds trigger too often:** Replace `pollSCM` with a GitHub webhook for instant, efficient triggers.

---

## 🔒 Security and Production Notes

- Jenkins needs access to the Docker socket, which is effectively root-level access. Restrict who can configure jobs.
- The app has no authentication and no HTTPS. Put it behind a reverse proxy such as Nginx with TLS.
- Port `8081` is bound on all interfaces. Restrict it with a firewall or bind to localhost behind a proxy.
- The image is built locally and never pushed to a registry, so it only exists on this Jenkins server.
- There are no automated unit tests; the cURL check only confirms the app returns a response.
- Add credentials and use SSH for private repositories instead of a public clone URL.

---

## 📚 What I Learned

- How a declarative Jenkins pipeline is structured with stages and post actions
- How `pollSCM` triggers builds without a webhook
- How Maven produces a runnable JAR with a manifest main class
- How a Dockerfile copies a build artifact into a runtime image
- How to tag images by build number for traceability
- How to replace a running container safely with `docker rm -f` and `docker run`
- How a retrying cURL check acts as a basic deployment smoke test
- Why the Jenkins user needs Docker group membership

---

## 🚧 Future Improvements

- [ ] Replace polling with a GitHub webhook
- [ ] Push images to Docker Hub or Amazon ECR
- [ ] Add JUnit tests and run them in the Maven stage
- [ ] Add a `HEALTH` endpoint instead of testing `/`
- [ ] Run the container with a read-only filesystem and non-root user
- [ ] Add a staging environment before production
- [ ] Add a rollback step when the smoke test fails
- [ ] Use Jenkins shared libraries for reusable pipeline code
- [ ] Add Nginx and HTTPS in front of the app
- [ ] Add multibranch pipeline support

---

## 👤 Author

**Rajendra Mutyala**

- GitHub: [@RajendraMutyala](https://github.com/RajendraMutyala)

---

<p align="center">Build, containerize, deploy, verify 🔁☕</p>
