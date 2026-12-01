# 06 — Segurança e privacidade

A Arena recebe conteúdo gerado por usuários (simulados, comentários, posts), expõe uma API a qualquer navegador e
integra fluxos de IA por webhook. A segurança foi tratada em camadas e validada por duas auditorias.

## Autenticação

- **JWT próprio** emitido pelo BFF, assinado em HS256 e verificado com o algoritmo **fixado** (contra *algorithm
  confusion*), com expiração de 8 horas.
- Senhas com **bcrypt** (custo 10).
- Login social Google e Facebook implementado e ativado por configuração; callback do SSO corporativo reservado.
- O segredo do JWT **não tem valor padrão**: se não estiver configurado, o servidor recusa emitir e validar tokens.
- WebSocket só aceita conexão com JWT válido no handshake.

## Autorização e regras de acesso

| Controle | Implementação |
|---|---|
| Identidade nas ações | O BFF extrai o usuário do JWT; o cliente nunca informa "quem" está agindo (por exemplo, o denunciante e o denunciado de uma denúncia são resolvidos no servidor) |
| Regras de jogo no servidor | Nível mínimo para entrar e criar liga, bloqueio de 48 h, respostas corretas só depois de concluir, uma resposta por desafio, saldo de moedas verificado com bloqueio de linha |
| Integração com o n8n | Rotas sem JWT, protegidas por segredo compartilhado comparado com `crypto.timingSafeEqual`; **fail-closed** se o segredo não existir |
| Soft delete | Conteúdo removido muda de status; nada some sem rastro de moderação |

## Endurecimento da API

| Medida | Configuração |
|---|---|
| Headers | `helmet` em todas as respostas |
| CORS | Allowlist de origens por variável de ambiente, sem curinga |
| Rate limit | Global de 300 requisições por IP a cada 15 minutos; login com 15 tentativas a cada 15 minutos |
| Tamanho do corpo | 1 MB para JSON e formulários |
| Validação | Schemas Joi nos parâmetros de entrada (paginação, filtros, enums) |
| SQL | Sempre parametrizado, inclusive em filtros dinâmicos |
| Erros | Resposta padronizada sem stack trace |

## Frontend

- **XSS:** todo dado vindo do banco ou de outro usuário passa por uma função de escape antes de ir para o HTML.
- **Endpoint de IA escondido:** a URL do webhook do n8n saiu da configuração pública do frontend; o navegador chama o
  BFF, que repassa ao n8n com a URL guardada no ambiente do servidor.
- **Configuração centralizada:** URLs, CDNs, timeouts e textos que estavam espalhados por três páginas foram movidos
  para um arquivo único de configuração congelada.
- **CSP e SRI:** Content-Security-Policy nas páginas e integridade de sub-recursos nos scripts de CDN.

## Contêiner e cluster

- Imagem com usuário não-root e `.dockerignore` que impede segredos no contexto de build.
- Pod com `runAsNonRoot`, filesystem raiz só leitura, sem escalada de privilégio, todas as capabilities removidas e
  seccomp padrão do runtime.
- Segredos fora de manifesto e de imagem: Secrets Manager sincronizado pelo External Secrets Operator; acesso por
  IRSA, sem chave estática nos pods.
- Banco em VPC privada; S3 sem acesso público, lido só pelo CloudFront; ALB só em HTTPS.

## Auditorias

### Auditoria manual (fevereiro de 2026)

Revisão completa de frontend, BFF, n8n, banco, Docker e autenticação, com cada achado classificado por severidade,
localização e correção. Padrões consolidados a partir dela:

| Tema | Padrão aplicado |
|---|---|
| Segredos | Nenhum valor padrão no código para o segredo do JWT ou senhas; sem configuração, o servidor falha de forma segura |
| Callbacks de webhook | *Fail-closed*: sem segredo configurado, nenhuma chamada passa; comparação em tempo constante |
| CORS | Origens explícitas, vindas só do ambiente |
| Integração com o n8n | O navegador fala só com o BFF, único caminho até o n8n |
| Configuração | Mais de 20 valores centralizados no frontend e 5 no backend, com rastreio do arquivo de origem |

### Auditoria automatizada (abril de 2026)

Antes do deploy no cluster, uma ferramenta de auditoria em shell, adaptada para backends Node com Postgres, Redis,
Docker e Kubernetes, rodou em modo somente leitura sobre o projeto. São sete camadas de checagem:

| Camada | O que verifica |
|---|---|
| Segredos | Chaves, tokens, senhas, JWT e strings de conexão no código; permissões do `.env`; `.env` fora do git |
| Backend Node | JWT, bcrypt, Helmet, injeção de SQL, `eval`, cookies, limite de corpo, validação de entrada |
| Banco | Pool, SSL, consultas preparadas, autenticação do Redis, migrations |
| Docker | Usuário root, volumes perigosos, `.dockerignore`, limites de recurso, health check |
| Nuvem e Kubernetes | IAM sem curinga, IMDSv2, S3, `securityContext`, tags de imagem, NetworkPolicy |
| Rede e API | CORS, TLS, autenticação de WebSocket, CSP, SRI, endpoints de debug |
| Supply chain | `npm audit`, lockfile, scripts de instalação, versões pinadas |

A ferramenta gera relatório JSON com placar (90% ou mais significa pronto para deploy; achado crítico encerra com
código de bloqueio). O endurecimento seguiu em ciclos curtos de ajustar e medir: em dez execuções no mesmo dia, o
projeto chegou a **93% das checagens aprovadas**, acima da régua de 90%. Padrões garantidos ao fim do ciclo: segredos e
strings de conexão só no cofre, arquivo de ambiente com permissão restrita, `.dockerignore` e health check, limite de
recurso em todos os contêineres, pods com `runAsNonRoot` e filesystem só leitura, imagens com tag fixa, `jwt.verify`
com algoritmo fixado, SQL sempre parametrizado, validação de entrada, conexão de banco com SSL, Redis só na rede
privada, TLS em todas as URLs, CSP nas páginas e SRI nos scripts de CDN.

## Moderação de conteúdo

- Denúncia unificada para todo tipo de conteúdo, com motivos fechados (ódio, informação falsa, assédio, violência,
  preconceito e outros).
- Agente de IA decide entre remover, manter ou escalar para revisão humana, sempre com justificativa registrada.
- Simulados denunciados nunca são removidos automaticamente.
- Remoção é soft delete: o conteúdo some do feed, mas o registro permanece para auditoria.

## Dados pessoais

- O BFF guarda nome, e-mail, perfil e atividade de jogo; senhas só como hash.
- Dados de teste do ambiente local ficam só no seed de desenvolvimento e não vão para o ambiente da AWS.
- O plano de estudos envia ao n8n apenas o perfil básico necessário para gerar e entregar o plano.
