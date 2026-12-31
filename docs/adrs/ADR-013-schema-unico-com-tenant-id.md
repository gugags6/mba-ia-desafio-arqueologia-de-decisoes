# ADR-013: Schema único com tenant_id

- **Status:** Accepted
- **Data:** 2022-05-20
- **supersedes:** [ADR-003: Um schema por clínica](./ADR-003-um-schema-por-clinica.md)
- **depends on:** [ADR-012: Criptografia por campo de CPF e notas clínicas](./ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md)
- **relates to:** [ADR-008: Sanctum para autenticação da API](./ADR-008-sanctum-para-autenticacao-da-api.md)

## Contexto

Desde 2019 cada clínica tinha o seu schema no mesmo banco (ADR-003). Naquele ano, o banco único com uma coluna de clínica tinha sido descartado pelo risco de uma consulta sem filtro expor outra clínica (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3).

Em 2022-04-12, o `tenants:migrate` levou 5h30 para passar por 380 schemas, e clínicas ainda não migradas receberam erro 500 (`docs/postmortems/2022-04-12-deploy-travado.md`). O postmortem atribui o incidente a três fatores combinados: migration por schema em sequência, código novo publicado antes do fim da migration e release em horário comercial.

A reunião de 2022-05-20 fixou dois problemas que qualquer opção precisava resolver (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 14-17): o tempo de migration cresce com o número de clínicas (380, com previsão comercial de passar de 600 até o fim de 2023), e o deploy tem um estado misto entre clínicas. A unificação ficou condicionada à criptografia de CPF e notas clínicas pedida pela DPO (ata, linhas 64-70; ADR-012).

## Opções consideradas

1. **Manter um schema por clínica, com migrations em paralelo.** No protótipo de Juliana, em cópia do banco, 8 processos reduziriam o tempo para perto de 50 minutos. Descartada porque só reduz o tempo: ele continua crescendo, o estado misto permanece e o paralelismo é limitado pela carga do banco (ata, linhas 23-27).
2. **Um banco por clínica.** Levantada por Thiago "por completude". Descartada porque piora a migração e complica o custo e a gestão de conexões (linhas 29-33).
3. **Schema único com Row Level Security (RLS).** Trazida por Beatriz. Descartada pelo conflito com o pool de conexões e porque ninguém do time dominava RLS. Rafael registrou que pode ser revisitada (linhas 35-44).
4. **Schema único com `tenant_id` e escopo global na aplicação** (escolhida). Proposta de Rafael e Marcos (linhas 46-55).

## Decisão

Guardar os dados de todas as clínicas num schema único, com a coluna `tenant_id` nas tabelas da clínica e um escopo global na aplicação que filtra por ela.

O motivo registrado é o deploy: a migration passa a rodar uma só vez, qualquer que seja o número de clínicas, e deixa de haver estado misto (ata, linha 55).

O desenho previsto na ata (linhas 50-53) tem uma trait nos models (`BelongsToTenant`), que filtra e preenche o `tenant_id`, um middleware que identifica a clínica e o fim do `tenants:migrate`.

### Execução

| Data | Registro |
|---|---|
| 2022-06-07 | `396964c`, de Rafael: contexto de clínica, escopo global e trait nos models |
| 2022-06-08 | `e75b0d0`, de Rafael: middleware `IdentificarTenant` |
| 2022-06-09 | `08fab1a`, de Marcos: tabelas da clínica no `public`, com `tenant_id` |
| 2022-06-14 | `f60eb60`, de Rafael: comando `tenancy:unificar-schemas`, que copia os dados dos schemas |
| 2022-06-21 | `f61f605`, de Marcos: testes de isolamento entre clínicas |
| 2022-06-27 | Thiago registra: "janela de sábado concluída, contagens batendo em todas as tabelas" (`contexto/slack/arquitetura.md`, linha 147). Por inferência, é a janela da unificação, em 2022-06-25 |
| 2022-06-28 | `827b1b7`, de Rafael: remove o schema por clínica e o `tenants:migrate` |
| 2022-07-12 | `9356b12`, de Beatriz: a API passa a identificar a clínica pelo dono do token, em vez do cabeçalho `X-Clinica` |
| 2022-08-09 | `d7a7363`, de Thiago: remove o comando de cópia, já executado |

A ata pedia que os dados existentes de CPF e notas clínicas fossem convertidos para o formato criptografado em todos os schemas antes de unificar (linha 70). **Confirmação de que a conversão terminou antes da unificação: Needs Input.** As fontes consultadas não a registram (ver ADR-012).

## Consequências

As vantagens e os riscos previstos na ata, a queda da conta e a causa dos lembretes adiantados estão nas fontes. Nos demais itens, a classificação é inferência.

### Positivas

- **Migration única e fim do estado misto (previsto).** É a vantagem prevista na ata (linha 55), não um resultado medido. **Tempo de deploy depois da unificação: Needs Input.**
- **A conta de infraestrutura caiu (relato).** Em 2023-10-17, Thiago escreveu: "sim, a conta caiu bastante depois disso" (`contexto/slack/geral.md`, linha 104). A ata previa o efeito: menos conexões e metadados e, provavelmente, uma instância de RDS menor (linha 62). As fontes não medem quanto da queda vem da unificação.

### Negativas

- **Uma consulta que fuja do escopo pode trazer dados de outra clínica.** A ata cita SQL cru, `DB::table` e `withoutGlobalScopes`, e define como mitigação testes de isolamento e revisão obrigatória desses usos (linha 59). `f61f605` trouxe testes do painel e dos models, e `9356b12`, um da API. Não foi encontrado teste de isolamento para o job, que a ata também pedia (linha 83). A DPO também havia recomendado testes de isolamento (e-mail, linha 31).
- **A separação física deixa de existir.** Isso aumenta o peso dos dados sensíveis em texto claro (ata, linha 60), e a mitigação foi a criptografia por campo (ADR-012).
- **Lembretes saíram 3 horas adiantados.** O problema foi relatado em 2022-11-08. Juliana confirmou que ele veio da reescrita do comando na unificação: a consulta passou a comparar o horário em UTC (`contexto/slack/geral.md`, linhas 25-33). Foi corrigido no mesmo dia (linha 37; `81c9949`).
- **Os tokens do app não foram copiados (leitura de código).** O comando de `f60eb60` avisa: "Os tokens do app não são copiados: os pacientes vão precisar entrar de novo." **Efeito sobre os pacientes: Needs Input.** As fontes não o registram.

## Divergências entre fontes

### O motivo da unificação

| Fonte | Versão |
|---|---|
| Ata de 2022-05-20, linha 62 | A economia "**Não foi motivo da escolha**"; "o motivo é o deploy" |
| Helena, 2023-10-17 (`contexto/slack/geral.md`, linha 103) | "a unificação do banco foi pra economizar no RDS" |

Thiago respondeu "sim, a conta caiu bastante depois disso" (linha 104). Por interpretação, a resposta confirma a queda, e não o motivo.

**Versão adotada:** a da ata, registro da própria reunião, contemporâneo à decisão. A economia entra como efeito.

### O que os jobs carregam

| Fonte | Versão |
|---|---|
| Ata de 2022-05-20, linhas 52 e 81 | "os jobs carregam o `tenant_id` no payload" |
| Código desde `827b1b7` (2022-06-28) | O job `EnviarLembreteAgendamento` deixa de receber o id da clínica e passa a receber só o id do agendamento |

Sobre o que foi feito, vale o código. A clínica é obtida a partir do agendamento carregado.

**Por que o job deixou de carregar o `tenant_id`: Needs Input.**

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3 | 2019-04-02 | Schema por clínica e descarte do banco único |
| `docs/postmortems/2022-04-12-deploy-travado.md` | 2022-04-14 | Incidente, números e três fatores |
| `contexto/emails/2022-05-03-dpo-criptografia.md`, linhas 14-31 | 2022-05-03 | Condição para unificar e testes de isolamento |
| `contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 10-86 | 2022-05-20 | Problemas, opções, decisão, riscos e condição |
| Commits `396964c`, `e75b0d0`, `08fab1a` | 2022-06-07 a 2022-06-09 | Escopo, middleware e `tenant_id` |
| Commits `f60eb60`, `f61f605` | 2022-06-14 e 2022-06-21 | Cópia dos dados, aviso dos tokens e testes |
| `contexto/slack/arquitetura.md`, linha 147 | 2022-06-27 | Janela concluída |
| Commits `827b1b7`, `9356b12`, `d7a7363` | 2022-06-28 a 2022-08-09 | Remoção dos schemas, API e comando de cópia |
| `contexto/slack/geral.md`, linhas 25-37; commit `81c9949` | 2022-11-08 | Lembretes adiantados e correção |
| `contexto/slack/geral.md`, linhas 103-104 | 2023-10-17 | Queda da conta e versão sobre o motivo |
| `app/Tenancy/BelongsToTenant.php:13-19`; `app/Tenancy/TenantScope.php:16` | Estado em `683762f` | Escopo e preenchimento do `tenant_id` |
| `app/Jobs/EnviarLembreteAgendamento.php:23-30` | Estado em `683762f` | Payload do job |
| `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | Estado em `683762f` | Tabelas com `tenant_id` |
