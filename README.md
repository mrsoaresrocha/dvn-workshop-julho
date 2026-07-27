# DVN Workshop Julho

Este repositório reúne um projeto de exemplo com uma aplicação full stack composta por um backend em ASP.NET Core e um frontend em Next.js, além de toda a infraestrutura e automação de deployment em Terraform, Kubernetes e GitOps.

## Visão geral

O objetivo deste workshop é demonstrar um fluxo completo de desenvolvimento e entrega, incluindo:

- aplicação web frontend e API backend;
- containerização das aplicações;
- deployment em Kubernetes;
- provisionamento de infraestrutura com Terraform;
- GitOps com ArgoCD;
- documentação arquitetural via ADRs.

## Estrutura do repositório

- [dvn-workshop-apps](dvn-workshop-apps) — aplicações backend e frontend
- [dvn-workshop-kubernetes](dvn-workshop-kubernetes) — manifests Kubernetes
- [dvn-workshop-terraform](dvn-workshop-terraform) — stacks Terraform para AWS
- [docs](docs) — Arquiteture Decision Records (ADRs)

## Componentes principais

### Backend

Localizado em [dvn-workshop-apps/backend/YoutubeLiveApp](dvn-workshop-apps/backend/YoutubeLiveApp), o backend é uma API ASP.NET Core com endpoints básicos e health checks.

### Frontend

Localizado em [dvn-workshop-apps/frontend/youtube-live-app](dvn-workshop-apps/frontend/youtube-live-app), o frontend é uma aplicação Next.js com Tailwind CSS.

### Infraestrutura

A infraestrutura é organizada em stacks Terraform em [dvn-workshop-terraform](dvn-workshop-terraform), cobrindo:

- backend remoto do Terraform;
- rede VPC;
- cluster EKS;
- integração OIDC para GitHub Actions;
- instalação e configuração do ArgoCD.

## Executando localmente

### Backend

```bash
cd dvn-workshop-apps/backend/YoutubeLiveApp
 dotnet restore
 dotnet run
```

A API ficará disponível em http://localhost:5000 (ou conforme configuração do ambiente).

### Frontend

```bash
cd dvn-workshop-apps/frontend/youtube-live-app
npm install
npm run dev
```

O frontend ficará disponível em http://localhost:3000.

## Implantação

Os manifests Kubernetes estão em [dvn-workshop-kubernetes](dvn-workshop-kubernetes) e podem ser aplicados com:

```bash
kubectl apply -k dvn-workshop-kubernetes
```

## Documentação

As decisões arquiteturais do projeto estão registradas em [docs](docs).

## Próximo passo

Este repositório pode ser usado como base para evoluir o projeto com:

- testes automatizados;
- CI/CD mais robusto;
- observabilidade;
- ambientes separados para desenvolvimento, homologação e produção.
