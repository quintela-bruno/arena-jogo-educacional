# 10 — Evolução: do protótipo à V5

O material do projeto tem três partes: protótipos de mini-jogo, um banco de questões do ENEM com busca semântica e a
aplicação principal, cuja versão consolidada se chama V5. As datas abaixo vêm dos arquivos e do histórico do repositório.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    A["Fev/2026: protótipos do mini-jogo da foca"] --> B["Fev/2026: BFF, páginas, XP, badges, Pátio, ligas"]
    B --> C["Fev/2026: auditoria manual de segurança"]
    C --> D["Mar/2026: banco ENEM com busca semântica"]
    D --> E["Mar/2026: questões originais do ENEM, regras para IA, jogos História e Match"]
    E --> F["Abr/2026: Aurora, EKS, Redis e auditoria automatizada"]
    F --> G["Abr/2026: implantação e testes na AWS, em ambiente de testes"]

    class A,B,E app
    class C seg
    class D ia
    class F infra
    class G destaque
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## 1. Protótipos do mini-jogo (fevereiro de 2026)

Cinco iterações de um jogo de corrida em canvas, com a foca mascote pulando obstáculos e coletando livros, jogável
por teclado ou toque:

| Versão | O que mudou |
|---|---|
| v1 | Conceito "a internet caiu, mas o estudo não para": contador de livros coletados e nível da foca |
| v2 | Estética retrô |
| v3 | Pontuação no formato de nota do ENEM e progressão de nível (de calouro a vestibulando) |
| v4 | O jogo vira **página de manutenção** da Arena: um "módulo antiestresse" com trilha sonora enquanto o serviço volta |
| v5 | Versão final da página de manutenção, com texto revisado e link para conferir o retorno |

A mascote foi reaproveitada na aplicação principal como animação de 40 quadros exibida enquanto a IA gera um
simulado.

## 2. Base da aplicação (fevereiro de 2026)

- BFF Node.js com rotas de autenticação, simulados, social, Pátio, ranking, ligas, notificações e denúncias.
- Páginas em JavaScript puro com modo *mock* e modo *live*.
- Motor de XP com duas trilhas, níveis, streak, 50 badges e ranking semanal.
- Integração assíncrona com o n8n para gerar simulados e moderar denúncias.
- **Auditoria manual de segurança** no fim do mês, com 24 achados classificados e as primeiras correções
  (segredos sem valor padrão, webhook *fail-closed*, CORS sem curinga, n8n escondido atrás do BFF).

## 3. Banco de questões do ENEM (início de março de 2026)

Repositório separado que transforma dados públicos do projeto open-source enem-api, de yunger7, em base de busca
semântica: normalização em Python, indexação com embeddings no Postgres com pgvector e fluxo de geração de simulado
com recuperação de questões reais. Detalhes em [12](12-ia-e-automacoes.md).

## 4. Expansão do produto (março de 2026)

- Revisão das regras de ligas e desafios, com levantamento do que estava pendente no schema.
- Feed de **questões originais do ENEM** com curtidas, comentários e denúncias.
- Repositório estruturado como ambiente de desenvolvimento com IA (`CLAUDE.md`, regras e agentes revisor e de
  refatoração).
- Primeiro plano de hospedagem em ECS Fargate, com guia de deploy e workflow.
- **Integração de dois jogos** que viviam num protótipo separado: Modo História e Modo Match, com economia de
  DescoCoins, serviço único de moedas com bloqueio de linha e cinco tabelas novas.

## 5. Preparação para a AWS (abril de 2026)

- Migração de Supabase para **Aurora Serverless v2**, de ECS para **EKS** com Kustomize, e adição de **Socket.IO com
  Redis**.
- Migrations versionadas executadas por initContainer; segredos por External Secrets Operator e IRSA.
- **Auditoria automatizada** em sete camadas: 93% das checagens aprovadas antes do deploy (régua de 90%).
- Suíte Jest com 123 casos e pre-commit hook.
- Pedido de infraestrutura ao time de plataforma, com a arquitetura, os recursos e a configuração já construídos e
  testados.

## 6. Implantação e testes na AWS (abril de 2026)

O código foi publicado no repositório da empresa. Sobre a configuração construída e testada pelo Bruno (manifestos
Kubernetes, recursos AWS, escalonamento e endurecimento), engenheiros do time de plataforma executaram a esteira padrão
de CI/CD da empresa (PR, staging e o overlay de produção), os overrides de Kubernetes do cluster e ajustes de operação
(TLS no Redis, SSL do banco, logs estruturados, migrations em SQL). Do lado do projeto, a imagem do BFF foi reduzida ao
backend e o health check e o CORS foram ajustados. Os primeiros deploys no ambiente de testes da AWS são de abril
de 2026, e o produto foi testado ali. A Arena ficou pronta e testada na AWS, mas não foi lançada, por decisão
estratégica da empresa.
