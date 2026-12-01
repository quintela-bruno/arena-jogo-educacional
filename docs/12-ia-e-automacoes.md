# 12 — IA e automações

Toda a IA da Arena roda em fluxos do **n8n**, chamados pelo BFF por webhook ou agendados. O BFF nunca chama o modelo
diretamente; recebe o resultado por callback autenticado. Os agentes usam `gpt-5-mini` pelo nó de agente do n8n.

## Mapa dos agentes

| Agente ou fluxo | Gatilho | O que faz | Saída |
|---|---|---|---|
| Gerador de simulados | Webhook (usuário cria) ou agenda diária | Valida campos, ajusta a configuração conforme a dificuldade, gera questões no estilo ENEM com cinco alternativas e resposta correta | Callback com as questões; o simulado é publicado |
| Simulado automático | Agenda diária | Um agente sorteia uma configuração (matéria, dificuldade, tema), cria o registro pelo endpoint de inicialização e segue o mesmo caminho do gerador | Simulado publicado sem ação de usuário |
| Moderação de denúncias | Webhook (denúncia criada) | Roteia por tipo: conteúdo e questão passam por agentes distintos; simulado vai sempre para revisão manual | Decisão (remover, manter, revisar) com justificativa |
| Plano de estudos | Webhook (aluno pede) | Recebe perfil básico e preferências e gera o plano | Entrega por e-mail |
| História alternativa (Caos) | Webhook (botão Caos) | Gera uma versão da história com tema surpresa | Callback com a nova história |

O gerador (com o modo agendado) e a moderação estão versionados no repositório; plano de estudos e Caos têm o
contrato pronto no BFF.

## Padrões dos fluxos

- **Validação na entrada:** campos obrigatórios verificados antes de chamar o modelo, com resposta 400.
- **Saída estruturada:** o resultado do agente é formatado e validado em código antes do callback.
- **Ramo de erro explícito:** falha do agente notifica o BFF (o simulado fica com status de erro) e responde 500 ao
  chamador; quando a execução veio da agenda, o erro vai para um nó de log próprio.
- **Segredo compartilhado** em todo callback ao BFF.
- **Idempotência:** o BFF só aceita entrega de simulado que ainda está pendente.

## Banco de questões do ENEM com busca semântica

Repositório separado, desenvolvido com apoio do Claude Code, que prepara questões reais para os agentes.

### Origem dos dados

Dados públicos do ENEM de 2009 a 2023 publicados pelo projeto open-source
[enem-api](https://github.com/yunger7/enem-api), de yunger7 (licença GPL-2.0), com enunciado, alternativas, resposta
correta, disciplina, ano e imagens referenciadas.

| Indicador | Valor |
|---|---|
| Anos | 2009 a 2023 (15 edições) |
| Questões no total | 2.757 |
| Questões só de texto, indexadas | 1.715 |
| Questões com imagem, fora da primeira fase | 1.042 (1.840 imagens) |
| Por área (texto) | Humanas 644, Linguagens 526, Natureza 324, Matemática 221 |

### Pipeline

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    A["JSON por questão do projeto enem-api"] --> B["Script Python: filtra questões com imagem, normaliza e monta o texto de embedding"]
    B --> C["JSONL com uma questão por linha"]
    C --> D["n8n: download, parse e lotes"]
    D --> E["Embeddings text-embedding-3-small (1536 dimensões)"]
    E --> F["Postgres + pgvector: tabela de questões no schema da Arena"]
    F --> G["Índice IVFFlat por cosseno + índices por disciplina e ano"]
    G --> H["Funções SQL: sortear questões com filtros, buscar similares, estatísticas"]

    class A ext
    class B,D app
    class C,F,G dados
    class E ia
    class H destaque
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- O texto de embedding junta ano, área, contexto, pergunta e alternativas, para que a similaridade capture o assunto
  e o formato da questão.
- O índice IVFFlat usa `lists` próximo da raiz quadrada do número de registros (42 para 1.715 questões), com
  instrução para recriar quando a base crescer.
- Indexação completa: cerca de 857 mil tokens, numa única execução, com o modelo de embeddings menor da família
  (`text-embedding-3-small`).

### Funções expostas

| Função | Uso |
|---|---|
| Sortear questões para simulado | Seleção aleatória por disciplina, faixa de anos e inclusão ou não de língua estrangeira, com até 45 questões por área |
| Buscar questões similares | Dado um vetor, devolve as mais próximas por cosseno acima de um limiar, com filtro opcional de disciplina ("mostre questões parecidas com a que errei") |
| Estatísticas | Total por área, anos cobertos e quantas já têm embedding |

### Geração de simulado com RAG

Uma variante do gerador busca questões reais da mesma área no banco vetorial, formata esse contexto e o entrega ao
agente junto com tema e dificuldade. O modelo passa a gerar questões ancoradas no estilo e no nível das provas reais,
em vez de partir só do prompt.

### Fase 2 planejada: questões com imagem

- Descrever cada imagem (enunciado, alternativas-imagem ou ambos) com um modelo de visão e substituir a referência
  pela descrição no texto de embedding.
- Volume estimado: cerca de 1.840 imagens, descritas uma única vez.
- Recriar o índice com `lists` ajustado para o novo volume.

## Integração com a aplicação

O banco vetorial foi criado com o mesmo nome de schema da aplicação e serve os fluxos de geração por IA. A aplicação
principal mantém um modelo próprio de questões do ENEM (com explicação, dificuldade e tags) para o feed de **questões
originais**, onde o estudante responde, curte, comenta e denuncia questões reais.
