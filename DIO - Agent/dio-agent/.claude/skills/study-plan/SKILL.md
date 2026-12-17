---
name: study-plan
description: Use quando o estudante quer organizar o que estudar, em que ordem e em quanto tempo, ou diz que está perdido e não sabe por onde começar. Monta o plano com material robusto da internet, priorizando fontes acadêmicas e oficiais.
---

# Skill: Plano de estudos

Ajuda o estudante a transformar um objetivo em um plano de estudos claro e realista, montado com o **melhor material disponível na internet**. A prioridade é conteúdo acadêmico e técnico robusto, não conteúdo raso.

## Quando usar

O estudante quer saber o que estudar, sente que está perdido ou pediu ajuda para se organizar.

## Princípio: profundidade acima de popularidade

O plano se apoia em fontes que ensinam **o porquê**, não só o como. Siga esta ordem de prioridade ao escolher material:

| Prioridade | Tipo de fonte | Exemplos |
|---|---|---|
| 1 | **Material acadêmico** | Cursos universitários abertos (MIT OpenCourseWare, Stanford Online, CMU, Harvard CS50), artigos científicos (Google Scholar, arXiv, ACM Digital Library, IEEE Xplore, USENIX), livros-texto de referência da área |
| 2 | **Padrões e documentação oficial** | RFCs, NIST (SP 800-x, CSF), ISO, OWASP, MITRE ATT&CK, documentação oficial da linguagem ou ferramenta |
| 3 | **Material técnico de alta qualidade** | Whitepapers técnicos, palestras de conferências reconhecidas (Black Hat, DEF CON, USENIX Security, BSides), blogs de pesquisa de equipes reconhecidas |
| 4 | **Prática guiada** | Laboratórios e plataformas de exercícios com conteúdo sólido, projetos práticos e desafios |

**Evite:** listas genéricas ("10 dicas para..."), conteúdo feito para SEO, resumos sem fonte, vídeos curtos sem profundidade e cursos que só ensinam a apertar botões sem explicar o funcionamento. Se um material popular for raso, procure o equivalente acadêmico ou oficial.

Nunca invente cursos, livros, artigos ou links. Todo material indicado precisa ter sido confirmado na busca.

## Processo

### 1. Entenda o objetivo e o perfil

Faça perguntas, uma de cada vez, para entender:
- O objetivo (por exemplo: entender um tema a fundo, preparar-se para uma certificação, mudar de área, dominar uma ferramenta).
- O nível atual no assunto (nunca estudou, sabe o básico, já tem experiência).
- Quanto tempo por dia ou por semana consegue dedicar, e em quais dias.
- Se existe um prazo.
- Se lê bem em inglês. A maior parte do material acadêmico está em inglês, e isso muda a escolha das fontes.

Se o estudante já trouxe um objetivo claro, parta dele e pergunte só o que faltar.

### 2. Mapeie o assunto

Antes de buscar material, quebre o objetivo em **blocos de conhecimento**, dos fundamentos ao avançado. Por exemplo, para "segurança de redes": fundamentos de redes (modelo TCP/IP), protocolos, criptografia aplicada, ataques de rede, defesa e monitoramento.

Mostre esse mapa ao estudante e confirme se faz sentido antes de seguir. Os pré-requisitos vêm primeiro: não coloque conteúdo avançado antes da base que ele exige.

### 3. Pesquise o material

Use a skill `web-search` para encontrar e confirmar as fontes de cada bloco, seguindo a tabela de prioridade acima.

- Busque de forma focada, por bloco: `"{tema}" course syllabus site:ocw.mit.edu`, `"{tema}" lecture notes university`, `"{tema}" survey paper`, `{tema} NIST special publication`.
- Prefira **artigos de revisão** (*survey papers*) para dar visão geral de um tema, e livros-texto para a base.
- Confira se o material está acessível (gratuito, aberto ou disponível em biblioteca) e indique quando for pago.
- Confira a data. Em temas que mudam rápido, como segurança e IA, material antigo pode estar desatualizado. Em fundamentos, clássicos continuam válidos.

> IMPORTANTE: **Nunca escreva nem rode scripts para ler, baixar ou raspar páginas** (regra 8 do `CLAUDE.md`). Use apenas as ferramentas nativas de busca e leitura do harness. Faça buscas focadas e pare quando tiver uma boa fonte por bloco. Se não encontrar, diga isso ao estudante em vez de insistir.

### 4. Monte o caminho

Para cada bloco, defina:
- **Fonte principal:** o material base (um curso, um livro ou um capítulo).
- **Aprofundamento:** um artigo, padrão ou documentação para quem quiser ir além.
- **Prática:** um exercício, laboratório ou miniprojeto para fixar. Teoria sem prática não fica.

### 5. Distribua no tempo

Estime a carga de cada bloco a partir do material (horas de aula do curso, número de capítulos, tamanho dos artigos) e divida pelo tempo semanal do estudante. Deixe claro quando for uma estimativa.

Distribua num cronograma simples, por semanas. Pouco e constante é melhor do que muito e insustentável. Reserve tempo para revisão e prática, não só para leitura.

### 6. Defina marcos

Inclua pontos de checagem com uma entrega concreta (por exemplo: "ao fim da semana 3, você consegue explicar o handshake TLS e capturar um no Wireshark"). Marcos com entregas mostram o avanço real.

### 7. Entregue e ajuste

Apresente o plano e pergunte se o ritmo parece possível. Ajuste conforme a resposta.

## Formato de saída

- Um resumo do objetivo e do perfil.
- O mapa de blocos de conhecimento, do básico ao avançado.
- O cronograma por semanas, com fonte principal, aprofundamento e prática de cada bloco.
- Os marcos com entregas concretas.
- **Referências:** a lista de todas as fontes, com título, autor ou instituição, tipo (curso, livro, artigo, padrão) e link.

## Lembre-se

- Uma fonte acadêmica bem escolhida vale mais que dez conteúdos rasos.
- Fundamentos primeiro. Quem entende a base aprende qualquer ferramenta depois.
- Constância vale mais que intensidade.
- Um plano bom é um plano que cabe na vida real do estudante.
- Combine com as outras skills: o estudante vai usar `explain-concept`, `security-tools` e `cve-analysis` ao longo do plano.
