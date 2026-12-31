# ADR-011: Sessão no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **depends on:** [ADR-004: Fila no Redis com worker dedicado](./ADR-004-fila-no-redis-com-worker-dedicado.md)
- **relates to:** [ADR-009: Migração da VPS para a AWS](./ADR-009-migracao-da-vps-para-a-aws.md)
- **relates to:** [ADR-010: Anexos no S3 com URL temporária](./ADR-010-anexos-no-s3-com-url-temporaria.md)

## Contexto

O login por e-mail e senha, só para a equipe da clínica, usava a sessão padrão do Laravel, em arquivo, em `storage/framework/sessions` (`docs/ARQUITETURA.md`, linha 59). O `config/session.php` e o `.env.example` traziam `file` desde o projeto inicial (`c5c258b`, 2019-04-01). O documento não foi atualizado depois da decisão; sua última alteração é `dd800dc` (2019-07-03).

Em 2021-08-10, às 09:12, Thiago Fonseca avisou que havia subido "ontem no fim do dia" a segunda instância da aplicação atrás do balanceador (`contexto/slack/arquitetura.md`, linha 113). Às 10:46, ao comentar a explicação para um problema com anexos, ele acrescentou: "e acho que explica outra reclamação de hoje: gente sendo deslogada do nada" (linha 117). Às 10:47, Juliana Prado respondeu: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (linha 118).

Às 10:50, Rafael Lima pediu para tirar a segunda instância "por enquanto", e Thiago respondeu às 10:51 que a equipe voltava a uma instância até resolver (linhas 119-120). Foi uma medida provisória.

O Redis já era usado pela fila de lembretes desde 2020 (ADR-004), e a produção na AWS tinha ElastiCache (ADR-009; linha 105).

## Opções consideradas

1. **Manter a sessão em arquivo.** Era a situação anterior. Nenhuma fonte consultada registra que alguém a tenha defendido depois do problema.
2. **Guardar a sessão no Redis** (adotada).

**Outras alternativas avaliadas: Needs Input.** As fontes consultadas não registram nenhuma. O material exportado é declaradamente incompleto (`contexto/LEIA-ME.md`), e o export do canal avisa que algumas mensagens apagadas não aparecem.

## Decisão

Guardar a sessão no Redis.

Em 2021-08-10, às 11:06, Rafael escreveu: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" (linha 122). Às 11:13, completou: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (linha 126). Rafael menciona que o Redis já existia, mas não diz que esse foi o motivo da escolha. A ligação da decisão com a perda de sessão entre instâncias é inferência a partir da sequência das linhas 117 a 122.

Os anexos, discutidos na mesma conversa, são outra decisão (ADR-010).

### Execução

| Data | Registro |
|---|---|
| 2021-08-17 14:20 (-03:00) | `4e96d46`, de Thiago, "feat: sessões no redis": `SESSION_DRIVER` no `.env.example` e o padrão de `config/session.php` passam de `file` para `redis`; o cache muda da mesma forma |
| 2021-08-18 08:50 | Thiago informa: "sessão no redis, duas instâncias de volta no balanceador" (linha 131) |

O commit altera só `.env.example`, `config/session.php` e `config/cache.php`, sem acrescentar conexão Redis nova. O `.env` de produção não está no repositório, e as fontes não dizem quando a mudança foi aplicada no servidor.

## Consequências

A classificação como positiva ou negativa é inferência.

### Positivas

- **A segunda instância pôde voltar.** Em 2021-08-18, havia duas instâncias no balanceador, depois da mudança da sessão e da cópia dos anexos (linha 131). O retorno não pode ser atribuído só à sessão.

**Fim dos logouts inesperados: Needs Input.** Nenhuma fonte consultada confirma que pararam. O teste registrado em seguida é de upload e download alternando instâncias (linha 132), não de sessão.

### Negativas

- **O login do painel passou a depender do Redis (inferência).** O serviço já atendia a fila e passou a guardar também as sessões. O postmortem de 2022 descreve o "Redis gerenciado (ElastiCache) para fila e sessões" (`docs/postmortems/2022-04-12-deploy-travado.md`, linha 30). Nas fontes consultadas, não há registro de falha decorrente dessa dependência.

## Divergências entre fontes

### O commit tem alcance maior que o da fala registrada

| Fonte | Alcance |
|---|---|
| `contexto/slack/arquitetura.md`, linhas 122 e 126 (2021-08-10) | Tratam só da sessão |
| Commit `4e96d46` (2021-08-17), título "feat: sessões no redis" | Muda a sessão e também o padrão de cache, em `.env.example` e `config/cache.php` |

As duas fontes concordam quanto à sessão. A diferença é de alcance. Por leitura de código, o cache era usado naquele momento pela trava de lembretes duplicados (`app/Console/Commands/EnfileirarLembretes.php`, ver ADR-004), pelo `withoutOverlapping` do agendamento (`app/Console/Kernel.php`) e pelo limite de requisições da API (`app/Http/Kernel.php`, `throttle:api`).

**Motivo de o cache ter mudado junto: Needs Input.** Nenhuma fonte consultada o explica.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| Commit `c5c258b` (`config/session.php`, `.env.example`) | 2019-04-01 | Sessão em arquivo desde o início |
| `docs/ARQUITETURA.md`, linha 59 (escrita em `fd9a487`) | 2019-06-14 | Login e sessão em arquivo |
| `contexto/slack/arquitetura.md`, linha 105 | 2021-06-07 | ElastiCache em uso na AWS |
| `contexto/slack/arquitetura.md`, linhas 113 e 117-120 | 2021-08-10 | Segunda instância, logouts, causa apontada e retirada provisória |
| `contexto/slack/arquitetura.md`, linhas 122 e 126 | 2021-08-10 | Decisão e forma de aplicá-la |
| Commit `4e96d46` (`config/session.php`, `config/cache.php`, `.env.example`) | 2021-08-17 | Sessão e cache no Redis |
| `contexto/slack/arquitetura.md`, linhas 131-132 | 2021-08-18 | Volta das duas instâncias e teste dos anexos |
| `docs/postmortems/2022-04-12-deploy-travado.md`, linha 30 | 2022-04-14 | ElastiCache para fila e sessões |
| `config/session.php:21`, `.env.example:22` | Estado em `683762f` | Decisão em vigor no código |
