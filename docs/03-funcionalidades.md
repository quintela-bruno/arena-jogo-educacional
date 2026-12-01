# 03 — Funcionalidades

## Páginas do frontend

| Página | O que faz |
|---|---|
| Dashboard (página principal) | Oito telas numa SPA: painel com XP, nível, ranking, gráfico de proficiência por área e contagem regressiva para o ENEM; Arena (feed de simulados com filtros); Criar simulado; Perfil e configuração; Pátio; Networking; Notificações; comentários de simulado. Modais de denúncia, post do Pátio, perfil de outro usuário, nova postagem, banner pós-simulado e animação da foca durante a geração por IA |
| Login | E-mail e senha, login social Google e Facebook (quando configurado) e login de desenvolvimento no modo *mock* |
| Simulado | Tela de aviso, contagem de 5 s, timer, mapa de questões, detecção de troca de aba e cancelamento (conta como concluído e respeita o bloqueio de 48 h) |
| Liga | Gestão da liga, mural, cargos, desafios entre ligas, plano de estudos com IA e modal de resultado de desafio |
| História | Modo "Me Explica Melhor": escolha de matéria e de "vibe", leitura com escolhas por segmento, botão Caos |
| Match | Flashcards com gesto de swipe (arrastar mais de 100 px confirma a resposta) |
| Originais ENEM | Feed de questões reais do ENEM com filtros por matéria e ano, curtidas, comentários e denúncias |

## Endpoints do BFF

14 módulos de rotas, cerca de 90 endpoints. Todos sob JWT, exceto login, cadastro, callbacks de OAuth e as rotas
de integração com o n8n (protegidas por segredo compartilhado).

| Módulo | Prefixo | Endpoints | Funções |
|---|---|---|---|
| Autenticação | `/auth` | 9 | Login e cadastro por e-mail, OAuth Google e Facebook, callback reservado ao SSO corporativo, dados do usuário logado, logout |
| Simulados | `/api/simulados` | 16 | Feed com filtros e busca, detalhe, criar (dispara a IA), iniciar e concluir tentativa, cancelar, registrar troca de janela, curtir, compartilhar, comentar e votar em comentário, excluir comentário próprio, respostas corretas (só após concluir), início e callback de geração pelo n8n |
| Social | `/api` | 8 | Perfil próprio (ler e completar, com XP por campo), meus simulados, meus badges, extrato de XP, seguir, busca de pessoas para networking, perfil público |
| Pátio | `/api/patio` | 8 | Posts com busca e ordenação (em alta, novos, top), criar, votar, excluir (soft delete), comentar, votar e excluir comentário |
| Ranking | `/api/ranking` | 2 | Ranking semanal e posição do usuário |
| Ligas | `/api/ligas` | 13 | Listar, minha liga, criar (nível 20+), pedir entrada (nível 10+), convidar, editar, mural com posts, votos, comentários e exclusões |
| Desafios | `/api/desafios` | 5 | Criar desafio entre ligas, listar, resultados pendentes de visualização, histórico, marcar resultado como visto |
| Notificações | `/api/notificacoes` | 3 | Listar, marcar uma e marcar todas como lidas |
| Denúncias | `/api/reports` | 2 | Denúncia unificada (simulado, comentário, post, questão do ENEM, mural de liga) e callback da decisão da IA |
| Plano de estudos | `/api/planos-estudo` | 1 | Pedido de plano personalizado, enviado ao n8n e respondido com 202 |
| Originais ENEM | `/api/enem-originais` | 8 | Questões com filtros, detalhe, curtir, comentar, votar em comentário, listas de matérias e anos |
| História | `/api/historia` | 7 | Temas e vibes, buscar história, iniciar (debita moedas), registrar escolha, concluir, botão Caos (debita moedas e pede versão alternativa à IA) e callback da IA |
| Match | `/api/match` | 5 | Flashcards, iniciar sessão, registrar swipe, concluir, histórico |
| Integração n8n | `/api/n8n` | 7 | Endpoints chamados pelas automações agendadas do n8n, protegidos pelo segredo compartilhado |

Além disso: `GET /health` para as probes do Kubernetes.

## Serviços de domínio

| Serviço | Responsabilidade |
|---|---|
| Pontuação | Única fonte de cálculo de XP: pontuação do simulado, XP de jogador e de criador, marcos de popularidade, streak e pontos de proficiência por área. Escreve no livro-razão e nos totais do usuário na mesma transação |
| Badges | Único lugar que concede badges, disparado por evento (simulado concluído, perfil atualizado, criação, ranking) |
| Moedas | Crédito e débito de DescoCoins com `SELECT ... FOR UPDATE` dentro de transação: o saldo nunca fica negativo, mesmo com requisições concorrentes |
| Socket | Inicialização do Socket.IO, autenticação no handshake, adapter Redis e funções de envio (para um usuário, para uma liga, para todos) |
| Banco | Pool de conexões e helper de transação; único ponto que importa o driver do Postgres |

## Mecânicas que o código garante

| Mecânica | Garantia |
|---|---|
| XP não duplica | Chave única por origem, referência e usuário no livro-razão; refazer *follow* ou *like* não gera XP de novo |
| Downvote e denúncia não rendem XP | Para não incentivar comportamento negativo |
| Bloqueio de 48 h por simulado | Verificado no início da tentativa; cancelar conta como concluir |
| Troca de aba anula a questão ativa | Evento registrado em tabela própria |
| Respostas corretas protegidas | Só retorna depois que o usuário concluiu o simulado |
| Desafio independente da Arena | Quem já fez o simulado na Arena pode jogá-lo no desafio, e vice-versa; uma resposta por membro por desafio |
| Moderação segura para simulados | Simulado denunciado nunca é removido automaticamente; sempre vai para revisão humana |

Regras completas de XP, moedas, níveis, badges, ligas e desafios em [11](11-gamificacao-e-regras.md).

## Modo mock e modo live

O mesmo HTML funciona de dois jeitos, decidido automaticamente:

| Como a página é aberta | Modo | Comportamento |
|---|---|---|
| Arquivo local (duplo clique) | mock | Dados falsos no navegador, sem servidor |
| Servida por HTTP, local ou na AWS | live | Um módulo substitui as funções *mock* por chamadas reais ao BFF |
| Parâmetro na URL | forçado | Útil para testes |

Um selo no canto da tela mostra o modo ativo. Isso permitiu desenhar e validar telas antes de o backend existir e
demonstrar o produto sem infraestrutura.
