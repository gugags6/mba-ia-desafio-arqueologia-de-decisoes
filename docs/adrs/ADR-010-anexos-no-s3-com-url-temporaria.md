# ADR-010: Anexos no S3 com URL temporária

- **Status:** Accepted
- **Data:** 2021-08-10
- **relates to:** [ADR-009: Migração da VPS para a AWS](./ADR-009-migracao-da-vps-para-a-aws.md)
- **relates to:** [ADR-011: Sessão no Redis](./ADR-011-sessao-no-redis.md)

## Contexto

Os anexos (exames e documentos enviados pela recepção) ficavam no disco local do servidor, no disco `anexos` definido em `config/filesystems.php`, desde o commit `33e9bfb` (2019-06-07). O download passava pela aplicação, que entregava o arquivo (`app/Http/Controllers/AnexoController.php` em `33e9bfb`; `docs/ARQUITETURA.md`, seção Anexos, linha 55).

Em 2021-08-10, às 09:12, Thiago Fonseca avisou que havia subido "ontem no fim do dia" a segunda instância da aplicação atrás do balanceador (`contexto/slack/arquitetura.md`, linha 113). Por inferência, isso foi em 2021-08-09.

No mesmo dia, às 10:40, Marcos Teixeira repassou que, segundo a Clínica Movimento, "o anexo sumiu": um exame enviado pela recepção de manhã dava erro 404 ao ser aberto (linha 114). Às 10:42, ele disse que conseguia reproduzir o erro "uma vez sim uma vez não" (linha 115). Às 10:45, Juliana Prado apontou a causa: "anexo vai pra storage/app/anexos, disco local do servidor. upload caiu numa instância e o download na outra" (linha 116).

Às 10:50, Rafael Lima pediu para tirar a segunda instância "por enquanto", e Thiago respondeu às 10:51 que a equipe voltava a uma instância até resolver (linhas 119-120). Foi uma medida provisória.

## Opções consideradas

1. **Manter os anexos no disco local.** Era a situação anterior. Nenhuma fonte consultada registra que alguém a tenha defendido depois do problema.
2. **Guardar os anexos no S3 e entregá-los por URL pré-assinada** (adotada).

**Alternativas avaliadas: Needs Input.** A conversa exportada vai do relato do problema (10:40) à solução (11:05) sem comparar outras opções. O material exportado é declaradamente incompleto (`contexto/LEIA-ME.md`), e o export do canal avisa que algumas mensagens apagadas não aparecem.

## Decisão

Guardar os anexos no S3 e entregá-los por URL temporária.

Em 2021-08-10, às 11:05, Rafael escreveu: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (linha 121). Às 11:08, Thiago assumiu criar o bucket com bloqueio de acesso público e criptografia, além de uma role para a aplicação "só com put/get nele" (linha 123).

A decisão responde ao problema de o arquivo ficar no disco de uma só instância. A ligação é inferência a partir da sequência das linhas 116 a 121.

**Motivo da entrega por URL temporária: Needs Input.** As fontes dizem como seria o download e que o arquivo não ficaria público, mas não por que entregar por URL em vez de continuar entregando o arquivo pela aplicação.

A implementação, em `1eec607` (2021-08-11), fixou a validade da URL em 10 minutos e o caminho `tenants/{id}/agendamentos/{id}/{uuid}.{extensão}`. A rota `GET /anexos/{id}` continuou existindo e passou a redirecionar para a URL. Por leitura de código, ela permanece atrás do login (`routes/web.php`).

A sessão no Redis foi decidida na mesma conversa (linha 122) e é tratada na ADR-011. A hospedagem na AWS é o assunto da ADR-009.

### Execução

| Data | Registro |
|---|---|
| 2021-08-10 10:40 | `72295a3`: pacote `league/flysystem-aws-s3-v3` e S3 local (MinIO) no `docker-compose.yml` |
| 2021-08-11 16:10 | `1eec607`: upload para o S3 e download por URL temporária |
| 2021-08-12 10:15 | Bucket e role prontos em produção (linha 127) |
| 2021-08-12 11:30 | `220dd2e`: comando `anexos:migrar-para-s3` |
| 2021-08-18 08:50 | Anexos copiados, "uns 41 mil arquivos" (linha 131) |
| 2021-08-19 11:40 | Arquivos do disco local conferidos e apagados (linhas 133-134) |
| 2022-08-09 10:20 | `d7a7363`: remove o comando de migração e o disco local `anexos` da configuração |

Na busca feita no repositório, não foi encontrada definição do bucket ou da role de produção. O que há sobre a configuração deles são as mensagens das linhas 123 e 127.

## Consequências

A classificação como positiva ou negativa é inferência.

### Positivas

- **Upload e download funcionaram alternando de instância.** Em 2021-08-18, Marcos registrou: "testei upload e download alternando instância, tudo ok" (linha 132).
- **A segunda instância pôde voltar.** No mesmo dia, Thiago informou que havia "duas instâncias de volta no balanceador", depois da cópia dos anexos e da mudança da sessão para o Redis (linha 131). O retorno dependeu das duas mudanças.

### Negativas

- **Os arquivos existentes precisaram ser migrados.** Foi preciso escrever um comando para copiar cada arquivo e atualizar o caminho no banco (linha 128; `220dd2e`), copiar cerca de 41 mil arquivos, conferir as contagens e apagar os arquivos do disco local (linhas 131-134).
- **O envio precisou de uma correção.** `6ac7756` (2021-08-24, "fix: content-type dos anexos") passou a informar o tipo do arquivo no envio ao S3, o que o código de `1eec607` não fazia explicitamente. O sintoma que motivou a correção não está registrado. O comando de cópia dos arquivos antigos (`220dd2e`) já informava o tipo.
- **O nome original deixou de ser informado no download (leitura de código).** Em `33e9bfb`, o download recebia o nome original do arquivo. Em `1eec607`, a URL temporária é gerada só com o caminho e a validade, e o caminho usa um UUID.
- **O ambiente local passou a depender de um S3 simulado.** Começou com MinIO (`72295a3`) e passou a s3mock em `23ac85a` (2025-07-08), ainda em uso no commit `683762f`.

## Divergências entre fontes

### O trabalho no S3 aparece antes da decisão

| Fonte | Versão |
|---|---|
| Commit `72295a3`, de Thiago (2021-08-10 10:40 -03:00, datas de autor e de commit iguais) | Já adiciona o pacote do S3, o serviço local e um bucket chamado `horalis-anexos` |
| `contexto/slack/arquitetura.md`, linha 121 (11:05) | Rafael anuncia que os anexos vão para o S3 |
| `contexto/slack/arquitetura.md`, linha 125 (11:12) | Thiago se propõe a fazer "o disco s3 (minio no compose de dev)" e o comando de cópia |

O commit tem o mesmo horário do primeiro relato do problema (linha 114) e é 25 minutos anterior à decisão. O export do Slack não informa o fuso dos horários. Nenhuma das versões é adotada quanto à ordem dos fatos.

**Ordem real entre o commit e a decisão: Needs Input.** A data desta ADR, 2021-08-10, é a mesma nas duas fontes.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| Commit `33e9bfb` (`app/Http/Controllers/AnexoController.php`, `config/filesystems.php`) | 2019-06-07 | Anexos em disco local e download pela aplicação |
| `docs/ARQUITETURA.md`, linhas 16 e 53-55 (última alteração em `dd800dc`) | 2019-07-03 | Documentação do disco local |
| `contexto/slack/arquitetura.md`, linhas 113-120 | 2021-08-10 | Segunda instância, erro 404, causa e retirada provisória |
| `contexto/slack/arquitetura.md`, linhas 121-125 | 2021-08-10 | Decisão e divisão do trabalho |
| Commit `72295a3` (`composer.json`, `docker-compose.yml`, `.env.example`) | 2021-08-10 | Pacote do S3 e S3 local |
| Commit `1eec607` (`app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`) | 2021-08-11 | Envio ao S3 e URL temporária de 10 minutos |
| `contexto/slack/arquitetura.md`, linhas 127-128 e 131-134 | 2021-08-12 a 2021-08-19 | Produção, migração, teste e limpeza |
| Commit `220dd2e` (`app/Console/Commands/MigrarAnexosParaS3.php`) | 2021-08-12 | Comando de migração |
| Commit `6ac7756` | 2021-08-24 | Correção do tipo do arquivo |
| Commit `d7a7363` | 2022-08-09 | Remoção do comando e do disco local |
| Commit `23ac85a` (`docker-compose.yml`) | 2025-07-08 | Troca do S3 local para s3mock |
| `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `routes/web.php` | Estado em `683762f` | Decisão em vigor no código |
