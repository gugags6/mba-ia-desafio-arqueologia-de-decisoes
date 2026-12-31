# ADR-001: PostgreSQL como banco de dados relacional

- **Status:** Accepted
- **Data:** 2019-04-01
- **Autor da configuração inicial:** Rafael Lima (commit `c5c258b`)

## Contexto

O Horalis é um sistema de agendamento para clínicas (`composer.json`: "Agendamento para clínicas."). O commit inicial, `c5c258b` (2019-04-01), já traz o PostgreSQL configurado em quatro pontos:

- `.env.example`: `DB_CONNECTION=pgsql`;
- `config/database.php`: conexão padrão `pgsql`;
- `docker-compose.yml`: serviço com a imagem `postgres:11`;
- `docker/Dockerfile`: extensões `pdo_pgsql` e `pgsql`.

A ata do kickoff técnico, do dia seguinte, registra o banco como já configurado: "Banco: Postgres (o Rafael já deixou configurado)" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2).

**Motivo da escolha: Needs Input.** Falta saber por que o PostgreSQL foi escolhido. A mensagem do commit é apenas "projeto inicial (laravel 5.8)", e os motivos que a ata registra para a stack tratam de PHP, Laravel e Blade, não do banco. `docs/ARQUITETURA.md` afirma que "O banco é PostgreSQL", também sem explicar.

## Opções consideradas

1. **PostgreSQL** (adotada).

**Alternativas: Needs Input.** Falta saber se outro banco foi avaliado e por que teria sido descartado. Nenhuma fonte registra essa avaliação. O `config/database.php` do commit inicial também traz conexões para SQLite, MySQL e SQL Server; como inferência, elas fazem parte do arquivo padrão do Laravel e não provam que esses bancos foram considerados.

## Decisão

Usar o PostgreSQL como banco de dados relacional do Horalis.

A data é a do commit `c5c258b`, o primeiro registro da decisão, coerente com a ata de 2019-04-02, que descreve o banco como já configurado. O status Accepted é inferido do uso contínuo: a conexão padrão da aplicação é `pgsql` desde o commit inicial até `683762f`. Entre `5f57d55` (2019-12-10) e `2069974` (2021-01-12), o `phpunit.xml` apontou os testes para SQLite; as fontes não explicam por quê.

As trocas de versão da imagem no `docker-compose.yml` mantêm esta decisão: 13 em `ea99585` (2022-01-18), 15 em `3962b4f` (2023-04-11) e 16 em `c83bd4a` (2024-05-14).

## Consequências

As fontes não registram a avaliação do time sobre os efeitos desta escolha. Os itens abaixo partem de fatos verificáveis; classificá-los como positivos ou negativos, e prever o custo de uma troca de banco, é inferência.

### Positivas

- Os schemas do PostgreSQL serviram de base para o isolamento entre clínicas decidido no kickoff, com um schema por clínica no mesmo banco. O código começou a ser preparado em `3b304c1` (2019-05-06), passou a trocar de schema por requisição em `7a4da6a` (2019-05-08) e foi retirado em `827b1b7` (2022-06-28).

**Benefícios esperados na época: Needs Input.** Falta saber o que o time esperava ganhar com o PostgreSQL.

### Negativas

- O código passou a depender de recursos do PostgreSQL, o que exigiria adaptação numa troca de banco:
  - a busca de pacientes por nome usa `ilike`, introduzido em `81630eb` (2020-04-15) e interrompido apenas no teste de busca com Scout, entre `8629f57` (2023-05-18) e `a9de541` (2023-06-06), em `app/Http/Controllers/PacienteController.php`;
  - a mudança de tipo da coluna `cpf` usa SQL escrito à mão (`1be1d22`, 2022-05-10), hoje em `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`.

**Desvantagens percebidas na época: Needs Input.** Falta saber se o time via custos ou limitações nesta escolha.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| Commit `c5c258b` | 2019-04-01 | Adoção do PostgreSQL e data da decisão |
| `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 | 2019-04-02 | Banco já configurado por Rafael; ausência de motivo |
| `docs/ARQUITETURA.md`, seção "Banco de dados e clínicas" | julho de 2019 | PostgreSQL em uso; ausência de motivo |
| Commits `3b304c1`, `7a4da6a`, `827b1b7` | 2019-05-06 a 2022-06-28 | Preparação, uso e retirada dos schemas no código |
| Commits `5f57d55`, `2069974` | 2019-12-10 e 2021-01-12 | Período em que o `phpunit.xml` apontou para SQLite |
| Commits `81630eb`, `1be1d22` | 2020-04-15 e 2022-05-10 | Dependência de recursos do PostgreSQL |
| Commits `8629f57`, `a9de541` | 2023-05-18 e 2023-06-06 | Interrupção e retorno da busca com `ilike` |
| Commits `ea99585`, `3962b4f`, `c83bd4a` | 2022 a 2024 | Trocas de versão, sem troca de banco |
| `config/database.php` e `docker-compose.yml` | commit `683762f` | PostgreSQL segue como conexão padrão |
