# Day 81 — Introduction to Amazon EKS with Terraform

## 📌 Overview

On Day 81 of the **#90DaysOfDevOps challenge**, I explored Amazon Elastic Kubernetes Service (EKS) and learned how to provision a managed Kubernetes cluster on AWS using Terraform.

Until now, I had been running Kubernetes locally using Kind. While Kind is excellent for development and learning, production workloads require a more scalable and reliable Kubernetes environment.

Amazon EKS provides a managed Kubernetes control plane, integration with AWS services, managed node groups, IAM-based authentication, and persistent storage through Amazon EBS.

For this task, I explored the existing Terraform configuration of the **AI-BankApp** project and used it to understand how production-grade EKS infrastructure is designed.

**Reference Project:**  
[TrainWithShubham/AI-BankApp-DevOps](https://github.com/TrainWithShubham/AI-BankApp-DevOps/tree/feat/gitops)

**Branch:** `feat/gitops`

---

## 🎯 Objectives

- Understand Amazon EKS architecture and its components.
- Learn the difference between managed and self-managed Kubernetes.
- Explore the AI-BankApp Terraform configuration.
- Understand VPC, subnets, IAM, node groups, and EKS add-ons.
- Provision an EKS cluster using Terraform.
- Connect to the cluster using kubectl.
- Understand application deployment on EKS.
- Analyze AWS infrastructure costs and cleanup strategies.

---

## 1. Understanding Amazon EKS Architecture

### What is Amazon EKS?

Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service provided by AWS that makes it easier to run Kubernetes applications without manually managing the Kubernetes control plane.

### What Does Managed Kubernetes Mean?

In a traditional Kubernetes setup, we are responsible for managing the control plane, worker nodes, upgrades, networking, and other components.

With Amazon EKS:

- AWS manages the Kubernetes control plane.
- AWS handles control plane availability, patching, and upgrades.
- We manage worker nodes, applications, and cluster configurations.
- AWS provides integration with services such as IAM, EC2, VPC, and EBS.

### Main Components of EKS

| Component | Description |
|---|---|
| EKS Control Plane | Manages the Kubernetes API server, etcd, scheduler, and controller manager. |
| Node Groups | EC2 instances that run application workloads. |
| Managed Node Groups | AWS manages node provisioning, updates, and scaling operations. |
| Self-Managed Nodes | Users manage EC2 instances and their lifecycle. |
| Fargate Profiles | Run Kubernetes pods without managing EC2 worker nodes. |
| VPC | Provides networking isolation for the EKS cluster. |
| IAM Integration | Provides authentication, authorization, and workload permissions. |

### EKS Add-ons

The AI-BankApp Terraform configuration uses the following add-ons:

| Add-on | Purpose |
|---|---|
| CoreDNS | Provides DNS resolution inside the Kubernetes cluster. |
| kube-proxy | Handles network routing for Kubernetes Services. |
| AWS VPC CNI | Assigns VPC IP addresses to Kubernetes pods. |
| EKS Pod Identity Agent | Enables IAM roles for Kubernetes workloads. |
| AWS EBS CSI Driver | Allows Kubernetes applications to use EBS persistent volumes. |
| Metrics Server | Collects resource metrics for `kubectl top` and HPA. |

---

## 2. EKS Architecture Diagram

The following diagram represents the high-level architecture of an Amazon EKS cluster.

```text
                  AWS CLOUD
                      |
                Amazon VPC
                      |
        +-------------+-------------+
        |             |             |
     Public        Private        Intra
     Subnets       Subnets        Subnets
        |             |             |
   Load Balancer   EC2 Nodes     EKS Control
        |             |           Plane ENIs
        |       Managed Node
        |          Group
        |             |
        |       +-----+------+
        |       |            |
        |     Node 1       Node 2
        |       |            |
        |    Kubernetes   Kubernetes
        |       Pods         Pods
        |       |
        |    EBS Storage
        |
     Application Access
```

**Architecture explanation:**

1. VPC provides the networking foundation.
2. Public, private, and intra subnets distribute infrastructure across Availability Zones.
3. The EKS control plane manages the Kubernetes cluster.
4. Managed node groups provide EC2 instances for application workloads.
5. Kubernetes pods run inside worker nodes.
6. EBS volumes provide persistent storage for stateful applications.
7. IAM integration provides secure access to AWS resources.

---

## 3. Exploring the AI-BankApp Terraform Configuration

First, clone the project and switch to the required branch.

```bash
git clone -b feat/gitops https://github.com/TrainWithShubham/AI-BankApp-DevOps.git

cd AI-BankApp-DevOps/terraform

ls
```

### Terraform Directory Structure

```text
terraform/
│
├── argocd.tf
├── eks.tf
├── outputs.tf
├── provider.tf
├── terraform.tfvars
├── variables.tf
└── vpc.tf
```

### Understanding Each Terraform File

| File | Responsibility |
|---|---|
| `provider.tf` | Configures AWS and Helm providers and local values. |
| `variables.tf` | Defines input variables for infrastructure. |
| `terraform.tfvars` | Provides default configuration values. |
| `vpc.tf` | Creates VPC, subnets, NAT Gateway, and networking resources. |
| `eks.tf` | Provisions the EKS cluster, node groups, IAM, and add-ons. |
| `argocd.tf` | Installs ArgoCD using the Helm provider. |
| `outputs.tf` | Displays cluster information and useful commands. |

### Default Terraform Variables

The configuration uses the following default values:

| Variable | Value |
|---|---|
| AWS Region | `us-west-2` |
| Cluster Name | `bankapp-eks` |
| Kubernetes Version | `1.35` |
| Node Instance Type | `t3.medium` |
| Desired Node Count | `3` |
| Maximum Node Count | `5` |

### VPC Configuration

The `vpc.tf` file uses the official Terraform AWS VPC module.

It provisions:

- One VPC.
- Three public subnets.
- Three private subnets.
- Three intra subnets.
- Internet Gateway.
- NAT Gateway.
- Kubernetes subnet tags.

**Subnet configuration:**

| Subnet Type | CIDR Range | Purpose |
|---|---|---|
| Public | `10.0.1.0/24` – `10.0.3.0/24` | Load balancers and public resources. |
| Private | `10.0.4.0/24` – `10.0.6.0/24` | Worker nodes and workloads. |
| Intra | `10.0.7.0/24` – `10.0.9.0/24` | Isolated internal networking. |

The infrastructure is distributed across three Availability Zones to improve availability.

### EKS Configuration

The `eks.tf` file uses the Terraform AWS EKS module.

Important configurations include:

- EKS managed control plane.
- Managed node group.
- Amazon Linux 2023 worker node AMI.
- Three `t3.medium` EC2 instances.
- Autoscaling configuration (minimum 3 and maximum 5 nodes).
- Six EKS add-ons.
- IAM roles and policies.
- IRSA configuration for the EBS CSI driver.
- Public and private Kubernetes API endpoint access.

### ArgoCD Configuration

The `argocd.tf` file installs ArgoCD using a Helm chart.

ArgoCD is exposed through a Kubernetes LoadBalancer service.

It will be used in upcoming days to implement GitOps-based continuous deployment.

---

## 4. Provisioning the EKS Cluster

### Prerequisites

The following tools are required:

- AWS CLI v2
- Terraform
- kubectl
- Helm
- AWS account with appropriate IAM permissions

Check the installed versions:

```bash
terraform --version
aws --version
kubectl version --client
helm version
```

### Configure AWS Credentials

```bash
aws configure
```

Provide:

```text
AWS Access Key ID
AWS Secret Access Key
Default Region: us-west-2
Default Output Format: json
```

Verify AWS authentication:

```bash
aws sts get-caller-identity
```

### Initialize Terraform

```bash
cd terraform

terraform init
```

This downloads the required Terraform providers and initializes the working directory.

### Review the Execution Plan

```bash
terraform plan
```

Before applying, carefully review the resources Terraform intends to create.

Expected infrastructure includes:

- VPC with nine subnets.
- Internet Gateway and NAT Gateway.
- EKS cluster and managed node group.
- IAM roles and policies.
- Six EKS add-ons.
- ArgoCD Helm release.

### Apply Terraform Configuration

```bash
terraform apply
```

Confirm the operation when prompted.

**Note:** EKS provisioning can take approximately 15–20 minutes or longer depending on AWS resource creation.

After successful provisioning, check the outputs:

```bash
terraform output
```

---

## 5. Connecting to the EKS Cluster

After the cluster is created, configure kubectl to communicate with EKS.

```bash
aws eks update-kubeconfig --name bankapp-eks --region us-west-2
```

### Verify Cluster Connection

Check the current Kubernetes context:

```bash
kubectl config current-context
```

Check cluster information:

```bash
kubectl cluster-info
```

List worker nodes:

```bash
kubectl get nodes -o wide
```

Expected result:

Three worker nodes with `Ready` status and the `t3.medium` instance type, distributed across three Availability Zones.

### Explore Kubernetes System Pods

```bash
kubectl get pods -n kube-system
```

Check installed DaemonSets:

```bash
kubectl get daemonsets -n kube-system
```

Check the EBS CSI driver:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
```

Check node metrics:

```bash
kubectl top nodes
```

The Metrics Server enables resource monitoring and supports Horizontal Pod Autoscaling.

---

## 6. Verify ArgoCD Installation

Check ArgoCD pods:

```bash
kubectl get pods -n argocd
```

Check ArgoCD services:

```bash
kubectl get svc -n argocd
```

Retrieve the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Retrieve the LoadBalancer hostname:

```bash
kubectl get svc -n argocd argocd-server -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Open the LoadBalancer hostname in your browser.

**Default login credentials:**

```text
Username: admin
Password: Retrieved from Kubernetes Secret
```

ArgoCD will be used for GitOps deployment in upcoming days.

---

## 7. Deploying AI-BankApp Manually

Before implementing GitOps, the application can be deployed manually to validate the EKS environment.

Navigate to the repository root:

```bash
cd ..
```

Apply the Kubernetes manifests in the following order:

```bash
kubectl apply -f k8s/namespace.yml

kubectl apply -f k8s/pv.yml
kubectl apply -f k8s/pvc.yml

kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secrets.yml

kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/service.yml

kubectl apply -f k8s/ollama-deployment.yml
kubectl apply -f k8s/bankapp-deployment.yml

kubectl apply -f k8s/hpa.yml
```

### Monitor Application Pods

```bash
kubectl get pods -n bankapp -w
```

Expected startup sequence:

1. MySQL starts and becomes healthy.
2. Ollama starts and downloads the TinyLlama model.
3. BankApp init containers wait for application dependencies.
4. BankApp starts after its dependencies become available.

### Verify Persistent Storage

```bash
kubectl get pvc -n bankapp

kubectl get pv
```

The PersistentVolumeClaims should become `Bound` after successful EBS volume provisioning.

The expected storage sizes are:

- MySQL: 5Gi
- Ollama: 10Gi

### Access the Application

Use port forwarding:

```bash
kubectl port-forward svc/bankapp-service -n bankapp 8080:8080
```

Open the following URL:

```text
http://localhost:8080
```

The AI-BankApp login page should be accessible.

Register an account, log in, and test the AI chatbot.

### Verify Horizontal Pod Autoscaling

```bash
kubectl get hpa -n bankapp
```

The HPA uses resource metrics to scale application replicas based on configured utilization targets.

---

## 8. Understanding EKS Infrastructure Costs

Amazon EKS is not completely free. Running a production-style Kubernetes environment involves multiple AWS resources.

### Estimated Infrastructure Costs

The following are approximate costs from the challenge instructions, not live AWS pricing.

| Component | Estimated Cost |
|---|---:|
| EKS Control Plane | $0.10/hour (~$73/month) |
| 3 × t3.medium EC2 Nodes | ~$91/month |
| NAT Gateway | ~$33/month |
| EBS Volumes (15Gi) | ~$1.50/month |
| LoadBalancer | ~$18/month |
| **Estimated Total** | **~$220/month** |

Actual costs depend on AWS region, usage duration, data transfer, storage type, and other pricing factors.

### Why Is NAT Gateway Expensive?

A NAT Gateway allows resources in private subnets to access the internet without exposing them directly to inbound internet traffic.

For example, EKS worker nodes may need internet access to:

- Download container images.
- Access external repositories.
- Download application dependencies.
- Communicate with external APIs.

NAT Gateway costs can be surprisingly high because AWS charges for:

1. NAT Gateway running hours.
2. Data processed through the NAT Gateway.
3. Additional network data transfer where applicable.

Even when application workloads are idle, the hourly NAT Gateway charge continues.

**Important:** Always monitor NAT Gateway usage during learning environments because it can become a significant part of the total AWS bill.

---

## 9. Cleanup Strategy

Never leave expensive AWS infrastructure running when it is not needed.

### Delete BankApp Workloads

The challenge requires keeping the EKS cluster for Days 82–83, so remove application resources without destroying the cluster.

```bash
kubectl delete -f k8s/hpa.yml

kubectl delete -f k8s/bankapp-deployment.yml
kubectl delete -f k8s/ollama-deployment.yml
kubectl delete -f k8s/mysql-deployment.yml

kubectl delete -f k8s/service.yml
kubectl delete -f k8s/secrets.yml
kubectl delete -f k8s/configmap.yml

kubectl delete -f k8s/pvc.yml
kubectl delete -f k8s/pv.yml

kubectl delete -f k8s/namespace.yml
```

Verify the cleanup:

```bash
kubectl get all -n bankapp
kubectl get pvc -n bankapp
```

### Destroy All Infrastructure

When the EKS environment is no longer required, navigate to the Terraform directory:

```bash
cd terraform
```

Destroy the infrastructure:

```bash
terraform destroy
```

Confirm the operation when prompted.

**Important:** Terraform destroy removes the infrastructure managed by the configuration. Verify that important data and persistent volumes are backed up before destroying the environment.

---

## 10. Key Learnings

After completing Day 81, I learned:

- Amazon EKS provides a managed Kubernetes control plane.
- AWS manages control plane availability, while we manage application workloads and worker nodes.
- Terraform makes infrastructure provisioning repeatable and manageable.
- VPC and subnet design are important for production Kubernetes networking.
- Managed Node Groups simplify worker node management.
- IAM integration provides secure access to AWS resources.
- EBS CSI Driver enables persistent storage for stateful workloads.
- Metrics Server enables resource monitoring and HPA functionality.
- ArgoCD provides a foundation for GitOps-based deployment.
- Cloud infrastructure costs must be considered when designing and managing Kubernetes environments.

---

## 11. Day 81 Summary

| Task | Description |
|---|---|
| Task 1 | Studied Amazon EKS architecture. |
| Task 2 | Explored AI-BankApp Terraform configuration. |
| Task 3 | Provisioned EKS infrastructure using Terraform. |
| Task 4 | Connected kubectl to the EKS cluster. |
| Task 5 | Deployed AI-BankApp manually. |
| Task 6 | Studied AWS infrastructure costs and cleanup. |

### Conclusion

Day 81 was an important step in moving from local Kubernetes development with Kind to managed Kubernetes infrastructure on AWS.

I explored how Terraform can provision an EKS cluster with VPC networking, managed node groups, IAM integration, EBS storage, and ArgoCD.

This provides the infrastructure foundation for the upcoming GitOps and Kubernetes deployment tasks.

**Next:** Day 82 — Exploring Advanced EKS Configuration and Kubernetes Infrastructure.

---

**Challenge:** #90DaysOfDevOps  
**Mentorship:** Shubham Londhe | TrainWithShubham  
**Project:** AI-BankApp-DevOps  
**Technologies:** AWS EKS | Terraform | Kubernetes | Docker | Helm | ArgoCD | IAM | VPC | EBS