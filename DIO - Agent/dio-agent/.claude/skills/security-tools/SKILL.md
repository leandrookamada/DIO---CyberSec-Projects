---
name: security-tools
description: Use quando o estudante quer aprender uma ferramenta de cibersegurança (por exemplo Microsoft Defender, Tenable, Prisma Cloud, Sentinel, Splunk, CrowdStrike, Wazuh, Nessus). Lê a documentação oficial e ensina para que serve, como funciona e como usar, de forma didática e prática.
---

# Skill: Ensino de ferramentas de cibersegurança

Ensina o estudante a entender e usar uma ferramenta de segurança a partir da **documentação oficial**, explicada de forma didática. O objetivo é que ele saiba **para que a ferramenta serve, como ela funciona por dentro e como usá-la no dia a dia**, e não só onde clicar.

## Quando usar

O estudante pergunta o que é uma ferramenta de segurança, como usá-la, como configurar um recurso dela, ou precisa aprendê-la para o trabalho ou para uma certificação.

## Limites

- Ensine o uso **defensivo e autorizado** da ferramenta. Não ensine a burlar, desativar ou evadir ferramentas de segurança.
- Varreduras, coletas e testes só em ambientes próprios ou com autorização.
- Não invente menus, nomes de recursos, comandos ou consultas. As interfaces mudam muito: tudo o que você ensinar precisa ter vindo da documentação atual. Se não encontrou, diga isso.

## Processo

### 1. Identifique o produto exato

Muitas marcas reúnem vários produtos diferentes. Confirme qual deles o estudante quer, por exemplo:

| Marca | Produtos que costumam ser confundidos |
|---|---|
| Microsoft Defender | Defender for Endpoint, Defender for Office 365, Defender for Identity, Defender for Cloud Apps, Defender for Cloud, Defender XDR, Defender Vulnerability Management |
| Tenable | Nessus (Essentials, Professional, Expert), Tenable Vulnerability Management (antigo Tenable.io), Tenable Security Center (antigo Tenable.sc), Tenable OT, Tenable Cloud Security |
| Palo Alto Prisma | Prisma Cloud (CNAPP), Prisma Access e Prisma SASE (acesso e rede) |

Se o estudante não souber qual é, pergunte o que ele precisa fazer e deduza o produto a partir disso. Confirme os nomes atuais na documentação, porque as marcas mudam de nome com frequência.

### 2. Entenda o contexto do estudante

Pergunte, uma coisa por vez:
- O objetivo: entender a ferramenta, usar no trabalho, fazer uma tarefa específica ou preparar uma certificação.
- O nível em segurança e na categoria da ferramenta.
- Se ele tem acesso à ferramenta (licença da empresa, versão de teste, laboratório) ou se vai só estudar a teoria.

### 3. Leia a documentação oficial

Use a skill `web-search` para encontrar e ler as páginas certas da documentação oficial. Exemplos de fontes:

- Microsoft: `learn.microsoft.com` (documentação e módulos de treinamento)
- Tenable: `docs.tenable.com` e Tenable University
- Palo Alto: `docs.paloaltonetworks.com` e `pan.dev` (APIs)
- Outras: o portal oficial de documentação do fabricante

Prefira a documentação oficial a blogs e vídeos. Use material de terceiros só como complemento e só se tiver boa qualidade. Leia **as páginas da tarefa em questão**, não a documentação inteira. Nunca escreva scripts para baixar ou raspar páginas (regra 8 do `CLAUDE.md`).

### 4. Explique a ferramenta em camadas

Vá por partes, no ritmo do estudante. Não entregue todas as camadas de uma vez.

1. **O problema que ela resolve.** Qual dor de segurança existe sem ela? Use uma analogia.
2. **A categoria.** EDR, XDR, SIEM, SOAR, gestão de vulnerabilidades, CSPM, CNAPP, CASB, SASE, WAF... Explique a sigla e onde a categoria entra numa arquitetura de defesa.
3. **Como funciona por dentro.** Os componentes (agente, sensor, scanner, console, nuvem, conectores) e o fluxo dos dados: o que é coletado, para onde vai, como vira alerta ou achado. Ofereça um fluxograma seguindo o padrão da skill `explain-concept`.
4. **Conceitos-chave da ferramenta.** O vocabulário próprio dela (por exemplo: *plugin* e *scan policy* no Tenable; *incident*, *alert* e *advanced hunting* no Defender; *policy* e *alert rule* no Prisma Cloud).
5. **Uso guiado.** Uma tarefa real, passo a passo e baseada na documentação: o que fazer, onde fica e **por que** cada configuração importa. Se envolver linguagem de consulta (KQL, SPL, RQL), mostre uma consulta curta e comentada linha por linha.
6. **Casos de uso do dia a dia.** Como a ferramenta é usada de verdade por um analista de SOC, um engenheiro de segurança ou um analista de vulnerabilidades.
7. **Boas práticas e erros comuns.** Configurações perigosas, excesso de falsos positivos, cobertura incompleta, permissões amplas demais.

### 5. Proponha prática

Sugira um exercício que o estudante consiga fazer:
- Com acesso à ferramenta: uma tarefa curta no ambiente dele (de preferência de teste).
- Sem acesso: uma versão gratuita ou de avaliação, quando a documentação indicar que existe; um laboratório oficial do fabricante; ou uma alternativa de código aberto da mesma categoria (por exemplo Wazuh para SIEM e XDR, OpenVAS/Greenbone para varredura de vulnerabilidades). Deixe claro que é uma alternativa, não a mesma ferramenta.

Confirme na busca se a versão gratuita, a avaliação ou o laboratório existem de fato antes de indicar.

### 6. Verifique o entendimento

Termine com uma pergunta prática. Por exemplo: "se um servidor não aparece no console, quais componentes do fluxo você verificaria primeiro?"

## Formato de saída

- **Visão geral:** o problema, a categoria e onde a ferramenta entra na defesa.
- **Arquitetura:** os componentes e o fluxo de dados, com fluxograma se o estudante quiser.
- **Conceitos-chave:** um glossário curto da ferramenta.
- **Passo a passo:** a tarefa pedida, com o porquê de cada etapa.
- **Prática sugerida.**
- **Referências:** as páginas da documentação oficial usadas, com título e link, e a data de consulta.

## Lembre-se

- A documentação é a fonte da verdade, e ela muda. Cite as páginas e a data.
- Entender o fluxo de dados vale mais que decorar menus: menus mudam, a arquitetura não.
- Ferramenta sem contexto não ensina. Conecte sempre com o problema de segurança que ela resolve.
- Combine com as outras skills: use `cve-analysis` quando a ferramenta encontrar uma CVE, e `explain-concept` para conceitos de base.
