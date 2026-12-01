# 04 — Dados e integrações

O pipeline de dados, das fontes aos destinos:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph f_src["Fontes   "]
        acoes(["Ações no navegador: simulados, respostas, posts, denúncias"])
        enem[("Dados públicos do ENEM, 2009 a 2023 (enem-api)")]
    end
    subgraph f_tr["Transformação   "]
        bff["BFF: JWT, validação Joi, regras do app.config"]
        pont["Serviços de pontuação, badges e moedas"]
        n8n["n8n: geração e moderação (gpt-5-mini)"]
        idx["Script Python + embeddings text-embedding-3-small"]
    end
    subgraph f_dst["Destinos   "]
        aur[("Aurora: simulados, tentativas, social, ligas")]
        razao[("Livros-razão imutáveis de XP e moedas")]
        vec[("pgvector: 1.715 questões indexadas")]
        rt["Socket.IO + Redis: notificações e feed"]
    end

    acoes --> bff
    bff --> pont --> razao
    bff --> aur
    bff -->|"webhook"| n8n
    n8n -->|"callback com segredo"| bff
    enem --> idx --> vec
    vec -->|"busca semântica"| n8n
    bff --> rt

    class acoes canal
    class enem ext
    class bff app
    class pont destaque
    class n8n,idx ia
    class aur,razao,vec dados
    class rt infra
    style f_src fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style f_tr fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style f_dst fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Modelo de dados

PostgreSQL 16 em schema dedicado ao jogo, **SQL puro sem ORM**, cerca de 45 tabelas depois das nove
migrations. Agrupadas por domínio:

| Domínio | Tabelas | Observações |
|---|---|---|
| Identidade | usuários | Perfil, tipo (candidato, explorador, professor), XP de jogador e de criador, nível, streak, saldo de moedas |
| Simulados | simulados, questões, alternativas, tentativas, respostas, eventos de troca de janela | Status do ciclo de geração (pendente, ativo, erro), multiplicador e tempo por simulado |
| Progresso | livro-razão de XP, pontuação de proficiência por área, badges, badges do usuário, rankings semanais | Livro-razão **imutável**; proficiência separada por área do ENEM |
| Social | seguidores, curtidas, comentários e votos, eventos de compartilhamento, notificações | Contadores desnormalizados para o feed |
| Pátio | postagens, votos, comentários e votos em comentários | Ordenação "em alta" combinando votos, comentários e tempo |
| Ligas | ligas, membros, posts do mural, comentários e votos, desafios, resultados vistos | Cargo por membro, pontuação da liga, status do desafio (ativo, finalizado, W.O., expirado) |
| Moderação | denúncias (unificada) | Origem, referência, denunciante e denunciado, decisão e motivo da IA |
| Economia | histórico de moedas, pacotes de moedas | Extrato **imutável** com origem restrita a uma lista fechada |
| Jogos de estudo | histórias interativas, progresso nas histórias, flashcards, progresso nos flashcards, sessões de flashcard | Integrados de um protótipo separado |
| ENEM original | questões do ENEM, alternativas, tentativas, respostas, comentários e votos, curtidas, rankings | Modelo próprio, com explicação, dificuldade e tags; o banco vetorial usado pela IA é separado ([12](12-ia-e-automacoes.md)) |

```mermaid
erDiagram
    USUARIOS ||--o{ SIMULADOS : "cria"
    SIMULADOS ||--o{ QUESTOES : "contém"
    QUESTOES ||--o{ ALTERNATIVAS : "tem"
    USUARIOS ||--o{ TENTATIVAS : "joga"
    SIMULADOS ||--o{ TENTATIVAS : "recebe"
    TENTATIVAS ||--o{ RESPOSTAS : "registra"
    TENTATIVAS ||--o{ EVENTOS_TROCA_JANELA : "registra"
    USUARIOS ||--o{ XP_HISTORICO : "livro-razão de XP"
    USUARIOS ||--o{ MOEDAS_HISTORICO : "extrato de moedas"
    USUARIOS ||--o{ USUARIO_BADGES : "conquista"
    BADGES ||--o{ USUARIO_BADGES : "concedido como"
    LIGAS ||--o{ LIGA_MEMBROS : "tem"
    USUARIOS ||--o| LIGA_MEMBROS : "participa de uma"
    LIGAS ||--o{ DESAFIOS : "desafia ou é desafiada"
    SIMULADOS ||--o{ DESAFIOS : "usado em"
    USUARIOS ||--o{ DENUNCIAS : "denuncia"
    USUARIOS ||--o{ POSTAGENS : "publica no Pátio"
    USUARIOS ||--o{ NOTIFICACOES : "recebe"
```

### Padrões de integridade

| Padrão | Implementação | Motivo |
|---|---|---|
| Livro-razão de XP | Só `INSERT`; unicidade em origem + referência + usuário; totais do usuário atualizados na mesma transação | Antifraude: mesmo manipulando o JavaScript, o XP de uma ação entra uma vez |
| Extrato de moedas | Só `INSERT`; chave estrangeira `ON DELETE RESTRICT`; débito com bloqueio de linha e checagem de saldo | Saldo nunca negativo e histórico auditável como extrato bancário |
| Soft delete | Remoção vira mudança de `status` (removido pelo autor, removido por denúncia) | Histórico de moderação e recuperação |
| SQL parametrizado | Sempre `$1, $2...`; `WHERE` dinâmico montado por listas de condições e parâmetros | Elimina injeção de SQL por construção |
| Transações | Operações compostas (concluir simulado, debitar moedas, creditar criador) dentro de `db.transaction` | Consistência entre livro-razão, totais e badges |

### Migrations

- `init.sql` cria o schema completo numa instalação nova; `seed.sql` carrega badges, histórias, flashcards e usuários
  de teste **apenas no ambiente local**.
- Nove migrations versionadas evoluíram o schema (renomeação de tabelas, proficiência por área, colunas de análise de
  denúncia, checagem de status, onboarding, desafios, resultados de desafio, moedas e ENEM original, jogos
  interativos), todas idempotentes.
- Nos manifestos Kubernetes do projeto, as migrations rodam num **initContainer** antes de o BFF subir em cada
  deploy.

## Integração com o n8n

Dois sentidos de comunicação, sempre por HTTP:

| Sentido | Quem inicia | Autenticação |
|---|---|---|
| BFF → n8n | O BFF, ao receber uma ação do usuário (criar simulado, denunciar, pedir plano de estudos, botão Caos) | URL do webhook só no ambiente do servidor, nunca no navegador |
| n8n → BFF | O n8n, ao terminar um processamento ou ao executar automações agendadas | Header de segredo compartilhado comparado em tempo constante; se o segredo não estiver configurado, **tudo é bloqueado** (fail-closed) |

### Webhooks que o BFF chama

| Webhook | Payload (descrição) |
|---|---|
| Gerar simulado | Identificador do simulado, título, matéria, dificuldade, número de questões, descrição, autor |
| Analisar denúncia | Identificador da denúncia, origem, motivo, referência, texto denunciado, tipo de análise |
| Plano de estudos | Perfil básico do aluno e preferências (matéria, dias, horas por dia, observações) |
| Gerar história (Caos) | Matéria e tema surpresa para uma versão alternativa |

### Endpoints que o n8n chama

| Tipo | Endpoints |
|---|---|
| Callbacks | Entrega de questões geradas (só aceita simulado pendente), decisão sobre denúncia, história gerada |
| Iniciar simulado automático | Cria o registro e devolve o identificador, para geração agendada sem ação de usuário |

## Outras integrações

| Serviço | Uso |
|---|---|
| OpenAI (via n8n) | `gpt-5-mini` nos agentes de geração e moderação; `text-embedding-3-small` na indexação do banco ENEM |
| Google OAuth e Facebook OAuth | Login social, habilitado por configuração |
| SSO corporativo | Endpoint de callback reservado para integração futura |
| Banco de questões ENEM | Dados públicos do projeto open-source [enem-api](https://github.com/yunger7/enem-api), de yunger7 (licença GPL-2.0), normalizados e indexados com embeddings ([12](12-ia-e-automacoes.md)) |
