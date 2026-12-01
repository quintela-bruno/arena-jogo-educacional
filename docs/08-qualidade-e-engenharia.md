# 08 — Qualidade e engenharia

## Testes

O projeto partiu de teste manual guiado (roteiros de fluxos críticos sobre o ambiente Docker com dados de seed) e
chegou, em abril de 2026, a uma suíte automatizada:

| Suíte (Jest) | Casos | Foco |
|---|---|---|
| Pontuação | 50 | Cálculo da pontuação, constantes de XP e de proficiência, crédito de XP de jogador e de criador, streak, marcos de popularidade |
| Configuração | 28 | Estrutura da fonte única de regras e fórmula de nível |
| Autenticação | 15 | Middleware com token válido, ausente, expirado e inválido, e falha segura sem segredo configurado |
| Socket | 12 | Comportamento antes e depois da inicialização, difusão no feed e envio para a sala da liga |
| Badges | 9 | Concessão, verificação por evento e idempotência |
| Moedas | 9 | Crédito, débito e consulta de saldo |
| **Total** | **123** | |

- **Pre-commit hook** versionado roda a suíte e bloqueia o commit se algo falhar.
- **CI de pull request** (no pipeline padronizado) roda os testes e o build da imagem sem publicar.
- Roteiros manuais continuam para o que depende de IA e de navegador: ciclo completo do simulado com callback do
  n8n, autenticação, callbacks com segredo válido e inválido, desafio entre ligas.

## Repositório preparado para desenvolvimento com IA

O projeto foi desenvolvido com apoio do Claude Code, e o repositório foi estruturado para isso:

| Artefato | Conteúdo |
|---|---|
| `CLAUDE.md` | Memória do projeto: stack, estrutura, comandos, decisões de arquitetura com data e alternativas descartadas, regras que não podem ser quebradas, descobertas recentes e histórico de sessões |
| Regras de arquitetura | Camadas do backend, autenticação, sistema de XP, integração com n8n, frontend em modo duplo, banco |
| Regras de código | Nomenclatura, ordem de imports, SQL parametrizado e `WHERE` dinâmico, transações, soft delete, formato de resposta e de erro, escape antes de HTML |
| Regras de teste | Estratégia, dados de seed, roteiros críticos, meta de cobertura dos serviços |
| Agente revisor | Checklist de revisão: SQL, autenticação e posse, integridade de dados, formato de resposta, tratamento de erros |
| Agente de refatoração | Guia de refatoração segura com as inconsistências conhecidas e a ordem para resolvê-las |

O efeito prático: cada sessão de desenvolvimento começa com o mesmo contexto, e as regras críticas (livro-razão
imutável, SQL parametrizado, segredo nos webhooks, escape de HTML) são verificadas antes de qualquer mudança.

## Convenções

- Arquivos em kebab-case; funções públicas em camelCase com verbo; privadas com prefixo; constantes em caixa alta;
  tabelas e colunas em snake_case.
- Toda rota assíncrona com `try/catch`, log com prefixo do módulo e resposta de erro padronizada; violação de
  unicidade do Postgres vira 409, não 500.
- Posse verificada na própria consulta antes de editar ou excluir; o usuário vem sempre do token, nunca do corpo.
- Contadores desnormalizados atualizados na mesma transação da ação.
- Configuração de negócio só no arquivo de regras do backend; configuração de interface só no arquivo de
  configuração do frontend.

## Processo

- **Auditoria antes da implantação.** Duas auditorias de segurança (manual e automatizada) com relatório e placar (ver
  [06](06-seguranca-e-privacidade.md)).
- **Inconsistências registradas, não escondidas.** A análise inicial do repositório catalogou código morto, lógica
  duplicada e contadores fora de transação, com plano de correção no guia de refatoração.
- **Documentação por público.** Manual do jogo para quem joga e para o negócio; guias técnicos de arquitetura, banco,
  pontuação, badges, ligas, n8n, deploy e segurança para quem mantém; pedido de infraestrutura para o time de
  plataforma.
- **Protótipo antes do backend.** O frontend em modo *mock* permitiu validar telas e regras antes de existir API.
