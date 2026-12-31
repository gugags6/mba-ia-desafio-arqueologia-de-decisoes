# ADR-008: Sanctum para autenticação da API

- **Status:** Accepted
- **Data:** 2021-02-17
- **depends on:** [ADR-007: API REST com versão na URL](./ADR-007-api-rest-com-versao-na-url.md)
- **relates to:** [ADR-003: Um schema por clínica](./ADR-003-um-schema-por-clinica.md)
- **relates to:** [ADR-013: Schema único com tenant_id](./ADR-013-schema-unico-com-tenant-id.md)

## Contexto

Em 2021-02-17, a equipe fechou uma API para o app do paciente, dentro do monólito (ADR-007). Na mesma conversa, Beatriz Nogueira abriu o tema da autenticação e propôs JWT (`contexto/slack/arquitetura.md`, linha 88).

A preocupação levantada por Juliana Prado foi a revogação: "jwt stateless é chato de revogar. paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (linha 89).

Esta ADR trata somente de autenticar o app na API com tokens do Sanctum. O estilo e a versão da API são o assunto da ADR-007, e o schema por clínica, o da ADR-003.

## Opções consideradas

1. **JWT com `tymon/jwt-auth`**, proposta por Beatriz, que o usava no emprego anterior (linha 88). Para a revogação, ela sugeriu "blacklist no cache, ou token curto com refresh" (linha 90). Rafael Lima respondeu: "aí a gente reinventa sessão em cima de jwt" (linha 91).
2. **Laravel Sanctum** (escolhida), apresentada por Rafael: "o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha" (linha 91).

## Decisão

Autenticar o app do paciente na API com tokens do Sanctum, guardados no banco, com um token por dispositivo.

Os motivos registrados são a revogação apagando a linha (linha 91) e o que Beatriz acrescentou ao concordar: "verdade, e é oficial do laravel, menos uma dependência de terceiro. topo Sanctum" (linha 92). O fechamento, de Rafael, às 10:30: "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (linha 93).

A implementação, de Beatriz, veio em dois commits:

| Commit | Data e hora (-03:00) | Conteúdo |
|---|---|---|
| `4381c6b` | 2021-03-02 14:00 | `laravel/sanctum` `^2.9`, `config/sanctum.php` e tabela `personal_access_tokens` nas migrations por clínica |
| `e75f608` | 2021-03-04 11:15 | Login do paciente em `POST /api/v1/auth/token`, que emite o token |

O login recebe um nome de dispositivo opcional; sem ele, o token é criado com o nome `app` (`app/Http/Controllers/Api/V1/AuthController.php`). A configuração nasceu com `expiration` nulo, e assim está no commit `683762f` (`config/sanctum.php`).

## Consequências

A classificação como positivo ou negativo é inferência, salvo a vantagem apontada pela própria equipe.

### Positivas

- **Revogação por exclusão da linha.** Vantagem apontada por Rafael na escolha (linha 91). Era uma vantagem esperada; o uso dela é tratado em Divergências entre fontes.
- **Menos uma dependência de terceiro.** Vantagem apontada por Beatriz, por o Sanctum ser oficial do Laravel (linha 92).

### Negativas

- **A clínica precisava ser conhecida antes de validar o token.** Com a tabela no schema de cada clínica, Beatriz perguntou onde ela ficaria, já que "o paciente loga antes de a gente saber a clínica" (linha 94). Em 2021-02-18, Rafael respondeu: "no schema da clínica. o app manda o slug da clínica no login e no header X-Clinica, e o middleware ajusta o search_path antes do sanctum" (linha 95). Esse arranjo mudou depois: `08fab1a` (2022-06-09) levou a migration da tabela para o conjunto comum, e `9356b12` (2022-07-12) passou a identificar a clínica pelo dono do token, sem o header.

## Divergências entre fontes

### Revogação e um token por dispositivo

O Slack mostra a revogação como motivo da escolha (linhas 89 e 91) e registra "um token por dispositivo" (linha 93).

O que segue é leitura de código até o commit `683762f`:

- A busca no histórico e no estado atual não encontrou código da aplicação que revogue o token de um paciente, seja por rota, controller, comando ou tarefa agendada.
- As rotas do painel (`routes/web.php`) não incluem bloquear nem remover um paciente.
- Cada login cria um token novo, sem remover o anterior do mesmo dispositivo (`app/Http/Controllers/Api/V1/AuthController.php`).
- O nome do dispositivo é opcional.

Segundo Rafael, revogar é apagar a linha do token (linha 91). A falta de código no repositório não mostra que isso nunca foi feito fora dele, por exemplo direto no banco. As fontes também não definem o que a regra de um token por dispositivo exigia. As duas versões ficam registradas, sem escolha entre elas.

**Como a revogação era ou é feita: Needs Input.**

**O que um token por dispositivo exigia: Needs Input.**

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/slack/arquitetura.md`, linhas 88-93 | 2021-02-17 | Opções, motivos e decisão |
| `contexto/slack/arquitetura.md`, linhas 94-95 | 2021-02-18 | Local da tabela de tokens |
| Commit `4381c6b` (`composer.json`, `config/sanctum.php`, `database/migrations/tenant/2019_12_14_000001_create_personal_access_tokens_table.php`) | 2021-03-02 | Instalação do Sanctum |
| Commit `e75f608` (`app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`) | 2021-03-04 | Login e emissão do token |
| Commits `08fab1a` e `9356b12` | 2022-06-09 e 2022-07-12 | Mudança da tabela e clínica pelo dono do token |
| `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php`, `routes/web.php`, `config/sanctum.php` | commit `683762f` | Emissão do token, `auth:sanctum` nas rotas e ausência de revogação no código |
