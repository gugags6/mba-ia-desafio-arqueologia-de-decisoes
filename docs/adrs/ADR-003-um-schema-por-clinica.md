# ADR-003: Um schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **superseded by:** [ADR-013: Schema único com tenant_id](./ADR-013-schema-unico-com-tenant-id.md)
- **depends on:** [ADR-001: PostgreSQL como banco de dados relacional](./ADR-001-postgresql-como-banco-relacional.md)
- **relates to:** [ADR-004: Fila no Redis com worker dedicado](./ADR-004-fila-no-redis-com-worker-dedicado.md)
- **relates to:** [ADR-008: Sanctum para autenticação da API](./ADR-008-sanctum-para-autenticacao-da-api.md)

## Contexto

O Horalis guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como dados sensíveis. No kickoff de 2019-04-02, Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio): isolar os dados de cada clínica "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3). O banco já era o PostgreSQL (mesma ata, seção 2).

## Opções consideradas

1. **Um schema por clínica no mesmo banco** (escolhida).
2. **Banco único com coluna `clinica_id` em cada tabela**, filtrada nas consultas. Descartada pelo risco de vazamento: bastaria uma consulta sem o filtro para mostrar dados de outra clínica.

**Um banco por clínica: Needs Input.** Falta saber se essa opção foi avaliada em 2019. Nas fontes consultadas, ela só aparece na reunião de 2022-05-20, levantada "por completude" (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

## Decisão

Isolar os dados com um schema por clínica (`clinica_<slug>`), todos com as mesmas tabelas. A aplicação identifica a clínica pelo usuário logado e aponta para o schema dela a cada requisição. O motivo registrado é o isolamento entre clínicas descrito no contexto: com schemas separados, "uma consulta esquecida não enxerga outra clínica".

A decisão foi implementada entre 2019-05-06 e 2019-05-17: preparação (`3b304c1`), troca do `search_path` por requisição (`7a4da6a`), migration em todos os schemas (`797ec44`) e criação de clínica nova (`47031f4`).

**Substituição.** Em 2022-05-20, depois do incidente de 2022-04-12, o time escolheu um schema único com `tenant_id`. O motivo registrado é o deploy: a migration passa a rodar uma só vez e deixa de haver estado misto entre clínicas. No código, a troca aparece em `08fab1a` (2022-06-09), `f60eb60` (2022-06-14) e `827b1b7` (2022-06-28), que remove o schema por clínica. Essa escolha é tratada na ADR-013.

## Consequências

O tempo de migration é tratado como problema no postmortem. Nos demais itens negativos, os fatos têm fonte, mas a classificação é inferência.

### Positivas

- **Proteção contra consulta sem filtro.** A ata de 2019 previa que uma consulta esquecida não enxergaria outra clínica. Em 2022-05-03, a DPO descreveu a separação como um nível de proteção que vinha "de graça" (`contexto/emails/2022-05-03-dpo-criptografia.md`).

### Negativas

- **Ferramentas próprias de operação.** Já no kickoff, Rafael Lima apontou a necessidade de rodar as migrations em todos os schemas e de criar o schema de cada clínica nova. Isso foi feito em `797ec44` e `47031f4`.
- **Risco de migration na pasta errada.** Segundo `docs/ARQUITETURA.md`, uma migration de tabela da clínica colocada na pasta comum criaria a tabela só no `public` e quebraria a tela.
- **Cabeçalho extra na API do paciente.** Com os tokens no schema da clínica, a API passou a exigir o cabeçalho `X-Clinica`, para definir o schema antes da autenticação (`contexto/slack/arquitetura.md`, 2021-02-18). Ele entrou em `e75f608` (2021-03-04) e saiu em `9356b12` (2022-07-12), depois da troca do modelo.
- **Tempo de migration crescente.** A migration rodava um schema por vez. Em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos. Em 2022-04-12, com 380 schemas e cerca de 50 segundos por schema, levou cerca de 5h30. Clínicas ainda não migradas receberam erro 500 no painel e no app, e o time estimou cerca de 1.900 lembretes atrasados e 300 não enviados (`docs/postmortems/2022-04-12-deploy-travado.md`).

O incidente não se deve só aos schemas. O postmortem atribui a causa raiz à **combinação de três fatores**: migration por schema em sequência, código novo publicado antes de todos os schemas estarem migrados e release em horário comercial. Também registra que não houve perda nem vazamento de dados, sem atribuir isso ao isolamento por schema.

## Divergências entre fontes

### O que o advogado orientou

| Fonte | Versão |
|---|---|
| Ata de 2019-04-02 | O advogado recomendou o isolamento mais forte que fosse viável; o schema por clínica aparece como a decisão tomada na reunião |
| `docs/ARQUITETURA.md`, desde `fd9a487` (2019-06-14) | Depois de descrever o isolamento por schema: "Essa foi a orientação do advogado da empresa" |

**Versão adotada:** a da ata, escrita no dia da reunião e que separa a orientação da decisão. O documento de arquitetura é posterior e mais resumido. A revisão `dd800dc` (2019-07-03) não alterou a frase.

**Texto original da orientação: Needs Input.** Falta o parecer ou registro do próprio advogado; nas fontes consultadas, a orientação chega por meio de terceiros.

### Ordem da migration no incidente

| Fonte | Versão |
|---|---|
| Postmortem de 2022-04-12 | Ordem alfabética do slug |
| `app/Console/Commands/TenantsMigrate.php` em `bc6e413` (2022-04-11) | Ordem pelo `id` da clínica |

**Ordem efetiva: Needs Input.** Falta um log da execução ou a confirmação de qual código estava em produção. Nenhuma das versões é adotada. A associação de `bc6e413` à release do incidente é inferência: o commit acrescenta o campo de convênio, o mesmo que o postmortem descreve.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/atas/2019-04-02-kickoff-tecnico.md`, seções 2 e 3 | 2019-04-02 | Data, contexto, opções, motivo e decisão |
| Commit `3b304c1` (`app/Tenancy/GerenciadorSchemas.php`) | 2019-05-06 | Início da implementação |
| Commit `7a4da6a` (`app/Http/Middleware/DefinirSchemaTenant.php`) | 2019-05-08 | Troca de schema por requisição |
| Commits `797ec44` e `47031f4` (`app/Console/Commands/`) | 2019-05-10 e 2019-05-17 | Migration em todos os schemas e criação de clínica |
| `docs/ARQUITETURA.md` (`fd9a487`, `dd800dc`) | 2019-06-14 e 2019-07-03 | Versão sobre o advogado; risco de migration na pasta errada |
| `contexto/slack/arquitetura.md` | 2021-02-18 e 2022-04-12 | Schema dos tokens e cabeçalho; tempo por schema |
| Commits `e75f608` e `9356b12` | 2021-03-04 e 2022-07-12 | Entrada e saída do cabeçalho `X-Clinica` |
| Commit `bc6e413` | 2022-04-11 | Campo de convênio e ordem da migration no código |
| `docs/postmortems/2022-04-12-deploy-travado.md` | 2022-04-14 | Incidente, números e três fatores |
| `contexto/emails/2022-05-03-dpo-criptografia.md` | 2022-05-03 | Proteção dada pela separação |
| `contexto/atas/2022-05-20-reuniao-tenancy.md` | 2022-05-20 | Substituição e seu motivo |
| Commits `08fab1a`, `f60eb60`, `827b1b7` | 2022-06-09 a 2022-06-28 | Substituição no código |

Os arquivos de `app/` citados foram removidos em `827b1b7` e existem no histórico. O status Superseded se apoia na ata de 2022-05-20 e em `827b1b7`.
