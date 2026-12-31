# ADR-004: Fila no Redis com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **relates to:** [ADR-003: Um schema por clínica](./ADR-003-um-schema-por-clinica.md)
- **relates to:** [ADR-009: Migração da VPS para a AWS](./ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto

Desde junho de 2019, um comando agendado no cron a cada 10 minutos buscava os atendimentos das 24 horas seguintes e enviava os lembretes por e-mail, um a um, de forma síncrona (`contexto/slack/arquitetura.md`, 2019-06-03; commit `2187466`). Na época, Rafael Lima registrou: "por enquanto síncrono mesmo, são 3 clínicas".

Em 2020-02-11, Marcos Teixeira relatou que a Clínica Movimento reclamava de pacientes que recebiam o lembrete duas vezes, às vezes três, e que a execução da véspera, às 18h, tinha levado 14 minutos. Como o cron chamava o comando a cada 10 minutos, uma execução começava antes de a anterior acabar e as duas pegavam os mesmos agendamentos. Juliana Prado apontou o envio síncrono, com uma conexão SMTP por e-mail, e a lentidão do SMTP da VPS à tarde (mesmo arquivo, 2020-02-11).

Esta ADR trata somente de como processar os envios de lembrete.

## Opções consideradas

1. **Só impedir execuções sobrepostas do comando (`withoutOverlapping`), como paliativo.** Não adotada sozinha: segundo Juliana, a execução seguinte seria pulada e os lembretes atrasariam; "resolve a duplicação, não o tempo". A proteção entrou junto com a fila.
2. **Fila no banco de dados (driver `database`).** Era a mais fácil, sem serviço novo. Rafael não a quis: o worker faria polling e lock na tabela `jobs` o tempo todo, o que pesaria no Postgres, já apertado na VPS à tarde. Havia ainda a dúvida sobre em qual schema a tabela ficaria.
3. **Fila no Amazon SQS.** Não adotada: o time não estava na AWS, e Rafael não abriria conta só para ter fila, mas registrou que "se um dia a gente for pra lá a gente revê".
4. **Fila no Redis com worker separado** (escolhida). Exigia subir um Redis na VPS. Ao apoiar a escolha, Juliana disse que o Redis "é leve".

**Revisão do SQS: Needs Input.** A migração para a AWS terminou antes de 2021-06-07, com "aplicação e worker rodando lá" e uso de ElastiCache (`contexto/slack/arquitetura.md`). Nas fontes consultadas, não há registro de que o SQS tenha sido reavaliado.

## Decisão

Processar os lembretes por uma fila no Redis, consumida por um worker dedicado. Nas palavras de Rafael, em 2020-02-12: "fechado: redis + worker dedicado".

O comando passa a apenas selecionar o que precisa sair e a despachar um job por lembrete, em uma fila de notificações separada da padrão, porque haveria "outras coisas lá". Na mesma conversa, o time combinou uma trava no cache, por agendamento, para não despachar o mesmo lembrete duas vezes se o worker atrasasse.

A implementação veio nos commits seguintes:

| Commit | Data e hora (-03:00) | Conteúdo |
|---|---|---|
| `e4cf1d5` | 2020-02-12 15:20 | Redis e worker no `docker-compose.yml`; configuração do supervisor para a VPS; reinício das filas no script de deploy |
| `2fb26b9` | 2020-02-13 10:45 | Job de envio e Redis como conexão padrão de fila |
| `d79772d` | 2020-02-17 16:10 | O comando passa a enfileirar, com `withoutOverlapping` no agendamento |
| `6252025` | 2020-02-19 11:25 | Tabela de jobs com falha |
| `8142e75` | 2020-02-27 14:50 | Trava por agendamento no cache, com validade de uma hora |

A trava entrou 15 dias depois da decisão. Nessa data, o padrão de cache no repositório era em arquivo; ele passou a ser Redis em `4e96d46` (2021-08-17).

## Consequências

Nos itens negativos e no reprocessamento de 2022, os fatos têm fonte, mas a ligação com esta decisão é inferência.

### Positivas

- **Comando rápido.** Em 2020-02-17, Juliana registrou que o enfileiramento rodava em 3 segundos. O número mede o enfileiramento, não a entrega dos lembretes.
- **Sem reclamação de duplicado no primeiro dia.** Em 2020-02-18 às 09:05, Marcos registrou: "nenhuma reclamação de duplicado desde ontem". O registro não cobre o período posterior. O `withoutOverlapping` entrou no mesmo commit (`d79772d`), então o resultado não pode ser atribuído só à fila.
- **Reprocessamento em incidente.** No incidente de 2022-04-12, os jobs de lembrete ficaram no Redis, e parte deles foi reprocessada à tarde (`docs/postmortems/2022-04-12-deploy-travado.md`, "Impacto" e "O que funcionou").

### Negativas

- **Mais componentes para operar.** Passaram a existir um serviço Redis, um processo worker e o reinício das filas no deploy (`e4cf1d5`).
- **Ajuste de tempos e tentativas.** Em 2024-03-12, com o provedor de SMS instável, Thiago Fonseca viu jobs presos e alguns repetidos. Ele atribuiu o problema ao tempo limite do job (120 s) maior que o do worker (60 s): o job era interrompido e voltava para a fila, às vezes com o SMS já enviado. O ajuste está em `83763e2`. Em 2024-03-13, ele registrou: "nenhum job preso desde ontem".
- **Worker no deploy.** No incidente de 2022-04-12, o worker foi pausado manualmente às 13h20 e religado às 15h50. O postmortem registra que não havia procedimento para pausá-lo em deploy com migration. A causa raiz apontada não é a fila.

## Divergências entre fontes

### Quando a fila entrou no ar

| Fonte | Versão |
|---|---|
| Slack, 2020-02-17 09:40 e 11:20 | "fila no ar"; "o enfileirar tá rodando em 3 segundos agora" |
| Commit `d79772d`, 2020-02-17 16:10 | A troca do comando de envio pelo de enfileiramento é registrada depois das duas mensagens |

**Horário efetivo: Needs Input.** Falta um registro do deploy. Nenhuma das versões é adotada.

### Como o worker rodava na VPS

| Fonte | Versão |
|---|---|
| Slack, 2020-02-17 09:40 | Worker "no container `worker`, com supervisor reiniciando se cair" |
| `scripts/supervisor/horalis-worker.conf` em `e4cf1d5` | O supervisor executa o PHP direto em `/var/www/horalis`, na VPS, sem referência a container |

O `docker-compose.yml` do mesmo commit também define um serviço `worker`. **Forma de execução em produção: Needs Input.** Falta a configuração que estava no servidor. Nenhuma das versões é adotada.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/slack/arquitetura.md` | 2019-06-03 | Envio síncrono inicial |
| Commit `2187466` (`app/Console/Commands/EnviarLembretes.php`, `app/Console/Kernel.php`) | 2019-06-04 | Código anterior e agendamento a cada 10 minutos |
| `contexto/slack/arquitetura.md` | 2020-02-11 | Problema, causa e paliativo |
| `contexto/slack/arquitetura.md` | 2020-02-12 | Data, opções, motivos, decisão e trava |
| Commit `e4cf1d5` (`docker-compose.yml`, `scripts/supervisor/horalis-worker.conf`, `scripts/deploy.sh`) | 2020-02-12 | Redis, worker e operação |
| Commit `2fb26b9` (`app/Jobs/EnviarLembreteAgendamento.php`, `config/queue.php`) | 2020-02-13 | Job e conexão de fila |
| Commit `d79772d` (`app/Console/Commands/EnfileirarLembretes.php`) | 2020-02-17 | Enfileiramento e `withoutOverlapping` |
| Commits `6252025` e `8142e75` | 2020-02-19 e 2020-02-27 | Jobs com falha e trava |
| `contexto/slack/arquitetura.md` | 2020-02-17 e 2020-02-18 | Entrada no ar e primeiros resultados |
| `contexto/slack/arquitetura.md` | 2021-06-07 | Migração para a AWS |
| Commit `4e96d46` (`config/cache.php`, `.env.example`) | 2021-08-17 | Padrão de cache em Redis |
| `docs/postmortems/2022-04-12-deploy-travado.md` | 2022-04-14 | Reprocessamento e comportamento do worker no incidente |
| `contexto/slack/arquitetura.md` e commit `83763e2` | 2024-03-12 e 2024-03-13 | Problema de tempos, ajuste e resultado |

No estado `683762f`, o serviço `worker` está em `docker-compose.yml:40-42`, a conexão padrão de fila em `config/queue.php:16` e o job em `app/Jobs/EnviarLembreteAgendamento.php`. O script de deploy e a configuração do supervisor foram removidos em `cad4e26` e existem no histórico.
