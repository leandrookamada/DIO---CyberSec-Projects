# 🔐 Simulação de ataque de força bruta com Kali Linux e Medusa

Projeto do bootcamp **Santander: Cibersegurança (DIO)**. O objetivo é montar um laboratório isolado e simular ataques de força bruta com o **Medusa**, a partir de um **Kali Linux**, contra uma máquina propositalmente vulnerável (**Metasploitable 2**), documentando o processo, os erros no caminho e as formas de mitigação.

> ⚠️ Tudo foi feito em um ambiente controlado, numa rede Host-Only isolada, apenas para fins educacionais.

## 🧪 Ambiente

| Item | Detalhe |
|---|---|
| Virtualização | VMware |
| Atacante | Kali Linux 2026.3 (`192.168.170.129`) |
| Alvo | Metasploitable 2 (`192.168.170.128`) |
| Rede | Host-Only |
| Ferramentas | Nmap, Medusa, cliente FTP, DevTools do navegador |
| Wordlists | [leandrookamada/wordlists](https://github.com/leandrookamada/wordlists) |

## 🗺️ Minha trajetória (leia nesta ordem)

### Parte 1: teoria
1. [Tipos de autenticação](01-teoria/01-tipos-de-autenticacao.md): stateless, stateful e federada
2. [Tipos de ataque](01-teoria/02-tipos-de-ataque.md): força bruta, dicionário, password spraying e credential stuffing
3. [Medusa](01-teoria/03-medusa.md): o que é e seus principais parâmetros
4. [Outras ferramentas](01-teoria/04-outras-ferramentas.md): John the Ripper, WPScan e Patator

### Parte 2: laboratório
1. [Preparação do ambiente](02-laboratorio/01-preparacao-do-ambiente.md): VMs, rede e wordlists ✅
2. [Exploração 1: FTP](02-laboratorio/02-exploracao-ftp.md): reconhecimento com Nmap e força bruta com Medusa ✅
3. [Exploração 2: login web](02-laboratorio/03-exploracao-login-web.md): força bruta em formulário HTTP 🚧

## 📌 Resultados

| Alvo | Serviço | Técnica | Resultado |
|---|---|---|---|
| 192.168.170.128:21 | FTP (vsftpd 2.3.4) | Força bruta com wordlist | ✅ `msfadmin:msfadmin` |
| DVWA (login.php) | HTTP form | Força bruta (`web-form`) | 🚧 em andamento |

## 🧠 Principais aprendizados e problemas resolvidos
- **Rede:** NAT + Host-Only juntos deixaram as VMs em redes diferentes. Deixar só Host-Only resolveu e isolou o laboratório.
- **Wordlists:** 80 usuários × 12.646 senhas dá mais de 1 milhão de tentativas. Listas pequenas e direcionadas são mais eficientes (e fazem menos barulho).
- **Reconhecimento primeiro:** usei `nmap -sV` em vez de `ip a` para simular um cenário real, em que o atacante não conhece o alvo.
- **Caminhos no Linux:** `/Documentos` ≠ `~/Documentos`.
- **Formulários web:** inspecionar o HTML (action, method, nomes dos campos) é obrigatório antes de configurar o ataque.

## 🛡️ Mitigações recomendadas
- Política de senhas fortes e proibição de credenciais padrão
- Bloqueio de conta ou atraso progressivo após tentativas falhas (ex.: `fail2ban`)
- MFA (autenticação multifator)
- Trocar protocolos em texto puro (FTP, Telnet) por alternativas criptografadas (SFTP, SSH)
- Monitoramento e alertas de falhas de autenticação

## 📁 Estrutura do repositório
```
.
├── README.md                 ← você está aqui
├── 01-teoria/                ← anotações das aulas
├── 02-laboratorio/           ← passo a passo da prática
└── imagens/                  ← prints usados na documentação
```
