# ADR-006: Lembretes por SMS com Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **depends on:** [ADR-005: Interface CanalLembrete para os canais de lembrete](./ADR-005-interface-canal-lembrete.md)
- **amended by:** [ADR-014: WhatsApp como canal principal com fallback para SMS](./ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)

## Contexto

Os lembretes de consulta eram enviados por e-mail. Em 2020-03-10, Helena Duarte relatou que tinha conversado com seis clínicas e que "todas falam a mesma coisa: paciente não lê e-mail". Disse também que a Odonto Vila Mariana havia medido e que as faltas tinham subido "pra 22% em fevereiro", número de uma única clínica. As clínicas pediam SMS, e muitas pediam WhatsApp (`contexto/slack/arquitetura.md`, linhas 46-49).

Esta ADR trata somente de enviar os lembretes por SMS usando o Twilio. A forma de isolar o meio de envio está na ADR-005. A adoção do WhatsApp, em 2023, é outra decisão (ADR-014), que deixou o SMS como canal reserva. O SMS continua em uso, por isso o status é Accepted.

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário.** Marcos Teixeira sugeriu, por exemplo, "mandar 24h antes e de novo 2h antes". Helena respondeu que achava que não resolvia, porque o paciente não abria o e-mail, e Rafael Lima concordou (linhas 51-53).
2. **WhatsApp.** Juliana Prado observou que "whatsapp oficial hoje é bem burocrático". Não foi adotado então; Helena pediu para deixar o envio preparado para "um dia" (linhas 50 e 55).
3. **SMS por um provedor externo, o Twilio** (escolhida).

**Outros provedores de SMS avaliados: Needs Input.** A conversa cita somente o Twilio.

## Decisão

Enviar os lembretes por SMS, usando o Twilio.

Sobre o SMS, Rafael escreveu que "ficar só no e-mail não resolve as faltas. vamos de SMS" (linha 53), e Juliana, que "sms dá pra fazer rápido" (linha 50). Sobre o provedor: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro" (Rafael, linha 54).

A implementação, de Marcos Teixeira, veio nos commits seguintes:

| Commit | Data e hora (-03:00) | Conteúdo |
|---|---|---|
| `8aad430` | 2020-03-12 15:30 | Canal de SMS que chama a API do Twilio por HTTP, com a biblioteca Guzzle; o canal é escolhido por `LEMBRETES_CANAL`, ainda com padrão `email` |
| `ecca671` | 2020-03-16 11:00 | O padrão passa a ser `sms`; o `.env.example` ganha `LEMBRETES_CANAL=sms` e as variáveis do Twilio |

Em 2020-03-16, às 11:45, Marcos informou: "SMS em produção nas 3 parceiras primeiro. o resto na semana que vem se não aparecer problema" (linha 65).

No estado `683762f`, o canal está em `app/Lembretes/Canais/SmsTwilio.php` e é o segundo da lista `['whatsapp', 'sms']` em `config/lembretes.php`. O envio real depende da configuração `LEMBRETES_SMS_DRIVER`, cujo padrão no repositório é `log`.

## Consequências

Os fatos abaixo vêm das fontes citadas. A desvantagem de custo e leitura foi apontada por Rafael. Nos demais itens, a classificação é inferência.

### Positivas

- **SMS em produção seis dias após a decisão.** Entre 2020-03-10 e 2020-03-16, nas três clínicas parceiras. A ligação com a expectativa de que "sms dá pra fazer rápido" é inferência.

**Efeito do SMS sobre as faltas: Needs Input.** As fontes consultadas não trazem uma medição desse efeito. Os 22% de 2020 (uma clínica, fevereiro) e os 18% citados em 2023 (piloto de 40 clínicas, julho e agosto) não são comparáveis. Em 2023-09-12, Rafael associou os 18% ao SMS: "o SMS é o 18% do piloto" (`contexto/slack/geral.md`, linha 94).

### Negativas

- **Custo e leitura.** Em 2023-09-12, Rafael registrou que o SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md`, linha 94). Em 2020-03-11, Helena perguntou o preço e Marcos respondeu "uns centavos, te mando a planilha" (`contexto/slack/arquitetura.md`, linhas 63-64). **Custo por SMS: Needs Input.** A planilha não está nas fontes consultadas.
- **Dependência da disponibilidade do Twilio.** Em 2024-03-12, Thiago Fonseca relatou que, na tarde anterior, o Twilio ficou instável e houve jobs de lembrete presos e alguns repetidos. A explicação dele para os jobs e o ajuste (`83763e2`) estão na ADR-004.
- **Formato do telefone.** `8aad430` já removia a formatação e acrescentava `+55`. `13eb367` (2020-09-09, "corrige telefone sem ddd no sms") passou a pôr o DDD 11 em números sem DDD e a não repetir o `55`.

## Divergências entre fontes

### SMS só nas três parceiras no início

| Fonte | Versão |
|---|---|
| Slack, 2020-03-10 10:27 | Rafael: "um canal pra todo mundo, configurado no .env" |
| Slack, 2020-03-16 11:45 | SMS em produção "nas 3 parceiras primeiro", e o resto na semana seguinte |
| Commits `8aad430` e `ecca671` | Um único canal para toda a instalação, definido por `LEMBRETES_CANAL`; não há seleção por clínica |

O código desses commits não mostra como o SMS teria ficado restrito a três clínicas. Uma restrição feita fora do repositório não pode ser descartada.

**Como o envio foi restrito às três parceiras: Needs Input.**

**Entrada do SMS nas demais clínicas: Needs Input.** Marcos a previu para a semana seguinte, mas as fontes não confirmam a data.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| `contexto/slack/arquitetura.md`, linhas 46-59 | 2020-03-10 | Contexto, opções, decisão e canal único |
| `contexto/slack/arquitetura.md`, linhas 62-65 | 2020-03-11 e 2020-03-16 | Conta do Twilio, pergunta sobre custo e entrada em produção |
| Commit `8aad430` (`app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, provider, `composer.json`) | 2020-03-12 | Canal de SMS pelo Twilio |
| Commit `ecca671` (`config/lembretes.php`, `.env.example`) | 2020-03-16 | SMS como padrão |
| Commit `13eb367` (`app/Lembretes/Telefone.php`) | 2020-09-09 | Correção do telefone |
| Commit `16d93d2` (`config/lembretes.php`) | 2023-09-12 | SMS passa a ser o canal reserva |
| `contexto/slack/geral.md`, linhas 85-87 e 94 | 2023-09-12 | WhatsApp como principal, números do piloto e avaliação do SMS |
| `contexto/slack/arquitetura.md`, linhas 162-167 e commit `83763e2` | 2024-03-12 | Instabilidade do Twilio e ajuste dos jobs |
