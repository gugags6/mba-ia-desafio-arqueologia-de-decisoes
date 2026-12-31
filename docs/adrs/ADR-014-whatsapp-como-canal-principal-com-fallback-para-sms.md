# ADR-014: WhatsApp como canal principal com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **amends:** [ADR-006: Lembretes por SMS com Twilio](./ADR-006-lembretes-por-sms-com-twilio.md)
- **depends on:** [ADR-005: Interface CanalLembrete para os canais de lembrete](./ADR-005-interface-canal-lembrete.md)

## Contexto

Os lembretes de consulta saíam por SMS desde 2020 (ADR-006). Em 2020-03-10, Helena Duarte relatou que muitas clínicas pediam WhatsApp, e Juliana Prado observou que "whatsapp oficial hoje é bem burocrático". Helena pediu para deixar o envio preparado, e Rafael Lima propôs a interface `CanalLembrete`, em que o WhatsApp seria "só mais uma" implementação (`contexto/slack/arquitetura.md`, linhas 49-57; ADR-005).

Em 2023-09-12, Rafael anunciou o WhatsApp como canal principal em todas as clínicas. Informou também os números de um piloto com 40 clínicas, em julho e agosto: faltas de 18% para 11% (`contexto/slack/geral.md`, linhas 85-87).

## Opções consideradas

1. **Continuar só no SMS.** Thiago Fonseca perguntou, depois do anúncio, por que não ficar só no SMS, "já que funcionava". Rafael respondeu: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (linhas 93-94).
2. **WhatsApp por um BSP.** Segundo Juliana, o time olhou dois. Eles "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (linha 96). **Nomes dos dois BSPs: Needs Input.**
3. **WhatsApp direto pela Cloud API da Meta, com SMS de reserva** (escolhida). Rafael: "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (linha 97).

## Decisão

Usar o WhatsApp como canal principal dos lembretes, em todas as clínicas, e o SMS como reserva. O WhatsApp só vai para paciente com `aceita_whatsapp` marcado. Sem aceite, ou se a mensagem falhar, sai o SMS (`contexto/slack/geral.md`, linhas 85-86). O envio pelo WhatsApp é feito direto na Cloud API da Meta, sem BSP.

O motivo registrado para não ficar só no SMS é o custo por mensagem e a menor leitura pelos pacientes (linha 94).

### Execução

| Data | Registro |
|---|---|
| 2023-09-05 | `174d1ba`, de Marcos Teixeira: canal `WhatsAppCloud`, que envia um template pela Cloud API, e sua configuração. O canal ainda não era selecionável pela aplicação (leitura de código) |
| 2023-09-06 | `e1dc55f`, de Beatriz Nogueira: coluna `aceita_whatsapp`, com padrão `false`, e o aceite no cadastro do paciente no painel |
| 2023-09-12 16:00 | `16d93d2`, de Marcos: cadeia `CanalComFallback`, com os canais `['whatsapp', 'sms']`; a interface ganha o método `aceita` |
| 2023-09-19 | `0e38e8f`, de Marcos: testes da cadeia, incluindo paciente sem aceite e falha do WhatsApp |
| 2023-12-05 | `5b4aca3`, de Juliana: remove o `EmailCanal`, que já estava fora da seleção de canais desde `16d93d2` |

Pela leitura do código no estado `683762f`:

- A cadeia tenta, na ordem, cada canal que aceita o paciente e para no primeiro envio sem erro. Se nenhum enviar, lança `FalhaNoEnvioDoLembrete`, e o campo `lembrete_enviado_em` não é gravado.
- O WhatsApp aceita o paciente que tem `aceita_whatsapp` marcado e telefone preenchido.
- O envio real depende de `LEMBRETES_WHATSAPP_DRIVER` e `LEMBRETES_SMS_DRIVER`, cujo padrão no repositório é `log`.

## Consequências

Os números do piloto, a alteração pequena no job, a avaliação sobre a interface e a simplicidade da integração são relatos das fontes. Nos demais itens, a classificação é inferência.

### Positivas

- **Menos faltas no piloto (relato).** De 18% para 11%, em 40 clínicas, em julho e agosto (`contexto/slack/geral.md`, linha 87). Rafael associa os 18% ao SMS (linha 94). As fontes não descrevem como a comparação foi feita; por inferência, não dá para atribuir toda a queda ao canal.
- **Pouca mudança no job.** Marcos: "quase não mexemos no job" (linha 90). Os commits `174d1ba` a `16d93d2` não alteram `app/Jobs` (leitura do histórico).
- **A interface de 2020 foi aproveitada.** Juliana: "a interface de 2020 se pagou" (linha 91).
- **Integração direta simples (relato).** Rafael: "a Cloud API direta ficou simples" (linha 97).

### Negativas

- **O alcance do WhatsApp depende do aceite.** A coluna nasce `false`. No repositório, o painel grava o aceite no cadastro de um paciente novo, e não há rota para editar um paciente já cadastrado (leitura de código). **Como os pacientes já cadastrados deram o aceite: Needs Input.**

**Custo por mensagem do WhatsApp e custo total dos lembretes depois da mudança: Needs Input.** As fontes consultadas não os registram.

## Divergências entre fontes

Nos itens abaixo, vale o Slack para o que foi decidido e o código para o que foi implementado.

### Piloto antes do código

| Fonte | Versão |
|---|---|
| Slack, 2023-09-12 10:02 | Piloto com 40 clínicas em julho e agosto |
| Histórico do Git | O canal de WhatsApp aparece em 2023-09-05 (`174d1ba`) e só é ligado à aplicação em 2023-09-12 (`16d93d2`); não há seleção por clínica |

**Como o piloto foi executado: Needs Input.**

### Hora da entrada

O anúncio de 2023-09-12, às 10:00, diz "a partir de hoje". O commit `16d93d2`, que liga o WhatsApp à aplicação, é das 16:00 do mesmo dia. As fontes não registram a hora da publicação em produção.

### Aceite no app

Beatriz escreveu que o aceite "no app entra na próxima versão" (linha 92). Neste repositório, o aceite só existe no painel; a API não o recebe (leitura de código). O app não está no repositório.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/slack/arquitetura.md`, linhas 49-57 | 2020-03-10 | Pedido de WhatsApp e preparação da interface |
| `contexto/slack/geral.md`, linhas 85-92 | 2023-09-12 | Decisão, piloto, job e aceite |
| `contexto/slack/geral.md`, linhas 93-97 | 2023-09-12 | Opções e motivos |
| Commit `174d1ba` | 2023-09-05 | Canal pela Cloud API |
| Commit `e1dc55f` | 2023-09-06 | Aceite no cadastro |
| Commit `16d93d2` | 2023-09-12 | Cadeia com fallback |
| Commit `0e38e8f` | 2023-09-19 | Testes |
| Commit `5b4aca3` | 2023-12-05 | Remoção do canal de e-mail |
| `app/Lembretes/CanalComFallback.php:32-59`; `app/Lembretes/FabricaDeCanais.php:12-34` | Estado em `683762f` | Cadeia e driver `log` |
| `app/Lembretes/Canais/WhatsAppCloud.php:19-52`; `config/lembretes.php:7-22` | Estado em `683762f` | Aceite, chamada à API e configuração |
| `app/Jobs/EnviarLembreteAgendamento.php:36-38` | Estado em `683762f` | Envio e marcação do lembrete |
| `routes/web.php:33-36` | Estado em `683762f` | Rotas de paciente |
