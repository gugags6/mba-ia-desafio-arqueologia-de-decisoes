# Horalis — Arqueologia de Decisões

## Sobre o desafio

A Horalis é um SaaS de agendamento para clínicas. Este repositório tem o código, o histórico do Git e parte das conversas e atas do time, mas não tinha o registro das decisões. O trabalho foi reconstruir esse registro com apoio de IA: por que o sistema é assim, o que mudou no caminho e como ele está hoje.

O enunciado original estava neste arquivo e continua no commit `683762f`: [ver no GitHub](https://github.com/gugags6/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md) ou `git show 683762f:README.md`. As instruções para rodar a aplicação estão na versão anterior: `git show 683762f^:README.md`.

## Ferramentas utilizadas

### Ferramentas de IA

| Ferramenta | Papel |
|---|---|
| Claude Code, no VS Code, com o modelo Claude Opus 5.6 | Investigou o Git, os documentos e o código; preparou as fichas das decisões; auditou os rascunhos; redigiu o índice, o HLD, os diagramas e este README |
| Plugin `adrs-management`, do marketplace `devfullcycle/claude-mkt-place`: agente `adr-analyzer` | Mapeou o código em módulos e apontou decisões candidatas no módulo de dados |
| O mesmo plugin: agente `adr-generator` | Gerou o primeiro rascunho de cada uma das 14 ADRs, a partir de uma ficha com as fontes |

### Ferramentas de verificação

| Ferramenta | Papel |
|---|---|
| Git | Conferir hashes, datas, autores e caminhos no histórico |
| Scripts em Python e shell | Conferir citações, números de linha, links e relações entre as ADRs |
| PlantUML 1.2025.4 | Validar e desenhar os diagramas C4 |
| Biblioteca Mermaid 11 | Validar a sintaxe dos diagramas do índice e do HLD |

## Como a investigação foi conduzida

1. **Regras.** Antes de qualquer análise, a IA recebeu as fontes permitidas, a proibição de inventar e a obrigação de separar fato, inferência e lacuna.
2. **Inventário e histórico.** Leitura das fontes e dos 163 commits da `main`, organizados em um catálogo cronológico.
3. **Cruzamento.** Cada evento do Git foi ligado às atas, conversas, e-mails e ao postmortem.
4. **Seleção.** As decisões candidatas passaram pela regra dos 3 Es. Ficaram 14; as descartadas mais relevantes estão no índice.
5. **Divergências e estado atual.** As contradições entre fontes foram listadas, e a arquitetura do HEAD foi separada da histórica.
6. **ADRs, uma a uma.** Ficha com as fontes, rascunho, auditoria, autorização e só então o arquivo no repositório.
7. **Revisão do conjunto.** Numeração, datas, hashes, caminhos e relações das 14 ADRs, e depois o índice.
8. **HLD e C4.** Matriz de evidências, redação, revisão contra o código e validação dos diagramas.

## Estratégia de uso da IA

- **Autorização antes de gravar as ADRs e o HLD.** Os rascunhos ficavam fora do repositório até a auditoria ser aprovada.
- **Rascunho e auditoria separados.** O plugin escrevia, e a sessão principal reabria as fontes e classificava cada afirmação como sustentada, parcial ou sem suporte.
- **Lacuna declarada.** Quando as fontes não respondiam, a ADR recebeu `Needs Input` com o que falta saber.
- **Conflito à mostra.** Quando as fontes divergiam, a ADR registra as versões e, se possível, qual foi adotada e por quê.
- **Verificação por comando.** Hashes, caminhos, links e diagramas foram conferidos por execução, não só por leitura.

A aplicação e os testes não foram executados. O HLD e os diagramas descrevem o que o código mostra.

## Prompts utilizados

Trecho das regras dadas no início, que valeram para todo o trabalho:

```text
4. Nunca invente:
   - motivo de uma decisão;
   - alternativas consideradas;
   - consequências que não estejam apoiadas nas fontes;
   - data de decisão;
   - relação entre ADRs;
   - tecnologia, container, integração, fluxo ou componente;
   - hash de commit, caminho de arquivo ou conteúdo de documento.

5. O fato de uma implementação existir não prova por que ela foi escolhida.
   O fato de uma implementação ter sido removida não prova por que foi removida.
   Não use conhecimento genérico de arquitetura como evidência da Horalis.

6. Quando não houver evidência suficiente, escreva NEEDS INPUT e descreva
   precisamente qual informação falta. Não preencha com a explicação mais provável.
```

Prompt de auditoria, usado como modelo para as ADRs:

```text
Audite a ADR recém-criada como um avaliador rigoroso e cético.

Arquivo: docs/adrs/ADR-NNN-titulo-em-kebab-case.md

Verifique:
- uma única decisão;
- nome e numeração;
- status permitido;
- data correta e sustentada;
- seções MADR obrigatórias;
- opções realmente documentadas;
- motivo sustentado por fonte;
- consequências sustentadas por fonte;
- Needs Input em lacunas;
- conflitos registrados;
- hash válido no Git;
- caminho válido no HEAD ou no histórico;
- links de relações válidos;
- relação recíproca na outra ADR, quando aplicável;
- ausência de decisões novas ou opiniões atuais.

Para cada afirmação, classifique:
SUPPORTED / PARTIALLY SUPPORTED / UNSUPPORTED.

Não corrija silenciosamente. Primeiro apresente os problemas com evidências.
Depois proponha alterações mínimas. Aguarde minha autorização para aplicar.
```

## Erros da IA identificados e correções

Os três erros apareceram nas auditorias que pedi antes de aceitar cada texto; a IA reabriu as fontes, e eu autorizei as correções.

### 1. Um upgrade ficou de fora da ADR-002

- **O que a IA escreveu:** o rascunho listava três upgrades do Laravel seguidos de um commit de correção: 6, 9 e 10.
- **O que denunciou:** o histórico do Git. O upgrade para o Laravel 8 (`2069974`, 2021-01-12) também teve correção dois dias depois (`110855e`). A mensagem desse commit não fala em upgrade, e a ficha preparada pela IA já o omitia.
- **Correção:** a [ADR-002](docs/adrs/ADR-002-monolito-laravel-com-telas-em-blade.md) lista os quatro.

### 2. Uma vantagem virou desvantagem na ADR-014

- **O que a IA escreveu:** o rascunho punha entre as consequências negativas que "o envio depende de um template aprovado no gerenciador da Meta".
- **O que denunciou:** a própria fonte citada (`contexto/slack/geral.md`, linha 97). Rafael fala do template para explicar por que "a Cloud API direta ficou simples".
- **Correção:** o item negativo saiu, e a [ADR-014](docs/adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md) registra a simplicidade como relato positivo.

### 3. A ordem da autenticação estava invertida no HLD

- **O que a IA escreveu:** ao descrever o fluxo da API, o rascunho listava o limite de requisições antes da autenticação.
- **O que denunciou:** a lista de prioridade de middlewares do Laravel 10.50.3, a versão do `composer.lock`. Ela põe a autenticação antes do limite. Por isso, nas rotas com token o limite é por usuário, e só a rota de login conta por IP.
- **Correção:** o fluxo, a tabela de segurança e o risco ligado ao IP foram ajustados no [HLD](docs/HLD.md).

## Estrutura da documentação

| Onde | O que tem |
|---|---|
| [`docs/adrs/README.md`](docs/adrs/README.md) | Índice: linha do tempo, grafo de relações e candidatos descartados |
| [`docs/adrs/`](docs/adrs/) | As 14 ADRs, de 2019 a 2023 |
| [`docs/HLD.md`](docs/HLD.md) | A arquitetura atual, com limitações e riscos |
| [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml) | C4 nível 1: contexto |
| [`docs/c4/horalis-c2.puml`](docs/c4/horalis-c2.puml) | C4 nível 2: contêineres |
| [`docs/c4/horalis-c3.puml`](docs/c4/horalis-c3.puml) | C4 nível 3: componentes da aplicação |

As fontes originais continuam em `contexto/`, `docs/ARQUITETURA.md` (de 2019, em parte desatualizado) e `docs/postmortems/`.

## Ordem recomendada de leitura

1. Este README.
2. O [índice das ADRs](docs/adrs/README.md), para ver a linha do tempo e as relações.
3. A [ADR-003](docs/adrs/ADR-003-um-schema-por-clinica.md), a [ADR-012](docs/adrs/ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md) e a [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md), que contam a maior mudança do sistema.
4. As demais ADRs, por assunto, como o índice sugere.
5. O [HLD](docs/HLD.md), para o estado atual.
6. Os diagramas C4, do nível 1 ao 3.

## Como validar a entrega

Rode os comandos na raiz do repositório.

```bash
# O enunciado original faz parte do histórico (saída 0)
git merge-base --is-ancestor 683762f main

# Um hash citado existe (sem erro)
git cat-file -e 827b1b7

# Um caminho citado existe no histórico (não volta vazio)
git log main --oneline -- app/Tenancy/GerenciadorSchemas.php

# Os diagramas C4 são válidos (saída 0); exige Java e o plantuml.jar
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

Os diagramas Mermaid do índice e do HLD podem ser vistos abrindo os arquivos no GitHub.
