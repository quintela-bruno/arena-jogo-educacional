# 02 — Arquitetura

## Visão de contexto

Padrão **BFF (Backend for Frontend)**: um backend Node.js serve exclusivamente o frontend web, concentra regras de
negócio e acesso, e conversa com os serviços de IA por meio do n8n. O navegador nunca fala direto com a IA nem com o
orquestrador de fluxos.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    EST["Estudante ou professor (navegador)"]
    subgraph AWS["AWS   "]
        CF["CloudFront"]
        S3["S3: 7 páginas estáticas"]
        ALB["ALB via Ingress"]
        EKS["EKS: BFF Node.js + Socket.IO"]
        AUR["Aurora PostgreSQL Serverless v2"]
        RED["ElastiCache Redis"]
        SM["Secrets Manager"]
    end
    N8N["n8n: fluxos de IA"]
    LLM["OpenAI gpt-5-mini"]
    OAUTH["Google e Facebook OAuth"]
    RAG["Banco de questões ENEM com pgvector"]

    EST -->|HTTPS| CF
    CF -->|"páginas e assets"| S3
    CF -->|"/api, /auth, /socket.io"| ALB --> EKS
    EKS --> AUR
    EKS <--> RED
    EKS -->|"webhook com segredo"| N8N
    N8N -->|"callback com segredo"| EKS
    N8N --> LLM
    N8N --> RAG
    EKS --> OAUTH
    SM -.->|"External Secrets"| EKS

    class EST canal
    class CF,ALB infra
    class S3,AUR,RED,RAG dados
    class EKS destaque
    class SM,OAUTH seg
    class N8N,LLM ia
    style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph FRONT["Frontend (HTML + JS puro, sem build)   "]
        PAG["7 SPAs: dashboard, login, simulado, liga, história, match, originais ENEM"]
        RC["runtime.config: detecta mock ou live"]
        API["arena-api: troca funções mock por chamadas ao BFF"]
        CFG["frontend-config: URLs, XP exibido, timeouts, datas do ENEM"]
    end
    subgraph BFF["BFF Node.js (Express)   "]
        MW["Middlewares: helmet, CORS por allowlist, rate limit, limite de corpo, JWT, validação Joi"]
        RT["14 módulos de rotas, cerca de 90 endpoints"]
        SV1["pontuação: única fonte de cálculo de XP"]
        SV2["badges: único lugar que concede conquistas"]
        SV3["moedas: transações com bloqueio de linha"]
        SV4["socket: Socket.IO com auth no handshake e adapter Redis"]
        DB["database: pool e transações, único acesso ao banco"]
        CONF["app.config: única fonte das regras de negócio"]
    end
    PAG --> RC --> API --> MW --> RT
    RT --> SV1 & SV2 & SV3 & SV4
    SV1 --> DB
    SV2 --> DB
    SV3 --> DB
    RT --> DB
    SV1 -.-> CONF
    SV3 -.-> CONF

    class PAG canal
    class RC,API,CFG,RT,SV2,SV3,SV4,CONF app
    class MW seg
    class SV1 destaque
    class DB dados
    style FRONT fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style BFF fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Regras de camada (registradas para humanos e para o agente de IA que ajuda no desenvolvimento):

- Rotas fazem validação básica e delegam; **nenhuma rota importa o driver do banco**: todo acesso passa pelo serviço
  de banco.
- XP é calculado só no serviço de pontuação; badges são concedidos só no serviço de badges; moedas só no serviço de
  moedas.
- Valores de XP, multiplicadores e timeouts vêm só do arquivo de configuração; nada é *hardcoded* nas rotas.
- Operações lentas (IA) são *fire-and-forget*: o BFF responde ao usuário e o resultado chega por callback.

## Fluxo: criar um simulado com IA

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador
        participant U as Estudante
        participant FE as Frontend
    end
    box rgb(220,252,231) BFF
        participant B as BFF
    end
    box rgb(254,243,199) Dados
        participant DB as Aurora
    end
    box rgb(243,232,255) IA
        participant N as n8n
        participant AI as LLM
    end

    U->>FE: título, matéria, dificuldade, número de questões
    FE->>B: POST criar simulado (JWT)
    B->>DB: grava simulado como "pendente" e não publicado
    B-)N: webhook com os parâmetros (sem esperar resposta)
    B->>DB: credita XP de criação e pontos de proficiência na matéria (transação)
    B-->>FE: 201 pendente, com animação da foca enquanto a IA trabalha
    N->>N: valida campos e enriquece a configuração de dificuldade
    N->>AI: agente gera questões no estilo ENEM
    AI-->>N: enunciados, alternativas A a E, resposta correta
    N->>B: callback com as questões e o segredo compartilhado
    B->>B: compara o segredo em tempo constante
    B->>DB: só aceita simulado ainda pendente, insere questões e publica
    alt erro na geração
        N->>B: callback com status de erro
        B->>DB: marca o simulado como erro
    end
```

## Fluxo: jogar e concluir um simulado

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador
        participant U as Estudante
        participant FE as Página do simulado
    end
    box rgb(220,252,231) BFF
        participant B as BFF
        participant P as Serviço de pontuação
        participant BG as Serviço de badges
    end
    box rgb(254,243,199) Dados
        participant DB as Aurora
    end

    U->>FE: Jogar
    FE->>U: tela de aviso e contagem de 5 s
    FE->>B: iniciar tentativa (bloqueio de 48 h por simulado)
    loop cada questão
        FE->>FE: timer, e troca de aba zera a questão ativa
        FE->>B: registra evento de troca de janela, se houver
    end
    FE->>B: concluir com as respostas
    B->>P: acertos x 100 x multiplicador de dificuldade x fator de tempo
    P->>DB: lança XP no livro-razão (chave única por origem) e atualiza totais
    P->>DB: lança XP de criador para o dono do simulado
    B->>BG: verifica badges do evento
    BG->>DB: concede e cria notificação
    B-->>FE: pontuação, XP, badges novos
    B-)FE: evento de feed em tempo real (simulado concluído)
```

## Fluxo: denúncia moderada por IA

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador
        participant U as Usuário
    end
    box rgb(220,252,231) BFF
        participant B as BFF
    end
    box rgb(254,243,199) Dados
        participant DB as Aurora
    end
    box rgb(243,232,255) IA
        participant N as n8n
        participant AI as LLM
    end

    U->>B: denúncia unificada (origem, referência, motivo)
    B->>DB: grava denúncia, denunciante vem do JWT, denunciado é resolvido no servidor
    B-)N: webhook de análise
    N->>N: roteia por tipo (conteúdo, questão ou simulado)
    alt simulado
        N->>B: sempre revisão manual
    else conteúdo ou questão
        N->>AI: agente avalia contra as regras da comunidade
        AI-->>N: remover, manter ou revisar manualmente, com justificativa
        N->>B: callback com a decisão
    end
    B->>DB: remover vira soft delete com status, manter encerra, revisar entra na fila humana
```

## Tempo real

- Socket.IO no mesmo processo do BFF; a conexão só é aceita com JWT válido no handshake (algoritmo fixado).
- Adapter Redis (pub/sub) sincroniza eventos entre réplicas: uma notificação emitida no pod A chega ao usuário
  conectado no pod B.
- Eventos: notificação pessoal (curtida, comentário, novo seguidor), novidades do feed (post no Pátio, simulado
  concluído), salas por liga (desafio criado, mudança de membros) e difusão de ranking.
- Em ambiente local, se o Redis não estiver disponível, o servidor sobe sem o adapter.

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph EDGE["Borda   "]
        R53["DNS"] --> CF["CloudFront + certificado ACM"]
    end
    subgraph STATIC["Estático   "]
        S3["S3 privado, acesso só pelo CloudFront (OAC)"]
    end
    subgraph CLUSTER["EKS (namespace dedicado)   "]
        ING["Ingress: AWS Load Balancer Controller, ALB só HTTPS (política TLS 1.3/1.2), target type ip"]
        SVC["Service ClusterIP :3000"]
        subgraph DEP["Deployment do BFF   "]
            INIT["initContainer: roda migrations"]
            POD["Pods não-root, filesystem só leitura, sem capabilities"]
        end
        HPA["HPA: CPU 70% e memória 80%"]
        ESO["ExternalSecret: sincroniza a cada 1 h"]
        SA["ServiceAccount com IRSA"]
    end
    subgraph DATA["Dados   "]
        AUR["Aurora Serverless v2 0,5 a 4 ACU, VPC privada, backup 7 dias"]
        RED["ElastiCache Redis"]
    end
    SM["Secrets Manager"]

    CF -->|"/*"| S3
    CF -->|"/api/*, /auth/*, /socket.io/*"| ING --> SVC --> POD
    INIT --> AUR
    POD --> AUR
    POD --> RED
    HPA -.-> DEP
    ESO -.-> SM
    SA -.-> ESO

    class R53,CF,ING,SVC infra
    class S3,AUR,RED dados
    class INIT,POD app
    class HPA obs
    class ESO,SA,SM seg
    style EDGE fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style STATIC fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style CLUSTER fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style DEP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DATA fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

Detalhes de cada camada em [05](05-infraestrutura-e-deploy.md).

## Decisões estruturais

| Decisão | Motivo |
|---|---|
| BFF em vez de API pública | Encapsular regras e acesso, esconder o n8n e as chaves de IA, preparar a integração com o SSO corporativo |
| IA atrás do n8n, de forma assíncrona | LLM pode levar segundos; o usuário não fica bloqueado e os fluxos de IA evoluem sem deploy do BFF |
| Livro-razão imutável de XP e de moedas | Auditoria, antifraude e impossibilidade de manipular saldo por `UPDATE` |
| Soft delete universal por status | Histórico de moderação e possibilidade de recuperação |
| Frontend sem framework e sem build | Editável por não desenvolvedores; deploy é cópia de arquivos para o S3 |
| CloudFront como única porta de entrada | Mesmo domínio para páginas e API, cache na borda e HTTPS em um só lugar |
| Contêiner sem estado + Redis | Réplicas intercambiáveis; o estado de tempo real compartilhado fica no Redis |
