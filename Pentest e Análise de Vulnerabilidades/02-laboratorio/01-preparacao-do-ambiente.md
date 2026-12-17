# Lab 1. Preparação do ambiente

## Imagens utilizadas
- **Alvo:** [Metasploitable 2 (SourceForge)](https://sourceforge.net/projects/metasploitable/)
- **Atacante:** [Kali Linux 2026.3](https://cdimage.kali.org/kali-2026.3/kali-linux-2026.3-installer-amd64.iso)

Subi as duas máquinas no VMware e configurei a rede.

## Configuração de rede

| Máquina | Placa de rede | IP |
|---|---|---|
| Kali (atacante) | Host-Only | 192.168.170.129 |
| Metasploitable (alvo) | Host-Only | 192.168.170.128 |

### Problema 1: máquinas em redes diferentes
Na primeira tentativa coloquei duas placas de rede no Kali (NAT **e** Host-Only). Com isso as duas máquinas ficaram em redes diferentes. Para resolver, bastou remover a placa NAT e deixar as duas apenas em Host-Only, que é também o mais seguro: o Metasploitable é propositalmente vulnerável e não deve ficar exposto à internet.

## Wordlists
Para não escrever as listas linha por linha (e para começar a montar a minha própria wordlist, com tentativas que façam mais sentido para mim), criei um repositório: [leandrookamada/wordlists](https://github.com/leandrookamada/wordlists). Depois só clonei o repositório na pasta `Documentos` do Kali.

### Problema 2: wordlist grande demais
Errei, fui mlk. Achei que rodar com a wordlist seria rápido, então fiz questão de criar listas "com bastante conteúdo", e isso deu dor de cabeça com o tempo de execução... rs

A lista de usuários (`admin.txt`) tinha 80 linhas, e cada usuário é testado contra **todas** as senhas. O arquivo de senhas tinha **12.646 linhas**, ou seja, mais de 1 milhão de combinações. Ai meu patrão, calma lá também.

**Solução:** reduzi as listas para poucas entradas, só o suficiente para validar a técnica.

> 💡 **Aprendizado:** o número de tentativas é `usuários × senhas`. Em um ataque real, listas enormes geram muito ruído (logs, bloqueio de conta) e demoram demais. Uma wordlist pequena e direcionada costuma ser melhor.

---
➡️ Próximo: [Lab 2. Exploração FTP](02-exploracao-ftp.md)
