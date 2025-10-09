# Jenkins CI/CD Pipeline Setup with Docker Hub Integration

This project demonstrates the complete setup of a Jenkins CI/CD pipeline using Proxmox VMs, Docker, and Docker Hub integration for automated testing and deployment.

## Project Overview

This is a Node.js application with Express.js that implements a complete CI/CD pipeline using:

- **Jenkins Master**: Runs on VM1 with Docker
- **Jenkins Worker**: Runs on VM2 with Docker installation
- **Docker Hub**: For image storage and deployment
- **Automated Testing**: Jest for testing

## Architecture

![Jenkins Master Setup 1](img/diagram.png)

## Prerequisites

- Proxmox
- Docker
- Docker Hub account
- GitLab repository with Node.js application

---

## Step-by-Step Setup Guide

### Phase 1: VM Setup and Jenkins Master Installation

#### Step 1: Create Jenkins Master VM

![Jenkins Master Setup 1](img/jenkins-setup-master-1.png)

Initialize the first VM for Jenkins Master using Proxmox.

#### Step 2: Configure Jenkins Master Network

![Jenkins Master Setup 2](img/jenkins-setup-master-2.png)

Configure network settings and basic VM parameters.

#### Step 3: Complete Jenkins Master Configuration

![Jenkins Master Setup 3](img/jenkins-setup-master-3.png)

Finalize the Jenkins Master VM setup with proper resource allocation.

#### Step 4: Verify Jenkins Master Installation

![Jenkins Master Check](img/jenkins-master-check-4.png)

Confirm that Jenkins Master is properly installed and configured.

#### Step 5: Worker Check

![Jenkins Worker Check](img/jenkins-worker-check.png)

Verify that the Worker node is properly connected and operational.

### Phase 2: Jenkins Worker VM Setup

#### Step 6: Create Jenkins Worker VM

![Jenkins Worker Setup 5](img/jenkins-worker-setup-5.png)

Set up the second VM that will serve as the Jenkins worker node.

#### Step 7: Configure Worker VM Settings

![Jenkins Worker Setup 6](img/jenkins-worker-setup-6.png)

Configure the worker VM with appropriate settings for Jenkins agent.

#### Step 8: Finalize Worker VM Setup

![Jenkins Worker Setup 7](img/jenkins-worker-setup-7.png)

Complete the worker VM configuration and verify installation.

### Phase 3: Network Configuration

#### Step 9: Set Up Jenkins Network

![Jenkins Network for Work](img/jenkins-metwork-for-woth-8.png)

Configure networking between Jenkins Master and Worker nodes.

#### Step 10: Master SSH Connection Setup

![Successfully Connect Master SSH](img/successfuly-connect-master-ssh-9.png)

Establish SSH connectivity from Master to Worker node.

#### Step 11: Worker SSH Connection Verification

![Successfully Connect Worker SSH](img/successfully-connect-worker-ssh-10.png)

Verify that SSH connection between Master and Worker is working properly.

### Phase 4: Docker Installation

#### Step 12: Install Docker on Master

![Install Docker Master](img/install-docker-master-11.png)

Install Docker on the Jenkins Master VM.

#### Step 13: Add Jenkins to Docker Group

![Add Jenkins to Docker](img/add-jenkins-to-docker-12.png)

Add Jenkins user to Docker group for proper permissions.

#### Step 14: Verify Docker Installation

![Check Docker Installation](img/check-docker-installation-13.png)

Confirm that Docker is properly installed and accessible.

#### Step 15: Run Jenkins Container

![Run Docker Container with Jenkins](img/run-docker-container-with-jenkins-14.png)

Deploy Jenkins using Docker container.

### Phase 5: Jenkins Web Interface Setup

#### Step 16: Jenkins Browser Setup

![Jenkins in Browser Setup](img/jenkins-in-the-browser-setup-15.png)

Access Jenkins through web browser and perform initial configuration.

#### Step 17: Setup Jenkins User

![Setup Jenkins User](img/setup-jenkins-user-16.png)

Create and configure Jenkins admin user account.

#### Step 18: Create New Node (Master)

![Create New Node Master](img/create-new-node-master-17.png)

Configure the Jenkins Master node in the web interface.

#### Step 19: Create Permanent Agent

![Create Permanent Agent](img/create-permanent-agent-18.png)

Set up a permanent agent for the Jenkins Worker.

### Phase 6: SSH Key Configuration

#### Step 20: Generate SSH Key on Master

![Setup SSH Connect from Master to Worker](img/setup-ssh-to-connect-from-master-to-worker-generate-sshkey-on-master-19.png)

Generate SSH keys on the Master for secure communication.

#### Step 21: Check Generated Key on Master

![Check Gen Key on Master](img/check-gen-key-on-master-20.png)

Verify the SSH key generation on the Master node.

#### Step 22: Copy Public Key to Worker Node

![Copy Public Key to Worker Node from Master](img/copy-public-key-to-worker-node-from-master-21.png)

Transfer the public key to the Worker node for authentication.

### Phase 7: Worker Node Connection

#### Step 23: Setup Jenkins SSH

![Setup Jenkins SSH](img/sut-up-jenkins-ssh-22.png)

Configure SSH settings in Jenkins for Worker node connection.

#### Step 24: Test Connection from Jenkins to Worker

![Test Connection from Jenkins to Worker](img/test-connection-from-jenkins-to-worker-22.png)

Test the SSH connection between Jenkins Master and Worker.

#### Step 25: Successfully Setup Worker Node

![Successfully Setup Worker Node Jenkins](img/successfuly-setup-worker-node-jenkins-23.png)

Confirm successful Worker node setup and connection.

### Phase 8: Docker Hub Integration

#### Step 26: Create New Docker Hub Token

![New DockerHub Token](img/new-dockerhub-token-24.png)

Generate a new access token in Docker Hub for Jenkins integration.

#### Step 27: Copy New Docker Hub Token

![Copy New Docker Hub Token](img/copy-new-docker-hub-tocken-25.png)

Copy the generated token for use in Jenkins credentials.

#### Step 28: Add Docker Hub Credentials to Jenkins

![Add Docker Hub Credentials to Jenkins](img/add-docker-hub-credentials-to-jenkins-26.png)

Add Docker Hub credentials to Jenkins global credentials store.

#### Step 29: Add Docker Token to Jenkins Global Credentials

![Add Docker Token to Jenkins Global Credentials](img/add-docket-tocken-to-jenkins-global-credentials.png)

Configure the Docker Hub token in Jenkins global credentials.

### Phase 9: Pipeline Creation

#### Step 30: Add New Pipeline

![Add New Pipeline](img/add-new-pipeline-27.png)

Create a new Jenkins pipeline job.

#### Step 31: Jenkins Pipeline Step 1

![Jenkins Pipeline Step 1](img/jenkins-pipeline-step-1-30.png)

Configure the first step of the Jenkins pipeline.

#### Step 32: Jenkins Pipeline Step 2

![Jenkins Pipeline Step 2](img/jenkins-pipeline.step-2-30.png)

Set up the second step of the pipeline configuration.

#### Step 33: Jenkins Pipeline Step 3

![Jenkins Pipeline Step 3](img/jenkins-pipeline-step-3-30.png)

Configure the third step of the Jenkins pipeline.

#### Step 34: Jenkins Pipeline Step 4

![Jenkins Pipeline Step 4](img/jenkins-pipeline-step-4-30.png)

Set up the fourth step of the pipeline.

#### Step 35: Jenkins Pipeline Step 5

![Jenkins Pipeline Step 5](img/jenkins-pipeline-step-5-30.png)

Complete the pipeline configuration with the final step.

### Phase 10: Pipeline Execution and Results

#### Step 36: Jenkins Success Pipeline

![Jenkins Success Pipeline](img/jenkins-success-pipeline-29.png)

Monitor the successful execution of the Jenkins pipeline.

#### Step 37: Result of Successful Pipeline in Docker Hub

![Result of Successful Pipeline in Docker Hub](img/result-of-successul-pipeline-in-dockerhub-28.png)

Verify that the Docker image was successfully pushed to Docker Hub.

#### Step 38: Try Home Worker Docker Config JSON

![Try Home Worker Docker Config JSON](img/try-home-worker-docker-config-json-31.png)

Configure Docker authentication on the Worker node.

---

## Pipeline Configuration

The Jenkins pipeline performs the following steps:

1. **Checkout Code**: Pulls the latest code from the Git repository
2. **Build Docker Image**: Creates a Docker image on the Jenkins worker
3. **Run Tests**: Executes Jest tests in the Docker container
4. **Push to Docker Hub**: If tests pass, pushes the image to Docker Hub

### Pipeline Script (Jenkinsfile)

```groovy
pipeline {
    agent {
        label 'worker'
    }

    environment {
        DOCKER_HUB_USER = 'mishadevops206'
        DOCKER_REPO = "${DOCKER_HUB_USER}/simple-app"
        DOCKER_TAG = "latest"
        APP_PATH = 'forStep2'
    }

    stages {
        stage('Clone Repository') {
            steps {
                git url: 'https://gitlab.com/dan-it/groups/devops_soft.git',
                    branch: 'main',
                    credentialsId: 'gitlab-creds'
            }
        }

        stage('Build Docker Image') {
            steps {
                dir("${APP_PATH}") {
                    sh "docker build -t ${DOCKER_REPO}:${DOCKER_TAG} ."
                }
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    echo "Starting tests inside container..."
                    def testResult = sh(
                        script: "docker run --rm --entrypoint /bin/sh ${DOCKER_REPO}:${DOCKER_TAG} -c 'npm test'",
                        returnStatus: true
                    )

                    if (testResult != 0) {
                        echo "Tests failed. Exit code: ${testResult}. Image will NOT be pushed."
                        currentBuild.result = 'FAILURE'
                        error("Tests failed! Stopping pipeline.")
                    } else {
                        echo "Tests successful! Proceeding to push."
                    }
                }
            }
        }

        stage('Push Docker Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerHubCreds',
                    passwordVariable: 'DOCKER_PASSWORD',
                    usernameVariable: 'DOCKER_USERNAME'
                )]) {
                    sh "echo \"$DOCKER_PASSWORD\" | docker login -u \"$DOCKER_USERNAME\" --password-stdin"
                }

                sh "docker push ${DOCKER_REPO}:${DOCKER_TAG}"
            }
        }
    }

    post {
        always {
            sh "docker rmi -f ${DOCKER_REPO}:${DOCKER_TAG} || true"
            cleanWs()
        }
    }
}
```

### Pipeline Configuration Details

**Environment Variables:**

- `DOCKER_HUB_USER`: Your Docker Hub username (`mishadevops206`)
- `DOCKER_REPO`: Full repository name (`mishadevops206/simple-app`)
- `DOCKER_TAG`: Image tag (`latest`)
- `APP_PATH`: Application directory path (`forStep2`)

**Pipeline Stages:**

1. **Clone Repository**: Pulls code from GitLab repository using credentials
2. **Build Docker Image**: Builds Docker image on the worker node
3. **Run Tests**: Executes Jest tests with critical `--entrypoint` fix
4. **Push to Docker Hub**: Authenticates and pushes image to Docker Hub

**Key Features:**

- ✅ **Worker Node Execution**: Runs on labeled 'worker' node
- ✅ **GitLab Integration**: Uses GitLab credentials for repository access
- ✅ **Critical Test Fix**: Uses `--entrypoint /bin/sh` to properly run npm tests
- ✅ **Error Handling**: Stops pipeline if tests fail
- ✅ **Cleanup**: Removes Docker images after completion

## Application Details

### Node.js Application Structure

```
├── index.js          # Main application file
├── package.json      # Dependencies and scripts
├── tests/
│   └── app.test.js   # Jest test file
└── Dockerfile        # Docker configuration
```

## Image Sequence Reference

Here's the complete sequence of all images used in this setup:

1. `jenkins-setup-master-1.png` - Jenkins Master Setup 1
2. `jenkins-setup-master-2.png` - Jenkins Master Setup 2
3. `jenkins-setup-master-3.png` - Jenkins Master Setup 3
4. `jenkins-master-check-4.png` - Jenkins Master Check
5. `jenkins-worker-check.png` - Jenkins Worker Check
6. `jenkins-worker-setup-5.png` - Jenkins Worker Setup 5
7. `jenkins-worker-setup-6.png` - Jenkins Worker Setup 6
8. `jenkins-worker-setup-7.png` - Jenkins Worker Setup 7
9. `jenkins-metwork-for-woth-8.png` - Jenkins Network for Work
10. `successfuly-connect-master-ssh-9.png` - Successfully Connect Master SSH
11. `successfully-connect-worker-ssh-10.png` - Successfully Connect Worker SSH
12. `install-docker-master-11.png` - Install Docker Master
13. `add-jenkins-to-docker-12.png` - Add Jenkins to Docker
14. `check-docker-installation-13.png` - Check Docker Installation
15. `run-docker-container-with-jenkins-14.png` - Run Docker Container with Jenkins
16. `jenkins-in-the-browser-setup-15.png` - Jenkins in Browser Setup
17. `setup-jenkins-user-16.png` - Setup Jenkins User
18. `create-new-node-master-17.png` - Create New Node Master
19. `create-permanent-agent-18.png` - Create Permanent Agent
20. `setup-ssh-to-connect-from-master-to-worker-generate-sshkey-on-master-19.png` - Setup SSH Connect from Master to Worker
21. `check-gen-key-on-master-20.png` - Check Gen Key on Master
22. `copy-public-key-to-worker-node-from-master-21.png` - Copy Public Key to Worker Node from Master
23. `sut-up-jenkins-ssh-22.png` - Setup Jenkins SSH
24. `test-connection-from-jenkins-to-worker-22.png` - Test Connection from Jenkins to Worker
25. `successfuly-setup-worker-node-jenkins-23.png` - Successfully Setup Worker Node Jenkins
26. `new-dockerhub-token-24.png` - New DockerHub Token
27. `copy-new-docker-hub-tocken-25.png` - Copy New Docker Hub Token
28. `add-docker-hub-credentials-to-jenkins-26.png` - Add Docker Hub Credentials to Jenkins
29. `add-new-pipeline-27.png` - Add New Pipeline
30. `add-docket-tocken-to-jenkins-global-credentials.png` - Add Docker Token to Jenkins Global Credentials
31. `jenkins-pipeline-step-1-30.png` - Jenkins Pipeline Step 1
32. `jenkins-pipeline.step-2-30.png` - Jenkins Pipeline Step 2
33. `jenkins-pipeline-step-3-30.png` - Jenkins Pipeline Step 3
34. `jenkins-pipeline-step-4-30.png` - Jenkins Pipeline Step 4
35. `jenkins-pipeline-step-5-30.png` - Jenkins Pipeline Step 5
36. `jenkins-success-pipeline-29.png` - Jenkins Success Pipeline
37. `result-of-successul-pipeline-in-dockerhub-28.png` - Result of Successful Pipeline in Docker Hub
38. `try-home-worker-docker-config-json-31.png` - Try Home Worker Docker Config JSON

## Additional Images

- `add-gitlab-tocket-to-jenkins-creds-28.png` - Add GitLab Token to Jenkins Credentials
- `create-new-access-tocke-gitlab-28.png` - Create New Access Token GitLab

## Conclusion

This setup provides a complete CI/CD pipeline using Jenkins, Docker, and Docker Hub. The pipeline automatically builds, tests, and deploys the Node.js application whenever changes are pushed to the repository.

The entire process is documented with detailed screenshots showing each step of the configuration, making it easy to reproduce and troubleshoot any issues that may arise.
