# 05 — Infraestrutura e deploy

## Evolução da infraestrutura

| Momento (2026) | Banco | Runtime do BFF | Tempo real |
|---|---|---|---|
| Fevereiro a março | Postgres no Supabase (desenvolvimento) | Plano inicial em ECS Fargate, com guia de deploy e workflow próprios | Sem WebSocket |
| Início de abril | Aurora PostgreSQL Serverless v2 | EKS com Kustomize (base + overlays dev, staging, prod) | Socket.IO com adapter Redis |
| Abril, implantação na AWS (ambiente de testes) | Mesmo desenho | Esteira e overrides de Kubernetes no padrão do time de plataforma da empresa | Redis gerenciado com TLS |

Motivos registrados para a migração de abril: banco dentro da VPC e sem dependência de terceiros, integração nativa
com o cluster, autoscale por HPA e **padronização com o modelo de operação do time de plataforma**. A passagem foi
formalizada num pedido de infraestrutura com a arquitetura, a lista de recursos, os operadores necessários no
cluster (AWS Load Balancer Controller e External Secrets Operator) e as especificações do contêiner, tudo construído
e testado pelo Bruno antes da implantação.

> [!NOTE]
> A Arena foi implantada e testada na AWS em ambiente de testes e não foi lançada, por decisão estratégica da empresa.
> Neste documento, "produção" aparece só como nome do overlay do Kustomize e do fluxo de deploy correspondente, que
> rodaram nesse ambiente de testes.

## Ambiente local

Docker Compose com quatro serviços numa rede própria, todos com limites de CPU e memória:

| Serviço | Papel |
|---|---|
| Frontend (nginx) | Serve as páginas e faz proxy de `/api` e `/auth` para o BFF, imitando o roteamento do CloudFront |
| Backend | O mesmo código que roda na AWS, com hot reload; só o ambiente muda |
| Redis | Adapter do Socket.IO |
| n8n | Onde os fluxos de IA são construídos e testados |

O banco de desenvolvimento é externo (Postgres remoto apontado por variável). `init.sql` e `seed.sql` criam o schema
e os dados de teste.

## Arquitetura na AWS (ambiente de testes)

| Camada | Configuração |
|---|---|
| DNS e certificado | Registro alias para a distribuição; certificado ACM com validação por DNS |
| CDN | CloudFront com duas origens: S3 (padrão, páginas estáticas) e ALB (`/api/*`, `/auth/*` e, no desenho final, `/socket.io/*`). Comportamentos da API só em HTTPS, HTTP/2, objeto raiz `index.html` |
| Estático | Bucket S3 privado, *Block Public Access* total, leitura só pelo CloudFront via OAC (política de bucket condicionada à distribuição) |
| Balanceador | ALB criado pelo AWS Load Balancer Controller a partir do Ingress: internet-facing, só HTTPS na 443, política TLS 1.3/1.2, target type `ip`, health check em `/health` (30 s de intervalo, 5 s de timeout, 2 sucessos e 3 falhas) |
| Cluster | EKS; o pedido de infraestrutura especificou node group multi-AZ com no mínimo 2 nós; namespace dedicado |
| Banco | Aurora PostgreSQL 16 Serverless v2, 0,5 a 4 ACU, em VPC privada, backup contínuo com retenção de 7 dias |
| Cache | ElastiCache Redis para o adapter do Socket.IO |
| Segredos | Secrets Manager com as chaves do BFF (conexão do banco, segredo do JWT, Redis, OAuth, configuração do n8n), sincronizadas para o cluster pelo External Secrets Operator a cada 1 h |
| Identidade dos pods | IRSA: a ServiceAccount do BFF assume uma role com acesso ao segredo e ao ECR, sem chave estática |

Topologia de implantação na AWS:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    usr(["Estudantes e professores"])
    dns["DNS: alias + certificado ACM"]
    cf["CloudFront: duas origens"]
    s3[("S3 privado via OAC: páginas estáticas")]
    alb["ALB do Load Balancer Controller: só HTTPS"]
    subgraph k_eks["EKS: namespace dedicado, node group multi-AZ   "]
        svc["Service ClusterIP :3000"]
        subgraph k_dep["Deployment do BFF: 1 a 5 réplicas   "]
            init["initContainer: migrations"]
            pod["Pods não-root, filesystem só leitura"]
        end
        hpa["HPA: CPU 70% e memória 80%"]
        eso["External Secrets: sincroniza a cada 1 h"]
        sa["ServiceAccount com IRSA"]
    end
    aur[("Aurora PostgreSQL 16 Serverless v2, 0,5 a 4 ACU")]
    red[("ElastiCache Redis com TLS")]
    sm["Secrets Manager"]
    ecr[("ECR")]
    n8n["n8n: fluxos de IA"]

    usr --> dns --> cf
    cf -->|"padrão"| s3
    cf -->|"/api, /auth, /socket.io"| alb --> svc --> pod
    init --> aur
    pod --> aur
    pod --> red
    hpa -.-> k_dep
    sa -.->|"IRSA"| sm
    sm --> eso -->|"Secret"| pod
    ecr --> pod
    pod <-->|"webhook e callback"| n8n

    class usr canal
    class dns,cf,alb,svc,ecr infra
    class s3,aur,red dados
    class init app
    class pod destaque
    class hpa obs
    class eso,sa,sm seg
    class n8n ia
    style k_eks fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style k_dep fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Manifestos Kubernetes (Kustomize)

| Recurso | Configuração |
|---|---|
| Deployment | Rolling update com `maxSurge: 1` e `maxUnavailable: 0`; `terminationGracePeriodSeconds: 30`; initContainer de migrations |
| Probes | Startup (até 60 s para subir), readiness e liveness em `/health` |
| Segurança do pod | `runAsNonRoot`, UID fixo, `readOnlyRootFilesystem` com `emptyDir` para temporários, `allowPrivilegeEscalation: false`, todas as capabilities removidas, seccomp `RuntimeDefault` |
| Recursos e HPA | Base de 250m de CPU e 512 Mi de memória (limite de 500m e 1 Gi); HPA por CPU (70%) e memória (80%) |
| Overlays | Dev: 1 réplica fixa e recursos menores. Staging: 1 a 2 réplicas. Prod (overlay mais robusto, usado no ambiente de testes da AWS): 1 a 5 réplicas |
| Service | ClusterIP na porta 3000 |
| ConfigMap | Ambiente e variáveis não sensíveis por overlay |
| ExternalSecret | Referência ao segredo no Secrets Manager por `ClusterSecretStore` |

## Imagem do BFF

- Node Alpine com versão pinada, usuário não-root e `HEALTHCHECK`.
- `.dockerignore` impede que `.env` e artefatos locais entrem na imagem.
- A imagem final contém só o backend; o frontend vai para o S3.

## CI/CD

### Desenho original do projeto

Um workflow com dois jobs: build e push da imagem do BFF no ECR, atualização da imagem no Kustomize, `apply` no EKS e
espera do rollout; e, em paralelo, upload do frontend para o S3 e invalidação do CloudFront.

### Pipeline padronizado na entrega

Na implantação no ambiente da empresa, engenheiros do time de plataforma executaram a esteira padrão de CI/CD no lugar
do workflow próprio, sobre a configuração construída e testada pelo Bruno:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    PR["Pull request"] --> T["Testes do BFF + build da imagem sem push"]
    M["Merge"] --> B["Build e push no ECR (com política de ciclo de vida)"]
    B --> G["Bot grava a revisão da imagem no override do ambiente, no próprio repositório"]
    G --> K["Deploy no cluster a partir do override"]
    M --> F["Upload do frontend: assets com cache longo, HTML com cache curto"]
    F --> I["Invalidação do CloudFront"]

    class PR canal
    class T seg
    class M destaque
    class B,G,K,I infra
    class F app
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Fluxos separados para staging e para o overlay de produção. O histórico do repositório registra os primeiros deploys
na AWS em abril de 2026, no ambiente de testes onde o produto foi testado.

### Ajustes feitos na implantação

Os engenheiros do time de plataforma adaptaram o BFF ao ambiente gerenciado: conexão TLS com o Redis gerenciado, configuração de
SSL derivada da string de conexão do banco, verificação de conexão no startup com log no pod, logs estruturados e
migrations convertidas para SQL puro. Do lado do projeto, a imagem passou a conter só o backend e o health
check e o CORS foram ajustados para o domínio do ambiente na AWS.

## Eficiência de custo

O custo ficou **bem abaixo da média de mercado para uma ferramenta desse tipo**, com estas escolhas:

| Técnica | Efeito |
|---|---|
| Aurora Serverless v2 de 0,5 a 4 ACU | O banco cresce e encolhe com a carga, sem instância dimensionada para o pico |
| Frontend estático no S3 (cerca de 5 GB de assets) atrás do CloudFront | Páginas servidas pela borda, sem pod nem servidor dedicado a elas |
| HPA de 1 a 5 réplicas com requisições modestas por pod | Uma réplica fora de pico; as demais só sob carga |
| IA assíncrona no n8n | Nenhum pod fica preso esperando o modelo |
| Indexação do banco ENEM numa única execução, com o modelo de embeddings menor | Custo de preparação pontual, sem reprocessamento |
| Primeira fase só com questões de texto | Adia o custo de descrever imagens até haver demanda |
