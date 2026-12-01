# 09 — Decisões e aprendizados

## Decisões (ADRs resumidos)

| # | Decisão | Alternativas descartadas | Por quê |
|---|---|---|---|
| 1 | Frontend em HTML e JavaScript puros, sem build | React, Vue | Editável por não desenvolvedores; deploy é cópia para o S3; sem Node no caminho do frontend |
| 2 | BFF em Node.js com Express | API pública, GraphQL, tRPC | Encapsular regras e acesso, esconder IA e n8n, preparar o SSO corporativo |
| 3 | XP e moedas como livro-razão imutável | Campo de saldo atualizado por `UPDATE` | Auditoria, antifraude e reconstrução do saldo a qualquer momento |
| 4 | IA orquestrada no n8n, de forma assíncrona | SDK da OpenAI direto no BFF | LLM é lento; o usuário não espera, e prompts e fluxos mudam sem deploy do BFF |
| 5 | Soft delete universal por status | Hard delete ou coluna de data de exclusão | Histórico de moderação e recuperação |
| 6 | SQL puro com pool e transações explícitas | ORM | Controle fino de bloqueios (`FOR UPDATE`) e de consultas de feed e ranking |
| 7 | Frontend em modo duplo (mock e live) | Esperar o backend para validar telas | Telas e regras validadas antes da API; demonstração sem infraestrutura |
| 8 | Aurora Serverless v2 | Supabase | Banco dentro da VPC, sem dependência de terceiros e com escala para quase zero quando ocioso |
| 9 | EKS com Kustomize | ECS Fargate | Padronização com o time de plataforma, HPA e overlays por ambiente |
| 10 | Socket.IO com adapter Redis | Polling HTTP | Notificações, feed e desafios em tempo real, coerentes entre réplicas |
| 11 | Segredos por External Secrets Operator e IRSA | Variáveis no manifesto ou chave estática no pod | Nada sensível em git ou imagem; rotação no Secrets Manager reflete no cluster |
| 12 | Simulado denunciado sempre vai para revisão humana | Remoção automática como nos comentários | Remover um simulado afeta tentativas, XP e desafios de muita gente |
| 13 | Banco ENEM só com questões de texto na primeira fase | Indexar tudo de uma vez | Imagem sem descrição não gera vetor útil; descrever 1.840 imagens tem custo e complexidade próprios |

## Riscos de desenho tratados

| Risco | Solução |
|---|---|
| Servidor iniciando sem segredo configurado | Nenhum valor padrão no código; sem configuração, o servidor falha de forma segura |
| Autenticidade dos callbacks do n8n | *Fail-closed* e comparação em tempo constante |
| Endereço do n8n fora do navegador | BFF como único caminho até o n8n |
| Risco de XP repetido com *follow* e *unfollow* ou *like* em laço | Unicidade no livro-razão por origem, referência e usuário |
| Saldo de moedas sujeito a corrida entre requisições | Débito com bloqueio de linha dentro de transação |
| Tempo real quebraria com mais de uma réplica | Adapter Redis no Socket.IO |
| Padrão de segurança exigido pelo cluster da empresa | Auditoria automatizada em sete camadas, com 93% das checagens aprovadas (régua de 90%) depois de um dia de endurecimento |
| Dois jogos de estudo nascidos num protótipo separado | Integrados como páginas próprias, com rotas, serviço de moedas e cinco tabelas novas |

## Lições

- **Gamificação é contabilidade.** XP e moedas viraram livros-razão com regras de unicidade e bloqueio; tratar
  pontuação como campo editável abriria espaço para fraude e inconsistência.
- **Auditoria com placar muda o ritmo.** Ter um número de checagens aprovadas por execução transformou o
  endurecimento em ciclos curtos de corrigir e medir.
- **Documentar para quem vai operar.** O pedido de infraestrutura, o guia do n8n e as regras para o agente de IA
  reduziram o atrito na passagem do projeto ao time de plataforma.
- **Planejar a entrega, não só o código.** A arquitetura mudou de ECS para EKS quando ficou claro onde o projeto
  seria operado; manifestos e pipeline foram adaptados ao padrão de quem mantém o cluster.

## Próximos passos (registrados no repositório em abril de 2026)

- Integração com o SSO corporativo.
- Indexação das questões com imagem no banco ENEM (descrição por modelo de visão).
- Consolidar as chamadas ao n8n e a geração de nome de usuário num serviço único.
- Testes de integração das rotas HTTP, somados às suítes unitárias.
