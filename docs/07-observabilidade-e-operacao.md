# 07 — Observabilidade e operação

## Saúde do serviço

- `GET /health` (com o alias `/healthcheck`, alinhado ao chart padrão do time de plataforma) responde status e
  horário; é usado pelas probes e pelo health check do ALB.
- **Startup probe** dá até 60 s para o pod subir (inclui o initContainer de migrations); **readiness** tira o pod do
  balanceamento quando falha; **liveness** reinicia o processo travado.
- Rolling update sem indisponibilidade (`maxUnavailable: 0`) e 30 s de encerramento gracioso.
- **Degradação graciosa:** se o Socket.IO ou o adapter Redis não subirem, a API continua respondendo e o tempo real cai
  para modo de instância única.

## Escala

- HPA por CPU (70%) e memória (80%), de 1 a 5 réplicas no overlay de produção.
- Banco serverless de 0,5 a 4 ACU, escalando com a carga e reduzindo quando ocioso.
- Adapter Redis mantém notificações e eventos coerentes entre réplicas.

## Monitoramento documentado

| Sinal | Limite |
|---|---|
| Conexões no Aurora | Acima de 80% do máximo |
| CPU do Aurora | Acima de 80% por 5 minutos |
| Saúde dos alvos no ALB | 3 falhas seguidas tiram o pod do balanceamento |

Logs: no projeto, mensagens com prefixo por módulo no console do contêiner; na implantação na AWS, engenheiros do time
de plataforma adotaram log estruturado e verificação de conexão com o banco no startup.

## Rotinas automáticas

| Rotina | Quando | O que faz |
|---|---|---|
| Ranking semanal | Domingo, 23:59 (n8n) | Consolida os 500 primeiros por XP, grava a posição da semana e dispara badges de ranking |
| Simulado automático | Agendado (n8n) | Cria simulados sem ação de usuário pelo endpoint de inicialização |
| Sincronização de segredos | A cada 1 h | External Secrets Operator atualiza os segredos no cluster |

## Tratamento de falhas nos fluxos de IA

- Todo fluxo de geração tem ramo de erro: valida campos obrigatórios (400), captura falha do agente, notifica o BFF
  com status de erro e responde 500 ao chamador.
- O BFF só aceita callback de simulado ainda pendente, o que torna a entrega idempotente.
- Execuções agendadas registram sucesso e erro em nós de log próprios, separados das execuções disparadas por
  webhook.

## Runbooks

| Situação | Procedimento |
|---|---|
| Subir o ambiente local | Copiar o modelo de variáveis, `docker compose up --build`, conferir o `/health` |
| Recarregar variáveis | Recriar o contêiner (reiniciar não relê o arquivo de ambiente) |
| Rodar uma migration à mão | Executar o arquivo SQL da migration no banco do ambiente |
| Testar um fluxo de IA sem ativá-lo | Apontar temporariamente o BFF para o webhook de teste do n8n, que executa uma vez |
| Levar fluxos para o ambiente da AWS | Importar os fluxos no n8n desse ambiente, configurar o segredo compartilhado nas credenciais e trocar as URLs de callback |
| Atualizar o frontend | Upload no S3 e invalidação do CloudFront (automatizado no pipeline) |
| Restaurar o banco | Backup contínuo do Aurora com retenção de 7 dias |
