# Decisões arquiteturais da Horalis

Este índice reúne as 14 decisões arquiteturais (ADRs) reconstruídas do histórico da Horalis, um SaaS de agendamento para clínicas, entre 2019 e 2023. As ADRs foram escritas depois dos fatos, a partir do código, do histórico do Git, dos documentos e das conversas guardadas em [`contexto/`](../../contexto/LEIA-ME.md).

## Como ler

- **Para saber o que vale hoje,** leia as ADRs com status `Accepted`. A `Superseded` foi substituída e fica como registro. A ADR-006 continua valendo com a emenda da ADR-014: o SMS passou de canal principal a fallback.
- **Para entender a evolução,** siga a linha do tempo. A numeração acompanha a data das decisões.
- **`Needs Input`** marca o que as fontes não respondem e diz qual informação falta.
- **Divergências entre fontes** têm seção própria na ADR, com a versão adotada e o motivo, ou a explicação de por que nenhuma foi adotada.

Para ler por assunto:

| Assunto | ADRs, na ordem sugerida |
|---|---|
| Base do sistema | 001, 002 |
| Isolamento dos dados das clínicas | 003, 012, 013 |
| Lembretes de consulta | 004, 005, 006, 014 |
| API do app do paciente | 007, 008 |
| Hospedagem, anexos e sessão | 009, 010, 011 |

## Linha do tempo

| Número | Título | Status | Data | Link |
|---|---|---|---|---|
| 001 | PostgreSQL como banco de dados relacional | Accepted | 2019-04-01 | [ADR-001](./ADR-001-postgresql-como-banco-relacional.md) |
| 002 | Monólito Laravel com telas em Blade | Accepted | 2019-04-02 | [ADR-002](./ADR-002-monolito-laravel-com-telas-em-blade.md) |
| 003 | Um schema por clínica | Superseded | 2019-04-02 | [ADR-003](./ADR-003-um-schema-por-clinica.md) |
| 004 | Fila no Redis com worker dedicado | Accepted | 2020-02-12 | [ADR-004](./ADR-004-fila-no-redis-com-worker-dedicado.md) |
| 005 | Interface CanalLembrete para os canais de lembrete | Accepted | 2020-03-10 | [ADR-005](./ADR-005-interface-canal-lembrete.md) |
| 006 | Lembretes por SMS com Twilio | Accepted | 2020-03-10 | [ADR-006](./ADR-006-lembretes-por-sms-com-twilio.md) |
| 007 | API REST com versão na URL | Accepted | 2021-02-17 | [ADR-007](./ADR-007-api-rest-com-versao-na-url.md) |
| 008 | Sanctum para autenticação da API | Accepted | 2021-02-17 | [ADR-008](./ADR-008-sanctum-para-autenticacao-da-api.md) |
| 009 | Migração da VPS para a AWS | Accepted | 2021-06-07 | [ADR-009](./ADR-009-migracao-da-vps-para-a-aws.md) |
| 010 | Anexos no S3 com URL temporária | Accepted | 2021-08-10 | [ADR-010](./ADR-010-anexos-no-s3-com-url-temporaria.md) |
| 011 | Sessão no Redis | Accepted | 2021-08-10 | [ADR-011](./ADR-011-sessao-no-redis.md) |
| 012 | Criptografia por campo de CPF e notas clínicas | Accepted | 2022-05-04 | [ADR-012](./ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md) |
| 013 | Schema único com tenant_id | Accepted | 2022-05-20 | [ADR-013](./ADR-013-schema-unico-com-tenant-id.md) |
| 014 | WhatsApp como canal principal com fallback para SMS | Accepted | 2023-09-12 | [ADR-014](./ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md) |

A data da ADR-009 é a do registro da migração no Slack. As fontes não dizem quando ela foi decidida.

## Relações entre as ADRs

Há uma seta para cada par de ADRs relacionadas. A seta sai da ADR que declara o termo: `ADR-013 supersedes ADR-003`, por exemplo. O inverso (`superseded by`, `amended by`) está nos metadados da outra ADR. As linhas tracejadas (`relates to`) valem nos dois sentidos. A ADR substituída tem borda tracejada.

```mermaid
flowchart TD
    A001["ADR-001<br/>PostgreSQL"]
    A002["ADR-002<br/>Monólito Laravel com Blade"]
    A003["ADR-003<br/>Um schema por clínica"]
    A004["ADR-004<br/>Fila no Redis"]
    A005["ADR-005<br/>Interface CanalLembrete"]
    A006["ADR-006<br/>SMS com Twilio"]
    A007["ADR-007<br/>API REST com versão na URL"]
    A008["ADR-008<br/>Sanctum na API"]
    A009["ADR-009<br/>Migração para a AWS"]
    A010["ADR-010<br/>Anexos no S3"]
    A011["ADR-011<br/>Sessão no Redis"]
    A012["ADR-012<br/>Criptografia por campo"]
    A013["ADR-013<br/>Schema único com tenant_id"]
    A014["ADR-014<br/>WhatsApp com fallback para SMS"]

    A013 -->|supersedes| A003
    A014 -->|amends| A006

    A003 -->|depends on| A001
    A006 -->|depends on| A005
    A007 -->|depends on| A002
    A008 -->|depends on| A007
    A011 -->|depends on| A004
    A013 -->|depends on| A012
    A014 -->|depends on| A005

    A003 -.->|relates to| A004
    A003 -.->|relates to| A008
    A004 -.->|relates to| A009
    A008 -.->|relates to| A013
    A009 -.->|relates to| A010
    A009 -.->|relates to| A011
    A010 -.->|relates to| A011

    classDef substituida stroke-dasharray: 5 5
    class A003 substituida
```

## Candidatos avaliados que não viraram ADR

Um candidato só vira ADR se atende aos três critérios. São eles:

- **Estrutural:** afeta a estrutura, os limites, as dependências ou os atributos arquiteturais do sistema.
- **Evidente:** há evidência de que uma decisão foi tomada, e não apenas uma implementação incidental.
- **Estável:** é uma escolha com impacto duradouro, e não um detalhe transitório.

| Candidato | Estrutural | Evidente | Estável |
|---|---|---|---|
| Busca de pacientes com Scout e Meilisearch | Sim | Sim | **Não** |
| Troca do php-cs-fixer pelo Pint | **Não** | Sim | Sim |
| Ajuste de timeout, tentativas e backoff dos jobs | **Não** | Sim | Sim |
| Upgrades de Laravel e PHP | **Não** | Sim | **Não** |
| Correção dos lembretes adiantados | **Não** | Sim | Sim |
| Scheduler em contêiner próprio | Sim | **Não** | Sim |
| Adoção do Sentry | Sim | **Não** | Sim |
| Eventos de mudança de status | Sim | **Não** | Sim |

### Busca de pacientes com Scout e Meilisearch

- **O que era:** um buscador à parte para achar pacientes mesmo com erro de digitação ou sem acento.
- **Evidência:** commits `a08461f` e `0494bd3` (2023-05-16) e `8629f57` (2023-05-18), revertidos em `a9de541`, `307e564` e `c99efbb` (2023-06-06); [`contexto/slack/geral.md`](../../contexto/slack/geral.md), linhas 65-82.
- **Estrutural: sim.** Acrescentava um serviço ao sistema e um índice a manter em dia com o banco.
- **Evidente: sim.** O Slack registra o pedido, o teste e o resultado.
- **Estável: não.** Foi combinado como teste de duas semanas ("é teste. duas semanas e a gente decide") e desfeito por inteiro.
- **Por que não é ADR:** a arquitetura voltou ao que era. O resultado foi "não compensou": mais um serviço para manter e pouca diferença no volume da época.

### Troca do php-cs-fixer pelo Pint

- **O que era:** a troca do formatador de código, com a reformatação de 120 arquivos.
- **Evidência:** commits `d179407` e `97ab0bf` (2023-01-10); [`contexto/slack/geral.md`](../../contexto/slack/geral.md), linhas 49-58.
- **Estrutural: não.** Muda o estilo do código, e não os componentes nem a comunicação entre eles.
- **Evidente: sim.** O Slack anuncia a troca e chama o Pint de "formatador oficial do laravel", mas não compara opções nem explica o motivo.
- **Estável: sim.** O `pint.json` continua no commit `683762f`.
- **Por que não é ADR:** é uma ferramenta de desenvolvimento. O número de arquivos alterados não a torna arquitetural.

### Ajuste de timeout, tentativas e backoff dos jobs

- **O que era:** novos limites de tempo e de tentativas para o job de lembrete e para o worker, depois de uma instabilidade do Twilio.
- **Evidência:** commit `83763e2` (2024-03-12); [`contexto/slack/arquitetura.md`](../../contexto/slack/arquitetura.md), linhas 162-169.
- **Estrutural: não.** A fila, o worker e o job continuam os mesmos; mudam só os limites de tempo, as tentativas e o intervalo entre elas.
- **Evidente: sim.** Thiago explica a causa: o worker interrompia o job antes do limite do próprio job, e ele voltava para a fila.
- **Estável: sim.** Os valores continuam no commit `683762f`.
- **Por que não é ADR:** é uma calibração da fila da [ADR-004](./ADR-004-fila-no-redis-com-worker-dedicado.md), que já registra o episódio como consequência.

### Upgrades de Laravel e PHP

- **O que era:** quatro atualizações de versão do framework e da linguagem, de Laravel 5.8 a Laravel 10.
- **Evidência:** commits `5f57d55` (2019-12-10), `2069974` (2021-01-12), `9cae2ef` (2022-09-13) e `40d1dc9` (2023-07-11); [`contexto/slack/arquitetura.md`](../../contexto/slack/arquitetura.md), linha 154, sobre o último.
- **Estrutural: não.** A aplicação continua um monólito Laravel com Blade.
- **Evidente: sim.** Os commits mostram as trocas, mas as fontes não registram motivos nem alternativas. Só o upgrade para o Laravel 10 aparece no Slack.
- **Estável: não.** Cada versão foi substituída pela seguinte; a escolha que permanece é a do framework.
- **Por que não é ADR:** é manutenção da escolha feita na [ADR-002](./ADR-002-monolito-laravel-com-telas-em-blade.md), que já lista os upgrades e as correções seguintes.

### Correção dos lembretes adiantados

- **O que era:** a correção do cálculo de horário que fazia os lembretes saírem 3 horas antes.
- **Evidência:** commit `81c9949` (2022-11-08); [`contexto/slack/geral.md`](../../contexto/slack/geral.md), linhas 25-37.
- **Estrutural: não.** Muda a consulta de um comando, que passa a usar o fuso de cada clínica.
- **Evidente: sim.** Juliana identifica a causa e descreve a correção no Slack.
- **Estável: sim.** O cálculo pelo fuso da clínica continua no commit `683762f`.
- **Por que não é ADR:** é a correção de um defeito, sem escolha entre alternativas. O caso está registrado como consequência na [ADR-013](./ADR-013-schema-unico-com-tenant-id.md).

### Scheduler em contêiner próprio

- **O que era:** um contêiner só para o agendador do Laravel, que dispara os lembretes.
- **Evidência:** commit `d93c79b` (2021-06-15), no `docker-compose.yml`.
- **Estrutural: sim.** Acrescenta um contêiner ao sistema.
- **Evidente: não.** Só há o commit. Nenhuma ata ou conversa registra a escolha, o motivo ou as alternativas.
- **Estável: sim.** O contêiner continua no commit `683762f`.
- **Por que não é ADR:** as fontes mostram a implementação, e não uma decisão. O contêiner está descrito no [HLD](../HLD.md).

### Adoção do Sentry

- **O que era:** o envio das exceções da aplicação a um serviço externo.
- **Evidência:** commits `2bc64ae` (2019-09-10), com a mensagem "sentry", e `4e03756` (2024-09-24), que atualiza a biblioteca.
- **Estrutural: sim.** Acrescenta uma dependência externa, embora de acoplamento pequeno.
- **Evidente: não.** O postmortem de 2022 mostra o Sentry em uso, mas nenhuma fonte registra quem o escolheu nem por quê.
- **Estável: sim.** Continua no commit `683762f`.
- **Por que não é ADR:** as fontes mostram o uso, e não uma decisão. O Sentry está descrito no [HLD](../HLD.md).

### Eventos de mudança de status

- **O que era:** um evento disparado quando o status do agendamento muda, com ações separadas para o log e para a lista de espera.
- **Evidência:** commits `8aad4ed` (2022-10-04), `9c5c3ab` (2022-10-06) e `3f24942` (2023-11-14).
- **Estrutural: sim.** Separa a mudança de status dos seus efeitos.
- **Evidente: não.** Só há os commits, sem registro de escolha, motivo ou alternativas.
- **Estável: sim.** O evento e as duas ações continuam no commit `683762f`.
- **Por que não é ADR:** as fontes mostram a implementação, e não uma decisão. O mecanismo está descrito no [HLD](../HLD.md).
