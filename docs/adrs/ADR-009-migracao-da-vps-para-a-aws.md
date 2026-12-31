# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **relates to:** [ADR-004: Fila no Redis com worker dedicado](./ADR-004-fila-no-redis-com-worker-dedicado.md)
- **relates to:** [ADR-010: Anexos no S3 com URL temporária](./ADR-010-anexos-no-s3-com-url-temporaria.md)
- **relates to:** [ADR-011: Sessão no Redis](./ADR-011-sessao-no-redis.md)

## Contexto

Desde o início, a hospedagem era uma VPS contratada por Rafael Lima, que cuidava do servidor e dos backups (`contexto/atas/2019-04-02-kickoff-tecnico.md`, linha 48). O documento de arquitetura de julho de 2019 descreve a produção em uma única VPS, com nginx, PHP-FPM, PostgreSQL e cron (`docs/ARQUITETURA.md`, seção Infraestrutura).

Há registros de problemas e limites da VPS, mas nenhuma fonte consultada os liga à migração:

- em 2020-02-11, Juliana Prado disse que o SMTP da VPS ficava lento à tarde (`contexto/slack/arquitetura.md`, linha 16);
- em 2020-02-12, Rafael disse que o Postgres já ficava apertado na VPS à tarde (linha 25);
- em 2020-05-06, Marcos Teixeira avisou que o disco estava em 85% (linha 68); em 2020-05-11, Rafael informou que havia limpado e que estava em 52% (linha 71).

Esta ADR trata somente de hospedar a produção na AWS em vez da VPS.

**Motivo da migração: Needs Input.** Nenhuma fonte consultada diz por que a produção saiu da VPS, seja por necessidade técnica, de negócio ou de custo.

## Opções consideradas

1. **Permanecer na VPS.** Era a situação anterior. Não há registro de que tenha sido avaliada contra a migração.
2. **Hospedar a produção na AWS** (adotada).

Em 2020-02-12, ao discutir a fila, Rafael descartou abrir uma conta na AWS com essa única finalidade: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (linha 28). A conversa era sobre a fila, não sobre mudar a hospedagem.

**Alternativas avaliadas: Needs Input.** Falta saber se houve comparação com a permanência na VPS ou com outros destinos, e com quais critérios.

## Decisão

Hospedar a produção na AWS em vez da VPS.

O registro é posterior à execução. Em 2021-06-07, às 09:35, Rafael escreveu: "e pra registrar aqui: a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (linha 105). Por inferência do calendário, a sexta é 2021-06-04, e o dia 30 é 30 de junho de 2021. Não foi encontrada confirmação de que a VPS tenha sido desligada.

A data desta ADR é a do registro, não a da decisão. **Quando a migração foi decidida e por quem: Needs Input.** As fontes consultadas mostram a conclusão, mas não a discussão nem a aprovação.

Dois commits ficam em torno do registro:

| Commit | Data e hora (-03:00) | Autor | Conteúdo |
|---|---|---|---|
| `69b2887` | 2021-05-11 16:00 | Rafael Lima | "configuração para rodar atrás do load balancer": passa a confiar em qualquer proxy (`app/Http/Middleware/TrustProxies.php`) e muda o canal de log do `.env.example` para `stderr` |
| `cad4e26` | 2021-06-08 10:30 | Thiago Fonseca | "chore: remove script de deploy da vps": remove `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` e a seção Deploy do `README.md` |

Ligar `69b2887` à preparação para a AWS é inferência: o commit não cita a AWS. A confiança em qualquer proxy foi retirada depois, em `40d1dc9` (2023-07-11), no upgrade para o Laravel 10, e as fontes não explicam por quê. Na busca feita no repositório, não foi encontrada definição da infraestrutura AWS.

## Consequências

A classificação como positiva ou negativa é inferência. Nenhuma fonte consultada apresenta um resultado como ganho ou perda da migração.

### Positivas

- **Banco e Redis em serviços gerenciados.** O postmortem de 2022 descreve o PostgreSQL no RDS e o Redis no ElastiCache como gerenciados (`docs/postmortems/2022-04-12-deploy-travado.md`, seção Contexto da infraestrutura).

**Ganhos obtidos com a migração: Needs Input.** Nenhuma fonte consultada os aponta ou mede.

### Negativas

- **O procedimento de deploy da VPS deixou de valer.** `cad4e26` retirou do repositório o script de deploy por SSH, o crontab e a configuração do supervisor usados na VPS. Na busca feita no histórico, não foi encontrada definição de pipeline que os substitua, embora o postmortem de 2022 cite uma (`docs/postmortems/2022-04-12-deploy-travado.md`, seção Contexto da infraestrutura).
- **O disco local e a sessão em arquivo não serviram a duas instâncias.** Thiago subiu a segunda instância atrás do balanceador no fim do dia anterior a 2021-08-10 (linha 113), e nesse dia apareceram anexos com erro 404 e usuários deslogados (linhas 114-118). A equipe voltou a uma instância (linhas 119-120) e restabeleceu as duas até 2021-08-18 (linha 131), depois de tratar anexos e sessão, que são outras decisões. O problema vem do uso de duas instâncias, e sua relação com a mudança de hospedagem é indireta.

O postmortem de 2022 descreve a produção com RDS, ElastiCache (para fila e sessões), duas instâncias atrás de um balanceador e um contêiner de worker.

## Divergências entre fontes

### Quem fazia os backups da VPS

| Fonte | Versão |
|---|---|
| `contexto/atas/2019-04-02-kickoff-tecnico.md`, linha 48 (2019-04-02) | Rafael "cuida do servidor e dos backups" |
| `docs/ARQUITETURA.md`, linha 63 (julho de 2019) | "backup diário do banco feito pelo provedor" |
| `contexto/slack/arquitetura.md`, linhas 68-69 (2020-05-06) | Marcos pergunta quem cuida dos backups, e Rafael responde: "eu. tem dump velho lá, limpo hoje" |

As versões podem ser complementares, e nenhuma é adotada. Não afetam a decisão de migrar.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/atas/2019-04-02-kickoff-tecnico.md`, linha 48 | 2019-04-02 | Hospedagem inicial em VPS |
| `docs/ARQUITETURA.md`, seção Infraestrutura (última alteração em `dd800dc`) | 2019-07-03 | Produção em uma única VPS |
| Commit `48fa4b5` (`scripts/deploy.sh`, `scripts/crontab`) | 2019-06-25 | Deploy e cron na VPS |
| `contexto/slack/arquitetura.md`, linhas 16, 25, 68, 69 e 71 | 2020-02-11 a 2020-05-11 | Registros sobre a VPS, sem ligação documentada com a migração |
| `contexto/slack/arquitetura.md`, linha 28 | 2020-02-12 | Fala sobre abrir conta na AWS |
| Commit `69b2887` | 2021-05-11 | Ajuste para rodar atrás de balanceador |
| Commit `40d1dc9` (`app/Http/Middleware/TrustProxies.php`) | 2023-07-11 | Retirada da confiança em qualquer proxy |
| `contexto/slack/arquitetura.md`, linha 105 | 2021-06-07 | Conclusão da migração |
| Commit `cad4e26`; `README.md` no commit anterior (`cad4e26^`), seção Deploy | 2021-06-08 | Remoção do deploy na VPS |
| `contexto/slack/arquitetura.md`, linhas 113-120 e 131 | 2021-08-10 a 2021-08-18 | Segunda instância e seus efeitos |
| `docs/postmortems/2022-04-12-deploy-travado.md`, seção Contexto da infraestrutura | 2022-04-14 | Composição da produção na AWS |
| `contexto/slack/arquitetura.md`, linha 159 | 2024-02-07 | Atualização do RDS agendada, sinal de uso posterior |
