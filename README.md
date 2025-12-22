# 🚀 End-to-End DevOps Project on AWS

**CI/CD • Kubernetes • Monitoring • Security**

## 📌 Project Overview

This project demonstrates a **production-grade DevOps workflow** using AWS infrastructure, automated CI/CD pipelines, containerization, Kubernetes orchestration, security scanning, and full-stack monitoring.

---

## 🏗️ Architecture Overview

| Component             | Purpose                       |
| --------------------- | ----------------------------- |
| AWS EC2 (7 instances) | Infrastructure backbone       |
| Kubernetes (3 nodes)  | Container orchestration       |
| Jenkins               | CI/CD automation              |
| SonarQube             | Code quality & quality gate   |
| Nexus Repository      | Artifact management           |
| Prometheus & Grafana  | Metrics & visualization       |
| Blackbox Exporter     | Website & endpoint monitoring |

---

## 🔐 Prerequisites

* AWS Account
* GitHub Repository
* Docker Hub Account
* Domain or sample web application
* Tools used:

  * **MobaXterm** (SSH access)
  * Docker
  * Kubernetes (kubeadm)
  * Jenkins
  * SonarQube
  * Nexus
  * Prometheus & Grafana
  * Trivy

---

## 🔹 Step 1: AWS EC2 Provisioning

1. Launch **7 EC2 instances (Amazon Linux / Ubuntu)**:

   * 3 → Kubernetes cluster (1 master, 2 workers)
   * 1 → Jenkins
   * 1 → SonarQube
   * 1 → Nexus
   * 1 → Monitoring stack

2. Configure **Security Groups**:

   * Allow required ports:

     * 22 (SSH)
     * 8080 (Jenkins)
     * 9000 (SonarQube)
     * 8081 (Nexus)
     * 9090 (Prometheus)
     * 3000 (Grafana)
     * 9115 (Blackbox)
     * Kubernetes ports (6443, 10250, etc.)

3. Access all servers securely using **MobaXterm SSH**.

---

## 🔹 Step 2: Kubernetes Cluster Setup

1. Install Docker & Kubernetes components on all 3 nodes.
2. Initialize cluster on master:

   ```bash
   kubeadm init
   ```
3. Configure `kubectl` access.
4. Join worker nodes using `kubeadm join`.
5. Deploy CNI plugin (Calico).

---

## 🔹 Step 3: Jenkins Installation & Configuration

1. Install Jenkins on dedicated EC2.
2. Configure:

   * Java
   * Maven
   * Docker
   * Trivy
3. Install Jenkins plugins:

   * Git
   * Pipeline
   * SonarQube Scanner
   * Email Extension
4. Configure:

   * GitHub credentials
   * Docker Hub credentials
   * SonarQube server
   * Nexus repository

---

## 🔹 Step 4: SonarQube Setup

1. Install SonarQube on EC2.
2. Create project & token.
3. Configure **Quality Gate**.
4. Integrate SonarQube with Jenkins.

---

## 🔹 Step 5: Nexus Repository Setup

1. Install Nexus Repository Manager.
2. Create:

   * Maven hosted repository
   * Docker hosted repository
3. Configure Jenkins to publish artifacts.

---

## 🔹 Step 6: CI/CD Pipeline (Jenkins Declarative Pipeline)

Pipeline stages include:

1. GitHub Source Code Checkout
2. Maven Build & Unit Tests
3. **Trivy File System Scan**
4. **SonarQube Code Analysis**
5. Quality Gate Validation
6. Publish Artifact to Nexus
7. Docker Image Build & Tag
8. **Trivy Docker Image Scan**
9. Push Image to Docker Hub
10. Kubernetes Deployment
11. Deployment Verification
12. Email Notifications with reports

---

## 🔹 Step 7: Kubernetes Deployment

1. Create:

   * Deployment YAML
   * Service YAML
2. Apply manifests:

   ```bash
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   ```
3. Verify:

   ```bash
   kubectl get pods
   kubectl get svc
   ```

---

## 📊 Step 8: Monitoring & Observability

### System Monitoring

* Install **Node Exporter** on all EC2 instances.

### Website Monitoring

* Configure **Blackbox Exporter** for HTTP/HTTPS checks.

### Metrics & Visualization

1. Install Prometheus.
2. Configure scrape targets.
3. Install Grafana.
4. Import:

   * Node Exporter dashboard
   * Blackbox Exporter dashboard

---

## ✅ Key Skills Demonstrated

* AWS EC2 & Security Groups
* Jenkins CI/CD Automation
* Kubernetes Orchestration
* SonarQube & Nexus
* Docker & Trivy Security Scanning
* Prometheus, Grafana & Blackbox Monitoring
* **MobaXterm for secure SSH & remote management**

---

## 🎯 Conclusion

This project showcases a **real-world DevOps pipeline** with strong focus on **automation, security, scalability, and observability**, closely aligned with modern industry practices.
