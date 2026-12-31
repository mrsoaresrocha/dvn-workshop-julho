# AWS DevOps Platform | Terraform, EKS & GitOps

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?style=flat-square&logo=terraform)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?style=flat-square&logo=kubernetes)
![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?style=flat-square&logo=argo)

Laboratório prático de infraestrutura cloud e entrega contínua baseado no workshop DevOps na Nuvem. Este repositório é um fork do [projeto original de Kenerry Serain](https://github.com/kenerry-serain/dvn-workshop-julho), utilizado para aprendizado e consolidação de conhecimentos em AWS, IaC, segurança de redes cloud, CI/CD e GitOps.

## Visão da arquitetura

```mermaid
flowchart LR
    TF[Terraform] --> S3[S3 remote state]
    TF --> VPC[VPC / subnets]
    VPC --> EKS[Amazon EKS]
    TF --> IAM[IAM / OIDC]
    G[GitHub Actions] --> IAM
    G --> ECR[Amazon ECR]
    ECR --> EKS
    Repo[Manifestos Kubernetes] --> Argo[Argo CD]
    Argo --> EKS
```

## Organização do repositório

| Diretório | Responsabilidade |
| --- | --- |
| [00-remote-backend-stack](dvn-workshop-terraform/00-remote-backend-stack) | Backend remoto em S3, versionamento e proteção do state. |
| [01-networking-stack](dvn-workshop-terraform/01-networking-stack) | VPC, subnets públicas/privadas, internet gateway, NAT e route tables. |
| [02-eks-cluster-stack](dvn-workshop-terraform/02-eks-cluster-stack) | Cluster EKS, node groups, IAM, logging e ECR. |
| [03-cicd-oidc-stack](dvn-workshop-terraform/03-cicd-oidc-stack) | Integração GitHub Actions com AWS via OIDC. |
| [04-argocd-stack](dvn-workshop-terraform/04-argocd-stack) | Instalação e configuração declarativa do Argo CD. |
| [dvn-workshop-apps](dvn-workshop-apps) | Frontend Next.js e backend .NET, com Dockerfiles. |
| [dvn-workshop-kubernetes](dvn-workshop-kubernetes) | Manifestos e Kustomize para aplicações; Deployments, Services e PDBs. |
| [Workflows](.github/workflows) | Pipelines de frontend e backend. |

## Decisões de arquitetura

Documentação técnica em [docs/](docs), com ADRs para:

- [Rede VPC](docs/ADR-0001-arquitetura-de-rede-vpc.md)
- [Backend remoto S3 e locking nativo](docs/ADR-0002-backend-remoto-terraform-s3.md)
- [Cluster EKS](docs/ADR-0003-cluster-eks-stack-02.md)
- [OIDC GitHub Actions + AWS](docs/ADR-0004-oidc-github-actions-aws.md)
- [Argo CD / GitOps](docs/ADR-0005-argocd-gitops-eks.md)
- [Filtros de paths nos pipelines](docs/ADR-0006-github-actions-ci-path-filters.md)

## Como estudar e validar

```bash
git clone https://github.com/mrsoaresrocha/dvn-workshop-julho.git
cd dvn-workshop-julho/dvn-workshop-terraform
terraform fmt -check -recursive
```

Para analisar cada stack, revise os arquivos `versions.tf`, `variables.tf`, dependências de state e permissões. Em uma cópia local isolada, inicialize e valide a configuração da stack com `terraform init -backend=false` e `terraform validate`. Antes de qualquer provisionamento, adapte os valores ao ambiente de laboratório e revise cuidadosamente o plano.

**Atenção:** EKS, NAT Gateway e outros recursos podem gerar cobranças mesmo ociosos. Não execute `terraform apply` sem revisar custos e permissões. Planeje a remoção dos recursos na ordem inversa das dependências.

## Segurança e boas práticas

- OIDC para evitar chaves AWS de longa duração em pipelines.
- Separação da infraestrutura em stacks menores.
- Revisão de IAM, limites de recursos, probes e configurações de rede.
- Não publicar credenciais, arquivos de state ou planos Terraform com dados sensíveis.

## Aprendizados e evolução

O laboratório reúne tópicos de arquitetura de redes AWS, state remoto, containers, Kubernetes, GitOps, IaC e integração CI/CD. Próximas áreas de estudo: Prometheus, Grafana, Loki, Helm e automação de redes.

O código e os ADRs ilustram a arquitetura do workshop; não são evidência de um ambiente de produção próprio nem de infraestrutura ativa atualmente.

[Portfólio de Marcelo Rocha](https://github.com/mrsoaresrocha)
