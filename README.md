# Hybrid CI/CD Pipeline: Jenkins Multibranch to AWS EC2

A Jenkins multibranch pipeline that tests, containerizes, and deploys a Flask application to an AWS EC2 instance.
The network and server are created with **Terraform**, the server is prepared with **Ansible**, and the pipeline
uses a dedicated **Docker SSH build agent** (a container on a local VM) and an **EC2 deployment agent**.
Linting and tests run inside ephemeral Docker containers, so no dependencies are installed on the agents.

## Architecture

![Architecture diagram](archi/diagram.png)

## How it works

1. A developer pushes code to GitHub. Jenkins (multibranch pipeline `hybrid-cicd-pipeline`, running on the local VM) picks up each branch.
2. **Stage 1: Lint & Test** runs on the `docker-ssh-agent` (a container on the local VM). The app image is built from `Dockerfile_app` and a throw-away container (`docker run --rm`) checks `app.py` with `py_compile`, so no dependencies are installed on the agent itself.
3. **Stage 2: Build & Push** builds the image and pushes it to Docker Hub as `islamragab/flask-app:<BUILD_NUMBER>` and `:latest` (login uses the Jenkins credential `docker-hub-credentials`).
4. **Stage 3: Deploy on AWS EC2** runs on the `aws-ec2-agent`: it pulls the new image, removes the old `flask-app` container, and starts the new one on port `8080`.
5. The app is available at `http://<EC2_PUBLIC_IP>:8080`.

## Pipeline run

![Jenkins multibranch pipeline](archi/jenkins-pipeline.png)

## Tech stack

| Tool | Used for |
|---|---|
| Jenkins (multibranch) | CI/CD orchestration (`Jenkinsfile`) |
| Docker | Test container, app image, SSH build agent image (`Dockerfile`, `Dockerfile_app`) |
| Docker Hub | Image registry |
| Terraform | VPC, Internet Gateway, public subnet, route table, security group, key pair, EC2 (RHEL 9, t3.micro) in `us-east-1` |
| Ansible | EC2 setup: 2 GB swap, Java 17, Docker CE, `docker` group |
| Flask (Python 3.11) | Sample web application |
| AWS EC2 | Deployment node and Jenkins agent |

## Repository structure

```
.
├── Jenkinsfile        # Pipeline: Lint & Test, Build & Push, Deploy
├── Dockerfile         # Jenkins SSH build agent (jenkins/ssh-agent:alpine + docker-cli)
├── Dockerfile_app     # Flask app image
├── app/               # Flask app (app.py, requirements.txt)
├── main.tf            # AWS infrastructure
├── playbook.yml       # EC2 configuration
├── inventory          # Ansible inventory (EC2 IP)
├── ansible.cfg
└── archi/             # Architecture diagram and screenshots
```

## Setup

1. **Provision AWS** (needs AWS credentials and the public key `~/.ssh/jenkins_agent_key.pub`):
   ```bash
   terraform init
   terraform apply
   ```
   Copy the `ec2_public_ip` output into `inventory`.
2. **Configure the EC2 instance:**
   ```bash
   ansible-playbook playbook.yml
   ```
3. **Jenkins:**
   - Build the agent image from `Dockerfile` and add it as a node with the label `docker-ssh-agent`.
   - Add the EC2 instance as an SSH node with the label `aws-ec2-agent`.
   - Add the credential `docker-hub-credentials` (Docker Hub username and password/token).
   - Create a **Multibranch Pipeline** that points to this repository.
4. Push a commit and open `http://<EC2_PUBLIC_IP>:8080`.

## Notes and possible improvements

- Stage 1 is a syntax check (`py_compile`). Adding `flake8` and `pytest` would make it a real lint and test stage.
- The security group allows SSH (22) from `0.0.0.0/0`. Restrict it to your own IP.
- The Ansible task is named "Install Java 21" but installs `java-17-openjdk`. Rename the task or change the package.
- Deploy runs on every branch. Limiting Stage 3 to `master` (`when { branch 'master' }`) would avoid deploying feature branches.
