GitOps-Based Deployment on AWS EKS using Terraform & ArgoCD

This project demonstrates an end-to-end GitOps workflow where infrastructure and application deployments are fully automated using Terraform and ArgoCD.

Developer → GitHub → ArgoCD → Kubernetes (EKS)
                 ↑
             Terraform (Infra)
             ⚙️ Tech Stack
Terraform (Infrastructure as Code)
AWS EKS (Kubernetes)
ArgoCD (GitOps CD Tool)
Docker
GitHub
🔧 Infrastructure Setup
Created VPC with public & private subnets
Provisioned EKS cluster using Terraform
Configured node groups
🚀 Application Deployment
Kubernetes manifests stored in GitHub
ArgoCD continuously monitors repo
Auto-sync enabled for deployments
🔄 GitOps Workflow
Developer pushes changes to GitHub
ArgoCD detects changes
Automatically syncs with Kubernetes cluster
Application gets deployed/updated

Project Structure
terraform/
argocd/
app/
▶️ How to Run
terraform init
terraform apply

aws eks update-kubeconfig --name <cluster-name>

kubectl apply -f argocd-install.yaml



MOHAMMAD AFRID
DevOps Engineer
