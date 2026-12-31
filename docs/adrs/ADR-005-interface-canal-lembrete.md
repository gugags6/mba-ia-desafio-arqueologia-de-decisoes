# ADR-005: Interface CanalLembrete para os canais de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10

## Contexto

Até então o job de envio mandava o lembrete por e-mail, chamando diretamente o envio de e-mail do Laravel (`app/Jobs/EnviarLembreteAgendamento.php`, commit `2fb26b9`, 2020-02-13).

Em 2020-03-10, Helena Duarte relatou que seis clínicas diziam que os pacientes não liam o e-mail, e o time decidiu enviar SMS pelo Twilio (`contexto/slack/arquitetura.md`). Na sequência, às 10:22, Helena pediu: "um dia vai ter WhatsApp, deixa preparado".

Esta ADR trata somente de como isolar o job do meio de envio. A adoção do SMS com o Twilio e a do WhatsApp são outras decisões (ADR-006 e ADR-014).

## Opções consideradas

1. **O job chamar o Twilio diretamente.** Descartada por Rafael Lima: "então o job não chama o Twilio direto".
2. **Uma interface de canal, com o e-mail e o SMS como implementações** (escolhida). Rafael previu: "quando vier whatsapp é só mais uma".

**Outras opções de desenho: Needs Input.** Nas fontes consultadas, não há registro de outras alternativas para isolar o job.

Na mesma conversa, Juliana Prado perguntou se a clínica escolheria o canal. Rafael respondeu: "por enquanto simples: um canal pra todo mundo, configurado no .env". Trata-se de como escolher o canal, e não de uma alternativa à interface.

## Decisão

Criar a interface `CanalLembrete`, em resposta ao pedido de deixar o envio preparado para o WhatsApp. O job não chama o Twilio diretamente. Nas palavras de Rafael, em 2020-03-10 às 10:24: "cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela".

A implementação veio nos commits seguintes:

| Commit | Data e hora (-03:00) | Conteúdo |
|---|---|---|
| `850b301` | 2020-03-10 10:40 | Interface e canal de e-mail; o job passa a receber a interface e a montar o texto da mensagem; o provider liga a interface ao canal de e-mail; a classe e o template de e-mail anteriores são removidos |
| `8aad430` | 2020-03-12 15:30 | Canal de SMS pelo Twilio, implementado por Marcos Teixeira, com escolha do canal por `LEMBRETES_CANAL`; o job não é alterado |

No estado `683762f`, a interface está em `app/Lembretes/CanalLembrete.php`, com `nome`, `aceita` e `enviar`. O canal de e-mail deixou de ser usado em `16d93d2` (2023-09-12), e o arquivo foi removido em `5b4aca3` (2023-12-05).

## Consequências

Os fatos abaixo vêm das fontes citadas. A avaliação positiva sobre novos canais é de Juliana. Nos demais itens, a ligação com esta decisão e a classificação são inferência.

### Positivas

- **Canais novos sem alterar o job.** O SMS (`8aad430`) e o WhatsApp (`174d1ba`, 2023-09-05, e `16d93d2`, 2023-09-12) entraram sem mudança em `app/Jobs/EnviarLembreteAgendamento.php` nesses commits. Em 2023-09-12, Juliana registrou: "a interface de 2020 se pagou" (`contexto/slack/geral.md`).
- **Composição de canais.** O canal de log para desenvolvimento (`8e6ba6a`, 2020-07-08) e a cadeia com fallback (`16d93d2`) também implementam a interface, envolvendo outros canais (leitura do código).

### Negativas

- **A interface precisou crescer.** O WhatsApp com fallback para SMS não entrou só como mais uma implementação: `16d93d2` acrescentou `aceita` à interface, alterou as quatro implementações então existentes (e-mail, log, SMS e WhatsApp) e criou a cadeia com fallback.
- **Lembrete marcado como enviado sem envio (leitura do código, não relato de incidente).** Em `850b301`, o job deixou de verificar se o paciente tinha e-mail, e o canal passou a retornar em silêncio quando não havia. O canal de SMS fez o mesmo para paciente sem telefone (`8aad430`). Nos dois casos, o job gravava `lembrete_enviado_em`. Em `16d93d2`, quando nenhum canal da cadeia consegue enviar, ela passa a lançar `FalhaNoEnvioDoLembrete`, e o job não chega a gravar o campo.
- **E-mail reduzido a texto simples (leitura do código).** No mesmo commit que criou a interface, `850b301`, o template HTML deu lugar a um texto montado no job. As fontes não explicam essa troca. A frase "Se não puder comparecer, avise a clínica." não passou para o texto novo, e o nome da clínica saiu do assunto.

## Divergências entre fontes

### Quanto o job mudou com o WhatsApp

| Fonte | Versão |
|---|---|
| Slack, 2023-09-12 10:05 | Marcos: "quase não mexemos no job" |
| Commits `174d1ba` e `16d93d2` | Nenhum dos dois altera o arquivo do job |

É uma diferença de ênfase. Para o que mudou nos commits, vale o Git.

## Evidências

| Evidência | Data | O que sustenta |
|---|---|---|
| Commit `2fb26b9` (`app/Jobs/EnviarLembreteAgendamento.php`) | 2020-02-13 | Envio direto por e-mail antes da interface |
| `contexto/slack/arquitetura.md` | 2020-03-10 | Contexto, pedido sobre o WhatsApp, opções, decisão e escolha do canal |
| Commit `850b301` (`app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php`, job e provider; removidos `app/Mail/LembreteConsulta.php` e `resources/views/emails/lembrete.blade.php`) | 2020-03-10 | Interface, canal de e-mail e mudança no job |
| Commit `8aad430` (`app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`) | 2020-03-12 | SMS como segunda implementação |
| Commit `8e6ba6a` (`app/Lembretes/Canais/LogCanal.php`) | 2020-07-08 | Canal de log |
| Commit `174d1ba` (`app/Lembretes/Canais/WhatsAppCloud.php`) | 2023-09-05 | Canal de WhatsApp |
| Commit `16d93d2` (`app/Lembretes/CanalLembrete.php`, `app/Lembretes/CanalComFallback.php`) | 2023-09-12 | Ampliação da interface e fallback |
| `contexto/slack/geral.md` | 2023-09-12 | Avaliação posterior do time |
| Commit `5b4aca3` | 2023-12-05 | Remoção do canal de e-mail |
