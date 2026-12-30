# Atelier DevOps Semaine 4 — Kubernetes (Minikube), Helm et Terraform

Déploiement déclaratif de Nginx dans le namespace `devops-s4`, exposition `ClusterIP`, scaling, self-healing, rolling update/rollback, packaging Helm et provisionnement Terraform sous Linux.

## Reproduction rapide
1. `minikube start --driver=docker --cpus=2 --memory=4096`
2. `kubectl apply -f namespace.yaml -f k8s/`
3. `helm upgrade --install nginx-release helm/nginx-app -n devops-s4`
4. `cd terraform && terraform init && terraform plan -out=tfplan && terraform apply tfplan`