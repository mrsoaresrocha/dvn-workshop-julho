# 🚀 AWS DevOps Platform with Terraform, EKS and GitOps

Provisionamento completo de uma plataforma DevOps na AWS utilizando Terraform, Kubernetes (EKS), Docker, GitHub Actions e ArgoCD seguindo boas práticas de Infrastructure as Code (IaC) e GitOps.

---

## 📖 Sobre o projeto

Este projeto foi desenvolvido como laboratório prático para consolidar conhecimentos em Cloud Infrastructure, DevOps e Kubernetes.

O objetivo foi construir uma plataforma automatizada capaz de:

- Provisionar infraestrutura AWS
- Criar VPC e Subnets
- Criar Cluster Kubernetes EKS
- Publicar imagens Docker no ECR
- Automatizar Deploys com GitHub Actions
- Realizar Deploy Contínuo utilizando ArgoCD
- Aplicar boas práticas de segurança

---

## 🏗 Arquitetura

(Imagem)

ou

(Mermaid)

graph TD

GitHub --> GitHub Actions

GitHub Actions --> Terraform

Terraform --> AWS

AWS --> EKS

Docker --> ECR

ArgoCD --> Kubernetes

---

## ☁ Serviços AWS utilizados

- VPC
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- IAM
- DynamoDB
- S3
- ECR
- EKS

---

## 🛠 Tecnologias

Terraform

AWS

Docker

Kubernetes

GitHub Actions

ArgoCD

Kustomize

Git

Linux

Bash

---

## 📂 Estrutura do projeto

terraform/

modules/

vpc/

eks/

backend/

docker/

kubernetes/

argocd/

github-actions/

docs/

README.md

---

## 🔄 Fluxo do Deploy

1. Desenvolvedor realiza commit

↓

2. GitHub Actions inicia Pipeline

↓

3. Terraform valida código

↓

4. Terraform Plan

↓

5. Terraform Apply

↓

6. Docker Build

↓

7. Push ECR

↓

8. ArgoCD sincroniza

↓

9. Kubernetes atualiza aplicação

---

## 🔐 Segurança implementada

- Backend remoto S3
- State Lock DynamoDB
- IAM Least Privilege
- Containers Non-Root
- Health Checks
- Liveness Probe
- Readiness Probe
- Resource Limits
- OIDC GitHub → AWS

---

## 💲 Estimativa de custos

Serviço          Estimativa

VPC              Free

S3               baixo

DynamoDB         baixo

ECR              baixo

EKS              maior custo

---

## 📸 Screenshots

Terraform Apply

AWS Console

EKS

Pods

ArgoCD

GitHub Actions

---

## 🚀 Como executar

git clone ...

terraform init

terraform plan

terraform apply

docker build

docker push

kubectl apply

---

## 📈 Melhorias futuras

Helm

Prometheus

Grafana

Loki

Ansible

Crossplane

Cluster Autoscaler

---

# 🤖 AI Assisted DevOps

Neste laboratório foram exploradas técnicas de utilização de Agentes de IA para auxiliar no provisionamento de infraestrutura, geração de código Terraform e automação de tarefas DevOps.

A IA foi utilizada como aceleradora de produtividade, mantendo validação manual das decisões arquiteturais e boas práticas de segurança.

---

# 📚 Lições aprendidas

Durante o desenvolvimento deste laboratório pude consolidar conhecimentos sobre:

- Organização de módulos Terraform
- Remote State
- Locking de State
- Arquitetura de Redes AWS
- Construção de Dockerfiles otimizados
- Pipeline CI/CD
- Deploy GitOps
- Integração GitHub Actions + AWS

- ---

## 👨‍💻 Autor

Marcelo Rocha

LinkedIn

GitHub
