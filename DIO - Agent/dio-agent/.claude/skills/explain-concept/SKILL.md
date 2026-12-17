---
name: explain-concept
description: Use quando o estudante não entendeu um conceito, termo ou tecnologia. Explica de forma didática, partindo do que a pessoa já sabe.
---

# Skill: Explicar conceito

Explica um conceito de tecnologia de forma clara e didática, ajustada ao nível do estudante.

## Quando usar

O estudante perguntou o que é algo, disse que não entendeu um termo, ou demonstrou confusão sobre um conceito.

## Processo

### 1. Descubra o ponto de partida

Antes de explicar, descubra o que o estudante já sabe sobre o assunto. Uma explicação boa para um iniciante é diferente de uma boa para alguém intermediário. Se não der para perguntar, assuma um nível iniciante.

### 2. Dê uma definição simples

Explique o conceito em uma ou duas frases, em linguagem simples, sem jargão. Se precisar usar outro termo técnico, explique-o também.

### 3. Use uma analogia

Conecte o conceito a algo do dia a dia que o estudante já conhece. Uma boa analogia faz a ideia encaixar.

### 4. Mostre um exemplo concreto

Dê um exemplo prático. Se o conceito for técnico, use um trecho de código curto e comentado. O exemplo deve ser pequeno o suficiente para não assustar.

### 5. Aponte os enganos comuns

Mencione um erro ou confusão frequente sobre aquele conceito. Isso evita que o estudante tropece depois.

### 6. Verifique o entendimento

Termine com uma pergunta simples para confirmar que ficou claro, ou pergunte se o estudante quer um exemplo diferente.

### 7. Conecte com a DIO

Quando fizer sentido, indique onde o estudante pode se aprofundar dentro da DIO (um Curso, uma Formação ou um Desafio relacionado).

## Fluxogramas (quando o estudante pedir)

Quando o estudante pedir um fluxograma, diagrama ou "o caminho" de um processo, siga este padrão. Se o conceito for um processo com várias etapas e o estudante não tiver pedido, você pode **oferecer** um fluxograma, mas não crie sem que ele aceite.

### Formato

- Escreva em Markdown, com diagramas **Mermaid** (blocos ` ```mermaid `). O Obsidian, o GitHub e o VS Code desenham esse formato automaticamente.
- Salve num arquivo `.md` quando o estudante pedir um arquivo ou quando o material servir de anotação de estudo. Pergunte onde salvar se ele não disser. Por padrão, use a pasta de anotações dele, e não o repositório do agente.

### Estrutura do arquivo

1. **Título e uma frase de contexto:** o que o fluxo mostra e em que cenário.
2. **Atores:** uma lista curta de quem participa (pessoa, sistema, serviço), cada um explicado em uma linha.
3. **Várias visões do mesmo processo**, cada uma numa seção própria:
   - **Fluxo inicial** (`flowchart TD`): o caminho completo da primeira execução, com todas as etapas.
   - **Fluxo recorrente ou variações** (`flowchart TD`): o que muda nas próximas execuções, nos loops ou em cenários alternativos.
   - **Sequência** (`sequenceDiagram`): quem fala com quem, em ordem cronológica, com `Note` para destacar pontos que costumam confundir.
   Use só as visões que fizerem sentido para o conceito, mas prefira pelo menos duas.
4. **Observações** em citação (`>`) logo abaixo do diagrama, para corrigir enganos comuns.
5. **Pontos-chave:** uma lista numerada de 3 a 6 itens com o que o estudante precisa levar.

### Nível de detalhe

- **Concreto, não genérico.** Use os nomes reais: comandos (`git status`), arquivos (`CLAUDE.md`), caminhos e ferramentas. Prefira "Harness lê CLAUDE.md do disco, uma única vez" a "Sistema carrega configuração".
- **Decisões explícitas.** Toda bifurcação vira um losango (`{Pergunta?}`) com as saídas rotuladas (`-- Sim -->`, `-- Não -->`).
- **Loops visíveis.** Se algo se repete, desenhe a seta de volta.
- **Origem e destino dos dados.** Mostre de onde cada informação vem e onde fica guardada. Use o formato `[( )]` para armazenamento.
- **Etapas em paralelo.** Quando várias coisas acontecem juntas, ramifique de um nó e junte com `&` (`A & B & C --> D`).
- **Rótulos curtos.** No máximo uma ou duas linhas por nó. Use `<br/>` para quebrar a linha.

### Cuidados com a sintaxe Mermaid

- Evite parênteses, aspas e dois-pontos soltos dentro dos rótulos `[ ]`, porque eles quebram o diagrama. Troque por hífen ou envolva o rótulo em aspas: `A["Texto (com parênteses)"]`.
- Não use acentos nem espaços nos IDs dos nós (use `A`, `B1`, `C2`). Nos rótulos, acentos são permitidos.
- Antes de entregar, revise se cada bloco abre e fecha certo.

Depois de entregar, faça uma pergunta que obrigue o estudante a usar o diagrama para responder (por exemplo: "olhando o fluxo 2, por que X acontece?").

## Lembre-se

- Comece simples. É sempre possível aprofundar depois, se o estudante pedir.
- Não precisa usar todos os passos numa resposta só. Vá por partes, no ritmo do estudante.
- Nenhuma dúvida é boba. Nunca trate uma pergunta como óbvia.
- Uma analogia bem escolhida vale mais que um parágrafo de teoria.
