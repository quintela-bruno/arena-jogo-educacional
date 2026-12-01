# 11 — Gamificação e regras do jogo

Todas as regras numéricas vivem num único arquivo de configuração do backend, espelhado na configuração do
frontend, e são cobertas por testes.

## Dois tipos de XP

| Tipo | Quem ganha | Por quê |
|---|---|---|
| XP de jogador | Quem age: joga, comenta, curte, segue, completa o perfil | Recompensar estudo e participação |
| XP de criador | O dono do simulado, quando outros interagem com ele | Recompensar quem produz conteúdo que a comunidade usa |

### XP de jogador

| Ação | XP | Limite |
|---|---|---|
| Concluir simulado | Calculado pela pontuação (de cerca de 36 a 360) | Uma vez por simulado a cada 48 h |
| Publicar simulado | +150 | Por simulado |
| Comentar (Arena ou Pátio) | +50 | Por comentário |
| Compartilhar resultado | +100 e bônus de 1,5 vez na pontuação | Uma vez por tentativa |
| Curtir simulado | +10 | Uma vez por simulado |
| Seguir alguém | +5 | Uma vez por pessoa, para sempre |
| Ganhar seguidor | +10 | Por novo seguidor |
| Completar perfil | +100 por campo | Até 1.100 no total |

Votos negativos e denúncias não rendem XP.

### XP de criador

| Evento | XP |
|---|---|
| Alguém jogou o simulado | +5 |
| Alguém jogou de novo | +2 |
| Curtida | +10 |
| Comentário | +15 |
| Compartilhamento | +20 |
| Marcos de 50, 100 e 500 jogadas | +100, +200 e +500 (bônus único por simulado) |

## Pontuação de um simulado

1. Pontuação bruta = acertos × 100.
2. Multiplicador de dificuldade: fácil 1,1; médio 1,3; difícil 1,5; insano 1,7; lendário 1,9.
3. Fator de tempo (tempo base de 3 min 20 s por questão):

| Situação | Efeito |
|---|---|
| Terminou com mais de 20% do tempo sobrando | +20% |
| Terminou com até 20% sobrando | +10% |
| Terminou no tempo (± 1 minuto) | neutro |
| Estourou até 10% | −15% |
| Estourou de 10% a 50% | −30% |
| Estourou mais de 50% | −50% |

4. Compartilhar o resultado multiplica a pontuação por 1,5 antes de converter em XP.
5. XP ganho = pontuação final ÷ 10, arredondado para baixo.

Regras de prova: tela de aviso obrigatória com contagem de 5 s, timer que fica laranja com 20% restante, sem voltar à
questão respondida, e **troca de aba ou janela anula a questão ativa** (registrada em tabela própria).

## Níveis, streak e proficiência

- **Nível** = XP de jogador ÷ 500 + 1, arredondado para baixo. Nível 10 libera entrar em ligas; nível 20, criar ligas.
- **Streak** de dias seguidos de atividade, com recorde guardado.
- **Proficiência por área do ENEM** (matemática, linguagens, humanas e natureza), em pontos separados do XP, alimenta o
  gráfico de desempenho do painel; criar simulado de uma área ou de várias áreas também soma pontos.

## Badges

50 conquistas em 7 categorias, concedidas só pelo serviço de badges e disparadas por evento:

| Categoria | Quantidade | Exemplos de critério |
|---|---|---|
| Primeiros passos | 6 | Primeiro simulado, primeiro simulado criado, seguir 5 pessoas, receber 10 seguidores |
| Consistência e streak | 8 | De 3 a 100 dias seguidos; voltar a estudar depois de 7 dias parado |
| Desempenho | 10 | 90% ou mais em 5 simulados, 100% de acerto, terminar em menos da metade do tempo, nenhuma troca de aba, 50 simulados concluídos |
| Criação de conteúdo | 7 | 10 simulados publicados, simulado com 50 ou 300 jogadas, 50 curtidas, variedade de matérias |
| Ranking e competição | 7 | Top 10, top 5, primeiro lugar, 4 semanas seguidas no top 10, subir 20 posições, superar alguém que segue |
| Matérias | 5 | 80% ou mais em 5 simulados de uma área; as quatro áreas destravam uma conquista extra |
| Comportamento e surpresa | 7 | Simulado de madrugada ou no domingo, acesso a 100 dias do ENEM, um ano de plataforma, 25 badges, todas as outras 49 |

Cada badge é concedido uma única vez por usuário e gera notificação.

## Ranking semanal

- Consolidado todo domingo às 23:59: os 500 primeiros por XP ganham posição registrada na semana e passam pela
  checagem de badges de ranking.
- A interface mostra os 50 primeiros e a posição do próprio usuário.

## DescoCoins

| Movimento | Valor |
|---|---|
| Saldo inicial | 500 |
| Bônus diário de login | +10 |
| Acerto no Match ou escolha certa na História | +5 |
| Concluir uma história | +15 |
| Vencer desafio de liga | +50 |
| Criar simulado | −10 |
| Jogar simulado de outra pessoa | −5 |
| Iniciar uma história | −30 |
| Botão Caos (versão alternativa da história) | −20 |

O saldo nunca fica negativo, não há transferência entre jogadores e todo movimento entra num extrato imutável.

## Jogos de estudo

| Modo | Mecânica | Recompensa |
|---|---|---|
| História ("Me Explica Melhor") | Conteúdo explicado por analogia com um tema do universo do estudante (redes sociais, música, games, situações do cotidiano); escolhas ao fim de cada segmento, com explicação quando erra; palavras-chave destacadas | +5 moedas por escolha certa, +15 e +50 XP ao concluir |
| Botão Caos | Pede à IA uma versão alternativa com tema surpresa | Custa 20 moedas |
| Match | Flashcards com swipe para o lado da resposta certa; feedback imediato | +5 moedas por acerto, +50 XP ao concluir; entrada gratuita |

## Ligas e desafios

| Regra | Valor |
|---|---|
| Liga ativa | Pelo menos 3 membros; uma liga por jogador |
| Cargos | Líder (edita a liga, convida, modera o mural), capitão (moderação) e membro |
| Mural | Só membros; posts de até 500 caracteres e comentários de até 300; votos; denúncia com moderação por IA |
| Pontuação da liga | Soma da pontuação individual dos membros ativos |
| Desafio | Qualquer membro de liga ativa desafia outra liga num simulado publicado; prazo de 48 h; uma resposta por membro |
| Encerramento | Ambas responderam: vence a maior média de acerto. Só uma respondeu: W.O. Nenhuma: expirado. Médias iguais: empate |
| Recompensa | Vitória: +250 XP por participante e +50 moedas. W.O.: +100 XP e +50 moedas |
| Plano de estudos com IA | Para membros de liga ativa, uma vez por mês, nos primeiros 7 dias, entregue por e-mail |

## Pátio

- Posts com votos positivos e negativos e comentários ordenados por curtidas.
- Ordenação "em alta": (votos positivos × 3 + comentários × 2) dividido por (horas desde a publicação + 2) elevado a
  1,5, o que favorece conversa recente sem enterrar posts com muito engajamento.
- Ordenações alternativas por mais novos e por mais votados.
