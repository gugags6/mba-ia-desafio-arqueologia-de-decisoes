# ADR-007: API REST com versão na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **depends on:** [ADR-002: Monólito Laravel com telas em Blade](./ADR-002-monolito-laravel-com-telas-em-blade.md)

## Contexto

Em 2021-02-17, Rafael Lima registrou que ele e Beatriz Nogueira tinham fechado o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Beatriz observou que precisaria de uma API, já que o sistema era todo em Blade, e Rafael respondeu que a API moraria no mesmo monólito, em `routes/api.php` (`contexto/slack/arquitetura.md`, linhas 80-82). O monólito é o assunto da ADR-002.

A restrição apontada por Beatriz era o ciclo de atualização do app: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada" (linha 83).

Antes disso, `docs/ARQUITETURA.md`, atualizado em julho de 2019, listava como próximo passo um app em React Native "consumindo uma API GraphQL" (linha 69). A conversa de 2021 não menciona GraphQL, por isso ele não aparece como opção avaliada. **Motivo de o plano de GraphQL ter sido deixado: Needs Input.**

Esta ADR trata somente da API REST com a versão na URL. A autenticação do app com Sanctum, fechada na mesma conversa, é outra decisão.

## Opções consideradas

As duas opções registradas diferem no lugar onde a versão é informada.

1. **REST com a versão na URL (`/api/v1/...`)**, proposta por Beatriz (escolhida).
2. **REST com a versão no header.** Marcos Teixeira perguntou: "versão no header não seria mais "correto"?". Beatriz respondeu: "até seria, mas na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url". Rafael concluiu: "vai de URL. simples" (linhas 85-87).

**Alternativas ao estilo REST avaliadas em 2021: Needs Input.** A conversa parte da proposta em REST e não registra outro estilo de API.

## Decisão

Expor ao app do paciente uma API REST com a versão na URL, começando em `/api/v1`, dentro do mesmo monólito. Uma mudança grande de contrato iria para `/api/v2`, com a v1 mantida no ar.

Beatriz formulou a regra: "a gente não pode quebrar contrato. se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar" (linha 84). O fechamento, de Rafael, às 10:30: "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (linha 93).

A implementação, de Beatriz, veio nos commits seguintes:

| Commit | Data e hora (-03:00) | Conteúdo |
|---|---|---|
| `e75f608` | 2021-03-04 11:15 | Prefixo `v1` e login do paciente |
| `c1f87bc` | 2021-03-09 16:30 | Horários livres |
| `5d1b376` | 2021-03-11 10:45 | Listagem e criação de agendamentos |
| `b267361` | 2021-03-17 15:20 | Cancelamento |

Em 2021-03-24, Beatriz informou: "/api/v1 em produção. app enviado pras lojas, esperando revisão da apple" (linha 100).

No estado `683762f`, as rotas estão sob o prefixo `v1` em `routes/api.php`, os controllers em `app/Http/Controllers/Api/V1/`, e não há rotas de v2.

## Consequências

Os fatos abaixo vêm das fontes citadas. A classificação como positivo ou negativo é inferência.

### Positivas

- **App 3.0 ainda na v1.** Em 2023-08-01, mais de dois anos depois, Beatriz registrou: "o app 3.0 continua usando /api/v1, não precisou de v2" (linha 157).
- **Log, roteamento e configuração do app.** Eram os benefícios esperados por Beatriz em 2021 (linha 86). **Confirmação posterior: Needs Input.**

### Negativas

- **Manter a v1 viva.** Pela regra registrada por Beatriz, se uma v2 for criada, a v1 precisa continuar no ar até os pacientes atualizarem o app (linha 84).

## Divergências entre fontes

### Regra de não quebrar contrato e mudanças na v1

O Slack registra a intenção de 2021-02-17: "não pode quebrar contrato" (linha 84). O Git mostra que, depois da entrada em produção, respostas da v1 mudaram sem a criação de uma v2. A regra previa uma v2 "se mudar muito", e as fontes não definem esse limite. Por isso, não é possível afirmar que ela foi descumprida. A descrição das mudanças é leitura de código.

| Commit | Data | Mudança na resposta da v1 |
|---|---|---|
| `7be0a67` | 2021-04-06 | Marcar um horário já ocupado passa de 422 para 409, com outra mensagem |
| `1cd87ff` | 2021-07-13 | `GET /agendamentos` deixa de devolver a lista inteira e passa a paginar de 20 em 20 |
| `5da94bb` | 2021-10-05 | No agendamento devolvido, `profissional_id` e `servico_id` dão lugar aos objetos `profissional` e `servico` |
| `c982411` | 2024-10-08 | Cancelar o agendamento de outro paciente passa de 403 para 404 |

Duas validações também ficaram mais rígidas na v1: `8cd4f7d` (2025-02-18) recusa marcações fora da agenda do profissional, e `9b91cf8` (2025-06-10) recusa datas passadas na busca de horários.

O código do app não está no repositório (`README.md` no commit `683762f`). As fontes não mostram se essas mudanças afetaram versões instaladas, nem se foram combinadas com uma atualização do app. Quando `7be0a67` foi feito, o último registro sobre a publicação era o de 2021-03-24, com o app à espera da revisão da Apple.

**Efeito dessas mudanças nos apps instalados e coordenação com o app: Needs Input.**

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/slack/arquitetura.md`, linhas 80-87 e 93 | 2021-02-17 | Escopo, opções, motivos e decisão |
| `docs/ARQUITETURA.md`, linha 69 | julho de 2019 | Plano anterior de API GraphQL |
| Commits `e75f608`, `c1f87bc`, `5d1b376`, `b267361` | 2021-03-04 a 2021-03-17 | Implementação da v1 |
| `contexto/slack/arquitetura.md`, linha 100 | 2021-03-24 | Entrada em produção |
| Commits `7be0a67`, `1cd87ff`, `5da94bb`, `c982411` (`app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`) | 2021-04-06 a 2024-10-08 | Mudanças de resposta na v1 |
| Commits `8cd4f7d` e `9b91cf8` (`app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`) | 2025-02-18 e 2025-06-10 | Validações mais rígidas na v1 |
| `contexto/slack/arquitetura.md`, linha 157 | 2023-08-01 | App 3.0 na v1 |
| `routes/api.php`, linhas 8-17 | commit `683762f` | Prefixo `v1` em uso, sem v2 |
