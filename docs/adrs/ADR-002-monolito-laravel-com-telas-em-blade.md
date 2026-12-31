# ADR-002: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Participantes:** Helena Duarte, Rafael Lima e Juliana Prado (ata do kickoff técnico)

## Contexto

No kickoff técnico de 2019-04-02, o escopo combinado com três clínicas parceiras incluía agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório mensal simples. O prazo era de três meses, com as parceiras em produção no começo de julho, e foi apresentado como inegociável. O app para o paciente ficou fora do MVP (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 1).

O projeto já existia desde a véspera: `c5c258b` criou a aplicação em Laravel 5.8, e `92b00f0` retirou o front-end do esqueleto, com a mensagem "remove frontend do skeleton, vamos de blade puro".

Esta ADR trata somente da forma de construir a aplicação e as telas do painel. Banco de dados, isolamento entre clínicas e a API de 2021 são outras decisões.

## Opções consideradas

1. **Monólito em PHP com Laravel e telas renderizadas no servidor em Blade** (adotada).
2. **Back-end em Node com uma SPA em React.** Descartada porque ninguém do time tinha experiência real com essa combinação e o prazo do MVP não comportava a curva de aprendizado (ata, seção 2).

**Outras alternativas: Needs Input.** Falta saber se outros frameworks PHP ou outras formas de montar as telas foram avaliados. A ata registra apenas as duas opções acima.

## Decisão

Construir um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado.

A ata registra três motivos:

- Rafael e Juliana dominavam PHP e Laravel e já tinham entregado projetos assim;
- com três meses de prazo, não havia espaço para aprender uma stack nova nem para manter dois projetos (API e front);
- as telas do MVP eram formulários e listagens, sem necessidade de interface muito dinâmica.

Rafael deixou uma ressalva: poderia fazer sentido rever a escolha se houvesse app ou front mais rico, "mas não agora". Em 2021-02-17, com o escopo do app do paciente fechado, ele registrou: "tudo blade. a api mora no mesmo monolito, em routes/api.php" (`contexto/slack/arquitetura.md`, linha 82).

**Revisão da ressalva: Needs Input.** Falta saber se o time reavaliou as telas em Blade nesse momento. A conversa de 2021 trata da API, não do painel.

O status Accepted é inferido do código: no commit `683762f`, `composer.json` exige `laravel/framework` `^10.10`, as telas do painel são views Blade e nenhum arquivo `.js`, `.vue` ou `package.json` está versionado. O JavaScript encontrado nas telas é um `onchange` embutido em `resources/views/agenda/index.blade.php`.

`docs/ARQUITETURA.md`, de julho de 2019, previa separar a agenda num microsserviço em 2020. Em `683762f` a agenda continua na mesma aplicação (`app/Http/Controllers/AgendaController.php`), e a busca pelo termo no histórico do código não encontrou a separação. **Motivo de o plano não ter seguido: Needs Input.**

## Consequências

As fontes não trazem uma avaliação do time sobre os efeitos da escolha. Os itens abaixo partem de fatos verificáveis; ligá-los a esta decisão e classificá-los como positivos ou negativos é inferência.

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01, dentro do prazo combinado (`contexto/slack/arquitetura.md`, linha 9). O relatório mensal previsto no escopo não aparece no código dessa época; o primeiro commit de relatório é `da7e7f6` (2024-02-06).
- O painel dispensou um projeto de front-end e um build de JavaScript próprios. `docs/ARQUITETURA.md` registra isso em julho de 2019, e os arquivos versionados em `683762f` confirmam.

### Negativas

- Os quatro upgrades do framework no histórico foram seguidos, dois dias depois, de um commit de correção:
  - Laravel 6 (`5f57d55`, 2019-12-10) e `607f9c8` (2019-12-12), que troca os helpers de texto e de array;
  - Laravel 8 (`2069974`, 2021-01-12) e `110855e` (2021-01-14), que adapta seeders e factories;
  - Laravel 9 (`9cae2ef`, 2022-09-13), que também elevou o `flysystem-aws-s3-v3` para a versão 3, e `d83fcc2` (2022-09-15), que ajusta o código de anexos;
  - Laravel 10 (`40d1dc9`, 2023-07-11) e `9e96e89` (2023-07-13), "tipos de retorno depois do upgrade", que altera 25 arquivos.

**Benefícios e desvantagens percebidos pelo time: Needs Input.** Falta um registro de como o time avaliou o monólito e as telas em Blade depois da adoção.

## Divergências entre fontes

As fontes trazem duas datas para a decisão:

| Data | Fonte | O que mostra |
|---|---|---|
| 2019-04-01 | Commits `c5c258b` (10:12) e `92b00f0` (16:40) | Projeto Laravel criado e front-end do esqueleto removido |
| 2019-04-02 | Ata do kickoff (14h às 16h10), seção 2 | "Decidido", com motivos e alternativa |

**Data adotada: 2019-04-02.** A ata é o registro formal da decisão, com participantes, motivos e a alternativa descartada, e foi escrita no dia da reunião. Os commits mostram que Rafael já trabalhava nessa direção na véspera.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/atas/2019-04-02-kickoff-tecnico.md`, seções 1 e 2 | 2019-04-02 | Prazo, escopo, decisão, motivos e alternativa |
| Commits `c5c258b`, `92b00f0` | 2019-04-01 | Projeto em Laravel e remoção do front-end do esqueleto |
| `contexto/slack/arquitetura.md`, linha 9 | 2019-07-01 | MVP no ar para as três parceiras |
| `docs/ARQUITETURA.md` | julho de 2019 | Monólito em Blade, sem build; plano de microsserviço |
| `contexto/slack/arquitetura.md`, linha 82 | 2021-02-17 | Painel em Blade e API no mesmo monólito |
| Commits `5f57d55`, `607f9c8` | 2019-12-10 e 2019-12-12 | Upgrade para Laravel 6 e correções |
| Commits `2069974`, `110855e` | 2021-01-12 e 2021-01-14 | Upgrade para Laravel 8 e correções |
| Commits `9cae2ef`, `d83fcc2` | 2022-09-13 e 2022-09-15 | Upgrade para Laravel 9 e correções |
| Commits `40d1dc9`, `9e96e89` | 2023-07-11 e 2023-07-13 | Upgrade para Laravel 10 e correções |
| `composer.json`, `resources/views/agenda/index.blade.php`, `app/Http/Controllers/AgendaController.php` | commit `683762f` | Laravel e Blade em uso |
