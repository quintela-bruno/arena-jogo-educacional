# 01 — Visão geral e escopo

## Contexto

A Arena é um simulador **gamificado** do ENEM. Estudantes criam simulados (as questões são geradas por IA), jogam os
simulados uns dos outros, ganham XP e moedas virtuais, conquistam badges, sobem no ranking semanal, formam ligas e
desafiam ligas rivais. Há ainda dois jogos de estudo (histórias interativas e flashcards por swipe), um fórum, um
feed de questões originais do ENEM e moderação automática por IA.

O projeto foi pensado para a unidade de pré-vestibular da empresa como um canal de engajamento diário com o
estudante, fora do momento de aula.

## O problema

- Banco de questões e simulado tradicional são solitários e repetitivos; o estudante abandona.
- Produzir conteúdo editorial em escala custa caro e não acompanha o volume de estudantes.

## Objetivos de produto (segundo o manual do jogo)

| Objetivo | Mecanismo |
|---|---|
| Transformar estudo em hábito | XP por ação, streak diário, ranking semanal, badges de consistência |
| Conteúdo gerado pelos usuários | Qualquer estudante ou professor cria simulados; a IA gera as questões a partir de tema, matéria e dificuldade |
| Crescimento orgânico | Interação social vale XP; compartilhar resultado é a ação mais recompensada; ligas criam grupos que se mobilizam |
| Custo que não cresce com a base | Geração de questões e moderação feitas por IA |
| Preparação realista | Timer por questão, questão anulada ao trocar de aba, dificuldades progressivas, questões originais do ENEM |

## Público

- Estudantes do ensino médio e vestibulandos que se preparam para o ENEM (perfil "candidato").
- Professores, que criam simulados e ganham XP de criador quando seus simulados são jogados.
- Perfil "explorador", para quem só está conhecendo a plataforma.

## Escopo

### Dentro (retrato de abril de 2026)

- Arena de simulados: criar (com geração de questões por IA), jogar com timer, comentar, curtir, compartilhar,
  filtrar e denunciar.
- Sistema de XP com duas trilhas (jogador e criador), níveis, streak, 50 badges e ranking semanal.
- Economia de DescoCoins com saldo inicial, ganhos, gastos e extrato imutável.
- Modo História ("Me Explica Melhor"): conteúdo explicado por analogias do universo do estudante, gerado por IA, com
  escolhas e recompensas.
- Modo Match: revisão por flashcards com gesto de swipe.
- Questões originais do ENEM: feed com filtros, curtidas, comentários e denúncias.
- Ligas com mural, cargos e desafios de 48 horas entre ligas.
- Pátio (fórum) com votos e ordenação por "em alta", networking (seguir pessoas) e notificações em tempo real.
- Plano de estudos gerado por IA para membros de liga.
- Moderação automática de denúncias por IA, com escalonamento para revisão humana.
- Autenticação própria (e-mail e senha) e login social Google e Facebook ativável por configuração.
- Infraestrutura na AWS (Kubernetes, banco gerenciado, Redis, CDN), implantada e testada em ambiente de testes.

### Fora

- Integração com o SSO corporativo da empresa (o endpoint está reservado, sem implementação no retrato).
- Questões com imagem no banco de busca semântica do ENEM (fase 2 planejada; ver
  [12](12-ia-e-automacoes.md)).
- Aplicativo nativo: a Arena roda no navegador, sem instalação.

## Requisitos não funcionais

| Requisito | Decisão |
|---|---|
| Frontend editável por quem não é desenvolvedor | HTML, CSS e JavaScript puros, sem build step; configuração centralizada num único arquivo |
| Funcionar sem servidor para demonstração | Modo *mock* automático ao abrir o HTML direto do disco; modo *live* quando servido por HTTP |
| Integridade do jogo | XP e moedas como livro-razão imutável, com unicidade no banco contra duplicidade |
| Tempo real | WebSocket com adapter Redis para funcionar com várias réplicas |
| Escala elástica | Contêiner sem estado em Kubernetes com autoscale; banco serverless |
