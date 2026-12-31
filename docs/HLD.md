# HLD — Horalis

Este documento descreve a arquitetura da Horalis como ela está no commit `683762f`. A fonte é o código e a configuração do repositório. O que só aparece em documentos vem com a data da fonte.

Os termos usados ao longo do texto:

- **Fato:** o que o código ou a configuração mostram.
- **Limitação:** o que o sistema não faz ou restringe.
- **Risco:** o que pode acontecer por causa de um fato ou de uma limitação.

## 1. Objetivo técnico

A Horalis é um sistema de agendamento para clínicas (`composer.json`). O código atende a três objetivos:

- dar à equipe da clínica um painel web para agenda, pacientes, anexos e situação dos atendimentos;
- oferecer uma API para o app do paciente consultar horários, marcar, listar e cancelar;
- enviar lembretes das consultas das próximas 24 horas (`config/lembretes.php`).

Várias clínicas usam a mesma instalação e o mesmo banco. Os dados de cada uma são separados por `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).

## 2. Escopo e visão geral da arquitetura

O sistema é um monólito Laravel 10 em PHP 8.2, com as telas renderizadas no servidor em Blade ([ADR-002](adrs/ADR-002-monolito-laravel-com-telas-em-blade.md)). A mesma aplicação roda em três processos: atendimento web, worker de fila e agendador.

| No repositório | Fora do repositório |
|---|---|
| Painel web, API v1, worker, agendador, migrations, seeds e testes | App do paciente: o repositório só tem a API feita para ele |
| Ambiente local com Docker Compose | Infraestrutura de produção e pipeline de deploy |
| Clientes HTTP para a Meta e o Twilio | Contas e configuração na Meta, no Twilio e no Sentry |

## 3. Arquitetura geral

O diagrama mostra os sete contêineres do `docker-compose.yml` e os sistemas externos que o código chama.

```mermaid
flowchart LR
    equipe["Equipe da clínica<br/>(navegador)"]
    appmobile["App do paciente<br/>(fora do repositório)"]

    subgraph compose["Contêineres do docker-compose.yml"]
        nginx["nginx"]
        app["app<br/>PHP-FPM, Laravel"]
        worker["worker<br/>queue:work"]
        scheduler["scheduler<br/>schedule:work"]
        postgres[("postgres")]
        redis[("redis")]
        s3[("s3<br/>simulador local")]
    end

    meta["Meta<br/>WhatsApp Cloud API"]
    twilio["Twilio<br/>SMS"]
    sentry["Sentry<br/>(se houver DSN)"]

    equipe -->|HTTP| nginx
    appmobile -->|HTTP, JSON| nginx
    nginx -->|FastCGI 9000| app
    app -->|SQL 5432| postgres
    app -->|sessão e limite de requisições, 6379| redis
    app -->|API S3| s3
    equipe -->|URL temporária do anexo| s3
    scheduler -->|SQL 5432| postgres
    scheduler -->|publica jobs e travas, 6379| redis
    worker -->|consome jobs, 6379| redis
    worker -->|SQL 5432| postgres
    worker -->|HTTPS, JSON| meta
    worker -->|HTTPS, formulário| twilio
    app -.->|HTTPS| sentry
    worker -.->|HTTPS| sentry
    scheduler -.->|HTTPS| sentry
```

As chamadas à Meta e ao Twilio só acontecem quando `LEMBRETES_WHATSAPP_DRIVER` e `LEMBRETES_SMS_DRIVER` têm valor diferente de `log`. O padrão dos dois é `log`, que apenas escreve o lembrete no log (`config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php`).

O banco é o PostgreSQL ([ADR-001](adrs/ADR-001-postgresql-como-banco-relacional.md)). A fila fica no Redis e é consumida por um worker dedicado ([ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md)).

### Ambiente local e produção

O repositório define só o ambiente local. O contêiner `s3` é o simulador `adobe/s3mock`, e o endereço dele vem das variáveis `AWS_ENDPOINT` e `AWS_PUBLIC_ENDPOINT` (`.env.example`).

A produção não está versionada. Os documentos registram:

| Registro | Fonte e data |
|---|---|
| Hospedagem na AWS | [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md), 2021-06-07 |
| PostgreSQL no RDS, Redis no ElastiCache, duas instâncias da aplicação atrás de um balanceador e um contêiner de worker | `docs/postmortems/2022-04-12-deploy-travado.md`, 2022-04-14 |
| Atualização do RDS agendada | `contexto/slack/arquitetura.md`, linha 159, 2024-02-07 |

**Não confirmado:** se a produção atual ainda tem essa composição, quais versões usa e como o agendador roda nela.

## 4. Componentes

### Contêineres

| Contêiner | Imagem | Papel |
|---|---|---|
| `nginx` | `nginx:1.27.5-alpine` | Entrada HTTP; serve `public/` e repassa o PHP ao `app` |
| `app` | `docker/Dockerfile` (PHP 8.2 FPM) | Painel e API; ao iniciar, executa as migrations e o seed, que só grava em banco sem clínicas (`docker/entrypoint.sh`, `database/seeders/DatabaseSeeder.php`) |
| `worker` | A mesma do `app` | `queue:work redis` nas filas `notificacoes` e `default` |
| `scheduler` | A mesma do `app` | `schedule:work`, que dispara `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | `postgres:16.15-alpine` | Dados da aplicação |
| `redis` | `redis:7.2.16-alpine` | Fila, cache, travas e sessão |
| `s3` | `adobe/s3mock:4.7.0` | Simula o S3 no ambiente local |

### Módulos da aplicação

| Módulo | Caminho | Papel |
|---|---|---|
| Painel | `app/Http/Controllers/`, `resources/views/` | Login, agenda, agendamentos, pacientes, anexos, profissionais e lista de espera |
| API v1 | `app/Http/Controllers/Api/V1/` | Token, horários e agendamentos do paciente |
| Clínicas | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Define a clínica da requisição e filtra as consultas por `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflitos, bloqueios e feriados |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)) |
| Lembretes | `app/Lembretes/`, `app/Jobs/EnviarLembreteAgendamento.php` | Interface de canal ([ADR-005](adrs/ADR-005-interface-canal-lembrete.md)), WhatsApp como canal principal ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)) e SMS como alternativa ([ADR-006](adrs/ADR-006-lembretes-por-sms-com-twilio.md)) |
| Eventos de status | `app/Events/`, `app/Listeners/` | Ao mudar o status, grava log; se for cancelamento, marca a lista de espera. Tudo na mesma execução |
| Criptografia | `app/Criptografia/HashCpf.php`, casts nos models | CPF e notas clínicas ([ADR-012](adrs/ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md)) |
| Comandos | `app/Console/Commands/` | `lembretes:enfileirar`, `relatorios:faltas` e `pacientes:criptografar` |

## 5. Fluxo de requisição

### 5.1 Agenda no painel

1. O navegador pede `GET /agenda`. O nginx repassa ao `app` por FastCGI.
2. O middleware `auth` identifica o usuário pela sessão, guardada no Redis ([ADR-011](adrs/ADR-011-sessao-no-redis.md)). Sem login, redireciona para `/login`.
3. O middleware `tenant` busca a clínica do usuário e a define no contexto. Se ela não existir, responde 403.
4. `AgendaController` consulta os agendamentos do dia, com paciente, profissional, serviço e anexos. O escopo global acrescenta o filtro por `tenant_id`.
5. O servidor devolve o HTML da view `agenda/index`.

### 5.2 Agendamento pela API

1. O cliente envia `POST /api/v1/agendamentos` com o token no cabeçalho `Authorization`.
2. O `auth:sanctum` ([ADR-008](adrs/ADR-008-sanctum-para-autenticacao-da-api.md)) valida o token. Depois vêm o limite de 60 requisições por minuto, contado por usuário, e o middleware `tenant`. A clínica vem do paciente dono do token.
3. O controller valida os dados, busca o serviço e calcula o fim pela duração.
4. Dentro de uma transação, trava a linha do profissional (`lockForUpdate`) e confere os conflitos.
5. Se o horário já foi ocupado, responde 409. Se está fora da agenda do profissional, responde 422.
6. Caso contrário, grava o agendamento e responde 201. Com `reagendar_de`, cancela o anterior na mesma transação.

### 5.3 Lembretes

O diagrama mostra o envio com os dois canais configurados. Com o driver `log`, que é o padrão, as chamadas à Meta e ao Twilio viram registros no log.

```mermaid
sequenceDiagram
    participant S as scheduler
    participant P as postgres
    participant R as redis
    participant W as worker
    participant M as Meta
    participant T as Twilio

    S->>P: a cada 10 min, agendamentos das próximas 24 h, por clínica
    S->>R: trava por agendamento (1 h) e publica o job
    W->>R: consome a fila notificacoes
    W->>P: carrega o agendamento
    alt paciente aceita WhatsApp e tem telefone
        W->>M: envia o template
    end
    opt sem aceite ou erro na chamada
        W->>T: envia o SMS
    end
    W->>P: grava lembrete_enviado_em
```

Só entram agendamentos com status `agendado` ou `confirmado` e sem lembrete enviado. O horário usa o fuso de cada clínica. Se nenhum canal enviar, o job falha e é tentado até três vezes no total, com esperas de 30 e 120 segundos.

## 6. Modelo de dados

Todas as clínicas usam o mesmo schema do PostgreSQL, separadas por `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "sem chave estrangeira"
    tenants |o--o{ profissionais : tem
    tenants |o--o{ servicos : tem
    tenants |o--o{ pacientes : tem
    tenants |o--o{ agendamentos : tem
    tenants ||--o{ lista_espera : tem
    profissionais ||--o{ disponibilidades : atende
    profissionais |o--o{ bloqueios : bloqueia
    pacientes ||--o{ agendamentos : marca
    profissionais ||--o{ agendamentos : realiza
    servicos ||--o{ agendamentos : define
    agendamentos ||--o{ anexos : possui
    pacientes ||--o{ lista_espera : espera
    profissionais |o--o{ lista_espera : "opcional"
    servicos |o--o{ lista_espera : "opcional"
    pacientes ||--o{ personal_access_tokens : "polimórfica"
```

`disponibilidades`, `bloqueios` e `anexos` também têm `tenant_id`; o diagrama omite essas ligações para facilitar a leitura.

| Tabela | Conteúdo | Pontos relevantes |
|---|---|---|
| `tenants` | Clínicas | `slug` único; fuso horário |
| `users` | Equipe da clínica | `email` único em toda a instalação; `tenant_id` obrigatório, sem chave estrangeira |
| `profissionais`, `servicos` | Cadastros | Serviço define a duração |
| `disponibilidades` | Faixas semanais de atendimento | Por profissional |
| `bloqueios` | Dias bloqueados | Sem profissional, vale para a clínica toda |
| `pacientes` | Pacientes | E-mail único por clínica; `cpf` criptografado; `cpf_hash` indexado; `aceita_whatsapp` |
| `agendamentos` | Consultas | `notas_clinicas` criptografadas; `convenio` e `link_teleconsulta` opcionais, e o link vai no texto do lembrete; `lembrete_enviado_em`; índice por profissional e início |
| `anexos` | Dados dos arquivos | O arquivo fica no S3 |
| `lista_espera` | Pedidos de encaixe | `avisado_em` |
| `personal_access_tokens` | Tokens da API | Ligados ao paciente |
| `failed_jobs`, `password_resets` | Apoio do framework | `password_resets` não é usada por nenhuma rota |

O `tenant_id` é obrigatório em `users` e `lista_espera` e aceita nulo nas outras sete tabelas da clínica. O status do agendamento é um texto com cinco valores definidos no código: `agendado`, `confirmado`, `cancelado`, `faltou` e `realizado`.

## 7. Interfaces públicas

### API do app do paciente

A versão fica na URL ([ADR-007](adrs/ADR-007-api-rest-com-versao-na-url.md)). Rotas em `routes/api.php`:

| Rota | Autenticação | Função |
|---|---|---|
| `POST /api/v1/auth/token` | Nenhuma | Troca e-mail, senha e clínica por um token |
| `GET /api/v1/horarios` | Token | Horários livres por profissional, serviço e data |
| `GET /api/v1/agendamentos` | Token | Agendamentos do paciente, 20 por página |
| `POST /api/v1/agendamentos` | Token | Marca ou reagenda |
| `DELETE /api/v1/agendamentos/{id}` | Token | Cancela |

### Painel e verificação

Rotas em `routes/web.php`. Exceto `/health` e `/login`, todas exigem usuário logado.

| Rota | Função |
|---|---|
| `GET /health` | Responde `{"status":"ok"}` |
| `GET /login`, `POST /login`, `POST /logout` | Entrada, por e-mail e senha, e saída |
| `GET /` | Redireciona para `/agenda` |
| `GET /agenda` | Agenda do dia, com filtro por profissional |
| `GET /agendamentos/novo`, `POST /agendamentos` | Formulário e criação de agendamento |
| `PATCH /agendamentos/{id}/status` | Muda o status |
| `POST /agendamentos/{id}/anexos` | Envia um anexo |
| `GET /anexos/{id}` | Redireciona para a URL temporária do arquivo |
| `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}` | Lista, busca por CPF e ficha |
| `POST /pacientes` | Cadastra um paciente |
| `GET /profissionais` | Profissionais e faixas de atendimento |
| `GET /lista-espera` | Lista de espera |

### Serviços externos chamados

| Serviço | Chamada | Limite |
|---|---|---|
| WhatsApp Cloud API | `POST graph.facebook.com/{versão}/{número}/messages`, com template | 10 s |
| Twilio | `POST api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json` | 10 s |

O código não recebe webhooks nem publica uma especificação OpenAPI.

## 8. Escalabilidade

**Implementado:**

- sessão no Redis ([ADR-011](adrs/ADR-011-sessao-no-redis.md)) e anexos no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)), sem depender do disco de uma instância;
- envio de lembretes em fila, fora do atendimento web ([ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md));
- paginação na lista de pacientes e nos agendamentos da API;
- índices por clínica e por profissional e início.

**Limitações:**

- a tela de novo agendamento carrega todos os pacientes da clínica (`app/Http/Controllers/AgendamentoController.php`);
- `lembretes:enfileirar` percorre as clínicas uma a uma.

**Não confirmado:** escala automática, réplicas do banco, número atual de instâncias e de workers, volume atual e resultados de teste de carga.

## 9. Segurança

**Implementado:**

| Mecanismo | Onde |
|---|---|
| Login do painel por sessão, renovada a cada login | `app/Http/Controllers/Auth/LoginController.php` |
| Token do Sanctum na API ([ADR-008](adrs/ADR-008-sanctum-para-autenticacao-da-api.md)) | `routes/api.php` |
| Senhas gravadas com hash | `app/Models/User.php`, `app/Models/Paciente.php` |
| Proteção CSRF no painel | `app/Http/Kernel.php` |
| Filtro por clínica nas requisições autenticadas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) | `app/Tenancy/TenantScope.php` |
| CPF e notas clínicas criptografados; busca de CPF por hash com chave ([ADR-012](adrs/ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md)) | `app/Models/`, `app/Criptografia/HashCpf.php` |
| Anexos por URL temporária de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)) | `app/Anexos/ArmazenamentoAnexos.php` |
| Limite de 60 requisições por minuto na API: por usuário nas rotas com token e por IP em `POST /api/v1/auth/token` | `app/Providers/RouteServiceProvider.php` |

**Não confirmado:** HTTPS na entrada, bloqueio de acesso público e criptografia do bucket de produção, guarda e troca das chaves, criptografia em repouso, backup e auditoria de acesso.

## 10. Observabilidade

**Implementado:**

- logs da aplicação, com canal definido por `LOG_CHANNEL`; o `.env.example` usa `stderr`;
- log de cada mudança de status, com clínica, status anterior e novo e id de quem está autenticado (`app/Listeners/RegistrarMudancaDeStatus.php`);
- aviso no log quando um canal de lembrete falha (`app/Lembretes/CanalComFallback.php`);
- envio de exceções ao Sentry quando há DSN (`app/Exceptions/Handler.php`, `config/sentry.php`);
- jobs que esgotam as tentativas em `failed_jobs`;
- rota `/health`.

**Não confirmado:** métricas, painéis, alertas, tempo de guarda dos logs e quem os acompanha. O postmortem de 2022 previa um alerta no Sentry, mas o repositório não mostra se foi criado.

## 11. Riscos e limitações

### Limitações

| Limitação | Evidência |
|---|---|
| Não há teste de isolamento entre clínicas para o job de lembrete | `tests/Feature/Lembretes/`, `tests/Feature/Tenancy/` |
| A lista de espera só recebe a marca `avisado_em` e um log; ninguém é avisado | `app/Listeners/AvisarListaEspera.php` |
| Os feriados móveis cadastrados vão só até 2020 | `config/feriados.php` |
| Uma falha de entrega informada depois pela Meta não é tratada; só o erro na chamada leva ao SMS | `app/Lembretes/Canais/WhatsAppCloud.php` |
| `/health` não testa o banco nem o Redis | `routes/web.php` |
| Não há telas para cadastrar clínicas, usuários, profissionais, serviços, faixas de atendimento, bloqueios ou lista de espera | `routes/web.php` |
| A API exige `profissional_id` e `servico_id`, mas nenhuma rota lista os disponíveis | `routes/api.php` |
| Não há recuperação de senha; a configuração cita `password_reset_tokens`, e a migration cria `password_resets` | `config/auth.php`, `database/migrations/2014_10_12_100000_create_password_resets_table.php` |
| CORS aceita qualquer origem, sem credenciais | `config/cors.php` |
| O log de mudança de status não distingue se `usuario_id` é de um usuário do painel ou de um paciente da API | `app/Listeners/RegistrarMudancaDeStatus.php` |

### Riscos

| Risco | Causa | Evidência |
|---|---|---|
| Consulta trazer dados de outra clínica | O filtro só age com clínica no contexto; o job e os comandos não a definem | `app/Tenancy/TenantScope.php` |
| Registro ficar sem clínica | `tenant_id` aceita nulo em sete tabelas | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` |
| Usuário acessar o que não deveria pelo papel | O papel é exibido na tela, mas não restringe rotas; as notas clínicas aparecem na ficha para qualquer usuário da clínica | `app/Models/User.php`, `resources/views/pacientes/show.blade.php` |
| Token continuar válido depois de perdido | Não há expiração nem rota de revogação, e cada login cria um novo | `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php` |
| Tentativas repetidas de senha no painel | O login do painel não tem limite | `app/Http/Controllers/Auth/LoginController.php` |
| Clientes dividirem o mesmo limite por IP em `POST /api/v1/auth/token`, se houver um balanceador na frente | Nenhum proxy confiável está configurado | `app/Http/Middleware/TrustProxies.php` |
| Dois agendamentos no mesmo horário | O painel confere o conflito sem transação nem trava, e o banco não impede a sobreposição | `app/Http/Controllers/AgendamentoController.php` |
| Agendamento fora do horário de atendimento | O painel não confere as faixas do profissional | `app/Http/Controllers/AgendamentoController.php` |
| Cancelado reativado sobre outro agendamento | Qualquer status pode virar outro, sem nova checagem | `app/Models/Agendamento.php` |
| Paciente duplicado com o mesmo CPF | A checagem é só na aplicação; o índice de `cpf_hash` não é único | `app/Http/Controllers/PacienteController.php` |
| Lembrete repetir a tentativa a cada hora | Se todos os canais falham, `lembrete_enviado_em` fica vazio e a trava expira em 1 hora | `app/Console/Commands/EnfileirarLembretes.php` |
| Lembrete marcado como enviado sem ter saído, com telefone e mensagem no log | Com o driver `log`, padrão dos dois canais | `app/Lembretes/Canais/LogCanal.php`, `config/lembretes.php` |

## 12. Referências

- **Contêineres e configuração:** `docker-compose.yml`, `docker/`, `.env.example`, `config/`, `composer.json`, `composer.lock`
- **Código:** `app/`, `routes/`, `database/migrations/`, `resources/views/`, `tests/`
- **Produção documentada:** `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/arquitetura.md`
- **Decisões:** [índice das ADRs](adrs/README.md)

## Confirmação e limites

**Confirmado no código:** contêineres, rotas, fluxos, modelo de dados, integrações e os mecanismos listados como implementados.

**Não pôde ser confirmado:** a composição atual da produção e os itens marcados como "Não confirmado" nas seções 3, 8, 9 e 10.

**Limites desta documentação:** ela vem da leitura do código. A aplicação e os testes não foram executados. O comportamento do app do paciente não é descrito, porque o código dele não está no repositório.
