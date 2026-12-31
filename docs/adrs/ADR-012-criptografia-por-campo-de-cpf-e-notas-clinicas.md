# ADR-012: Criptografia por campo de CPF e notas clínicas

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto

Os dados de cada clínica ficavam em um schema próprio. `docs/ARQUITETURA.md`, linha 28, registra: "O isolamento por schema existe por causa da LGPD." Em 2022, a equipe avaliava guardar os dados de todas as clínicas juntos.

Em 2022-05-03, às 17:42, a DPO Paula Mendes respondeu à consulta sobre essa unificação: "isso não é proibido, mas muda o nível de proteção que hoje vem "de graça" pela separação" (`contexto/emails/2022-05-03-dpo-criptografia.md`, linha 14). Ela orientou que, se os dados fossem unificados, as notas clínicas (dado de saúde, sensível) e o CPF dos pacientes fossem gravados já criptografados pela aplicação, campo a campo (linhas 16-17).

A unificação dos schemas é outra decisão (ADR-013). Aqui ela é o contexto e aquilo que a criptografia passou a condicionar.

## Opções consideradas

1. **Ficar só com a criptografia em repouso do banco gerenciado.** A DPO escreveu que ela "não basta": protege contra o extravio de disco ou backup, mas não contra o acesso pela aplicação nem contra consultas (e-mail, linhas 19-20).
2. **Criptografar ao mesmo tempo que a unificação, ou depois dela.** A DPO não recomendou nenhuma das duas (linha 26).
3. **Criptografar CPF e notas clínicas campo a campo pela aplicação, antes da unificação, com um hash com chave do CPF para a busca** (adotada; linhas 16-17, 22-23 e 25-26).

**Outras formas de criptografia por campo (por exemplo, no próprio banco): Needs Input.** As fontes consultadas não registram se foram avaliadas.

## Decisão

Criptografar o CPF e as notas clínicas campo a campo pela aplicação e guardar um hash com chave do CPF para a busca.

Em 2022-05-04, às 09:15, Rafael Lima respondeu à DPO: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu" (e-mail, linha 52). Às 09:21, ele repassou a resposta ao time: "CPF e notas clínicas criptografados campo a campo + hash do CPF para busca, e só depois disso a gente mexe na estrutura do banco" (linha 65).

A DPO descreveu o hash como um valor calculado com chave secreta, igual para o mesmo CPF e que não permite voltar ao número. Ela pediu que essa chave ficasse separada do banco, como a de criptografia (linha 23).

Em 2022-05-20, a ata da reunião sobre multi-tenancy fixou que a unificação só começa depois de estarem em produção os itens abaixo (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 64-70):

- `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel;
- coluna `cpf_hash` (HMAC-SHA256 com chave própria) para a busca por CPF;
- dados existentes convertidos em todos os schemas.

### Execução

| Data (-03:00) | Registro |
|---|---|
| 2022-05-10 14:20 | `1be1d22`, de Rafael: cast `encrypted` no CPF e nas notas clínicas; a coluna `cpf` passa a `text`; as notas entram no formulário de agendamento e na ficha do paciente |
| 2022-05-12 11:00 | `98ff77d`, de Juliana: HMAC-SHA256 dos dígitos do CPF com `CPF_HASH_KEY`, coluna `cpf_hash` e busca por CPF no painel |
| 2022-05-17 16:00 | `1896d92`, de Rafael: comando `pacientes:criptografar`, que percorre os schemas e converte os dados existentes |
| 2022-05-24 10:40 | `0b019de`, de Marcos: testes do CPF cifrado e do hash |

A ata registra que "Os casts e o `cpf_hash` já estão em produção desde 17/05 (Rafael e Juliana)". Na mesma linha, diz que faltava confirmar a execução do comando de conversão em todos os schemas (linha 72). A confirmação ficou com Juliana, com prazo em 2022-05-27 (linha 78).

**Confirmação da conversão em todos os schemas: Needs Input.** Nenhuma fonte consultada a registra.

A coluna `notas_clinicas` existia desde `fb963ec` (2019-04-18), mas, antes de `1be1d22`, o código não a gravava nem exibia. **Se havia notas gravadas no banco: Needs Input.**

Por leitura de código, o cast `encrypted` usa a chave da aplicação (`APP_KEY`) e o hash usa `CPF_HASH_KEY`, ambas lidas de variáveis de ambiente. A configuração de produção não está no repositório.

## Consequências

A proteção da leitura direta e a limitação da pesquisa foram apontadas pela DPO. Nos demais itens, a classificação é inferência.

### Positivas

- **O valor gravado na tabela deixa de ser legível para quem a consulta diretamente.** Era o objetivo descrito pela DPO: só a aplicação, com a chave, consegue ler (e-mail, linha 17). No commit `683762f`, os testes verificam o CPF cifrado e as notas cifradas (`tests/Feature/Painel/PacienteTest.php` e `tests/Feature/CriptografiaTest.php`).
- **A proteção virou condição registrada para a unificação.** A recomendação da DPO (linhas 25-26) entrou na ata (linhas 64-70), como mitigação para o fim da separação física (linha 60).

### Negativas

- **O CPF cifrado não pode ser pesquisado diretamente.** A DPO apontou essa limitação (e-mail, linha 23), e a busca passou a depender de uma coluna a mais, `cpf_hash`.
- **A busca por CPF é exata (leitura de código).** Ela compara o hash de todos os dígitos informados, ignorando a pontuação.
- **Há uma chave a mais para gerir, a do hash (leitura de código).**
- **Os dados existentes precisaram entrar em um processo de conversão.** A DPO e a ata exigiram a conversão antes da unificação (e-mail, linha 26; ata, linha 70).

**Atualização do relatório de impacto (RIPD): Needs Input.** A DPO recomendou registrar a mudança no RIPD de 2021 (linha 30), Rafael respondeu que avisaria quando houvesse data (linha 54) e a ata deixou o aviso como ação posterior à definição da data da migração (linha 86). As fontes consultadas não registram a atualização.

## Divergências entre fontes

### A busca por CPF descrita no e-mail não aparece no código anterior

| Fonte | O que mostra |
|---|---|
| E-mail da DPO, linhas 22-23 (2022-05-03) | A busca "precisa continuar funcionando", e "a recepção busca paciente por CPF o tempo todo" |
| Código anterior a `98ff77d` | A busca de pacientes no painel era só por nome (desde `81630eb`); não havia busca por CPF na aplicação |

Sobre o que o sistema fazia, vale o código: a busca por CPF no painel surge em `98ff77d`.

**Como a recepção buscava paciente por CPF antes disso: Needs Input.**

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| Commit `fb963ec` (migration de agendamentos) | 2019-04-18 | Coluna `notas_clinicas` criada |
| Commit `81630eb` (`PacienteController`) | 2020-04-15 | Busca de pacientes por nome |
| `contexto/emails/2022-05-03-dpo-criptografia.md`, linhas 14-30 | 2022-05-03 | Orientação da DPO e alternativas não recomendadas |
| Mesmo arquivo, linhas 52-54 e 65 | 2022-05-04 | Decisão de Rafael e repasse ao time |
| Commit `1be1d22` (`Paciente`, `Agendamento`, migration, telas) | 2022-05-10 | Criptografia por campo |
| Commit `98ff77d` (`HashCpf`, `PacienteController`, migration) | 2022-05-12 | Hash e busca por CPF |
| Commit `1896d92` (`CriptografarDadosPacientes`) | 2022-05-17 | Comando de conversão |
| `contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 60-86 | 2022-05-20 | Condição para unificar, produção, pendências |
| Commit `0b019de` (`CriptografiaTest`, `HashCpfTest`) | 2022-05-24 | Testes da época |
| `app/Models/Paciente.php:36` e `:44-48`; `app/Models/Agendamento.php:52` | Estado em `683762f` | Casts e preenchimento do hash |
| `app/Criptografia/HashCpf.php:15`; `app/Http/Controllers/PacienteController.php:71`; `config/app.php:133` | Estado em `683762f` | Cálculo, busca e chave do hash |
