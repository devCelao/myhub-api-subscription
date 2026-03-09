# MyHub — API Subscription

API de gerenciamento de assinaturas, planos e controle de acesso a recursos.

## Estrutura

```
SubscriptionAPI/           → Controllers e configuração da API
SubscriptionApplication/   → Serviços e lógica de aplicação
SubscriptionDomain/        → Entidades e DTOs
SubscriptionInfrastructure/ → Repositórios e contexto de dados
```

## Desenvolvimento Local

Requisitos: Docker, Docker Compose e .NET 9.0

### Rodar com Docker Compose

```bash
# 1. Configurar variáveis de ambiente
cp .env.example .env

# 2. Subir o container
docker compose up -d --build
```

A API fica disponível em `http://api-subscription.localhost` (via Traefik).

### Rodar com dotnet CLI

```bash
cd SubscriptionAPI
dotnet run
```

A API fica disponível em `http://localhost:8080`.

## Deploy

O deploy é feito via GitHub Actions. Para publicar uma nova versão no Docker Hub:

1. Criar uma tag no repositório (ex: `v1.2.0`)
2. Ir em **Actions → Build & Push Docker Image**
3. Executar manualmente informando a tag criada

A imagem é publicada como `<dockerhub-username>/api-subscription:<tag>`.
