Fiz o clone do projeto e descobri que tudo o que eu expliquei está dentro de um arquivo md, rs. 

### O que eu fiz: 
Ao invés de usar o hermes, eu preferi usar o claude code, por ser um harness que já está instalado dentro do meu VSCODE. Por conta disso, apaguei o "AGENTS.md" e movi tudo para o "CLAUDE.md". 

## Os primeiros passos: 
O primeiro pedido que eu fiz foi: preciso que vc me explique, como a Anthropic indica a arquitetura de uma pasta para o uso de um agente dentro de determinada tarefa.

a resposta dele foi: 
```
meu-projeto/
├── CLAUDE.md               ← instruções principais (identidade, regras, tom)
├── .mcp.json               ← servidores MCP (ferramentas externas) do projeto
└── .claude/
    ├── settings.json       ← permissões e hooks (automações)
    ├── skills/
    │   └── nome-da-skill/
    │       ├── SKILL.md    ← obrigatório: frontmatter + passo a passo
    │       ├── references/ ← documentos de apoio (opcional)
    │       ├── scripts/    ← código que a skill pode rodar (opcional)
    │       └── assets/     ← templates, imagens (opcional)
    └── agents/
        └── revisor.md      ← subagent: um especialista com contexto próprio
```

Na segunda pergunta tive uma resposta mais legal. Perguntei: quando eu chamei você nessa conversa, quais foram as suas primeiras ações no nível mais baixo, o que vc chamou, o que vc abriu, quais arquivos você leu primeiro, de onde, quais arquivos você leu, e onde armazenou tudo etc...

Resumindo a resposta dele: Quando eu enviei a msg, o harness juntou o que eu mandei, e enviou para o modelo, por meio da api da Anthropic, um pacote de texto com várias informações, entre elas o system prompt, o conteúdo do "CLAUDE.md", o caminho do arquivo que eu tinha aberto no momento (que nesse caso era o arquivo em questão), dados meus, uma lista de ferramentas que eu tenho MCP configurado. Depois disso a LLM processou todo esse texto e decidiu a sua primeira ação conforme tudo o que havia sido dito/enviado, e a primeira ação dela foi: 

``cat agent/persona.md | head -60      # li a persona
find . -path ./.git -prune -o -type f -print | sort   # listei os arquivos do projeto``

isso pq dentro do arquivo CLAUDE.md tem uma linha que manda ela fazer isso. 

Por último, pedi para ele criar um fluxograma do caminho que ele percorre para responder determinada msg. Segue abaixo a resposta dele: 
# Fluxo do Agente: da primeira mensagem às próximas

Caminho que uma mensagem percorre no Claude Code (extensão do VS Code) usando o projeto `dio-agent`.

**Atores:**
- **Você:** escreve a mensagem.
- **Harness:** o programa que roda o agente (aqui, a extensão do Claude Code). Monta o contexto, executa ferramentas e salva o histórico.
- **API / LLM:** o modelo da Anthropic. Recebe texto e devolve texto.

---

## 1. Primeira mensagem da sessão

```mermaid
flowchart TD
    A([Você envia a 1ª mensagem]) --> B[Harness inicia a sessão]

    B --> C1[Prompt de sistema e regras do Claude Code]
    B --> C2[Lê CLAUDE.md do disco - uma única vez]
    B --> C3[Roda git status]
    B --> C4[Coleta ambiente: data, SO, arquivo aberto no IDE]
    B --> C5[Lista ferramentas, MCPs e skills - só nome e descrição]
    B --> C6[Carrega a pasta memory/ - estava vazia]

    C1 & C2 & C3 & C4 & C5 & C6 --> D[Monta o CONTEXTO + sua mensagem]
    D --> E[Envia tudo para a API]
    E --> F[LLM transforma em tokens e processa com atenção]
    F --> G{O modelo precisa de mais informação?}

    G -- Sim --> H[Responde com uma CHAMADA DE FERRAMENTA<br/>ex.: Bash cat agent/persona.md]
    H --> I[Harness executa a ferramenta na sua máquina]
    I --> J[Resultado é anexado ao contexto]
    J --> E

    G -- Não --> K[Gera a resposta final, um token por vez]
    K --> L[Harness mostra a resposta na tela]
    L --> M[(Salva tudo no .jsonl da sessão<br/>~/.claude/projects/...)]
    M --> N([Aguarda sua próxima mensagem])
```

> Observação: o `CLAUDE.md` manda ler `agent/persona.md`, mas não existe redirecionamento automático. É o **modelo** que decide abrir o arquivo via ferramenta, seguindo a instrução.

---

## 2. Próximas mensagens (o loop)

```mermaid
flowchart TD
    A([Você envia uma nova mensagem]) --> B[Harness pega o HISTÓRICO COMPLETO]
    B --> C[Sistema + CLAUDE.md + todas as mensagens<br/>+ todas as chamadas e resultados de ferramentas<br/>+ sua mensagem nova no final]
    C --> D{Contexto perto do limite?}
    D -- Sim --> E[Compactação: resume as partes antigas]
    E --> F
    D -- Não --> F[Envia para a API]

    F --> G{Prefixo igual ao envio anterior?}
    G -- Sim --> H[Cache de prompt: reaproveita o que já foi processado]
    G -- Não --> I[Processa do zero]
    H --> J[Processa só a parte nova]
    I --> K
    J --> K[LLM considera todo o contexto]

    K --> L{Precisa de ferramenta?}
    L -- Sim --> M[Harness executa e anexa o resultado]
    M --> F
    L -- Não --> N[Gera a resposta token a token]
    N --> O[(Anexa ao .jsonl)]
    O --> A
```

---

## 3. Visão em sequência (quem fala com quem)

```mermaid
sequenceDiagram
    actor U as Você
    participant H as Harness (Claude Code)
    participant D as Disco / Máquina
    participant L as LLM (API Anthropic)

    U->>H: 1ª mensagem
    H->>D: Lê CLAUDE.md, git status, ambiente
    H->>L: Contexto inicial + mensagem
    L-->>H: Chamada de ferramenta (cat persona.md)
    H->>D: Executa o comando
    D-->>H: Conteúdo do arquivo
    H->>L: Contexto + resultado da ferramenta
    L-->>H: Resposta final
    H->>D: Salva no .jsonl
    H-->>U: Mostra a resposta

    U->>H: 2ª mensagem
    H->>L: HISTÓRICO INTEIRO + nova mensagem (com cache)
    Note over H,L: CLAUDE.md e persona.md NÃO são relidos do disco.<br/>Eles já estão no histórico reenviado.
    L-->>H: Resposta
    H->>D: Anexa ao .jsonl
    H-->>U: Mostra a resposta
```

---

## Pontos-chave

1. **O modelo não tem memória entre mensagens.** O harness reenvia a conversa inteira a cada vez.
2. **Arquivos são lidos uma vez.** O que entra no contexto fica no histórico e vai junto nos próximos envios.
3. **O cache economiza cálculo, não informação.** O modelo continua tendo acesso a tudo.
4. **Ter acesso não é dar o mesmo peso.** Em contextos longos, detalhes do meio podem receber menos atenção (*lost in the middle*).
5. **Ferramentas são um loop.** O modelo pede, o harness executa, o resultado volta para o contexto e o modelo continua.


---

## Ajuste: skills no lugar nativo do Claude Code

No projeto original, as skills ficavam em `skills/`, na raiz do repositório. Nesse formato, o Claude Code **não reconhece** as skills sozinho: elas só funcionavam porque a tabela do `CLAUDE.md` mandava o modelo abrir o `SKILL.md` certo (do mesmo jeito que ele abre a `persona.md`).

O Claude Code procura skills de forma nativa em `.claude/skills/`. Por isso, movi a pasta para lá:

```
dio-agent/
├── CLAUDE.md
└── .claude/
    └── skills/
        ├── cve-analysis/SKILL.md
        ├── security-tools/SKILL.md
        └── ...
```

O que muda na prática:
- **Antes:** o modelo só sabia da skill porque leu a tabela no `CLAUDE.md`, e precisava abrir o arquivo por conta própria.
- **Agora:** o harness lê o `name` e a `description` do cabeçalho de cada `SKILL.md` já no início da sessão e coloca essa lista no contexto. O conteúdo completo da skill só é carregado quando ela é usada. A tabela no `CLAUDE.md` continua lá como reforço.
