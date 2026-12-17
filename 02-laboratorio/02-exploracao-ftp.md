# Lab 2. Exploração 1: força bruta no FTP

## 1. Reconhecimento: achando o Metasploitable
Eu poderia simplesmente entrar no Metasploitable e rodar `ip a`, mas quis simular um ambiente real, em que o atacante não sabe o IP do alvo. Então varri a rede:

```bash
nmap -sV 192.168.170.1/24
```

Eu poderia ter usado `-sn` no lugar de `-sV`, mas aí não saberia quais portas estão abertas:
- `-sV` (*version detection*): descobre o que está rodando em cada porta aberta.
- `-sn` (*ping scan*): descobre apenas quais hosts estão ligados.

**Resultado com `-sV`**, mostrando o serviço FTP (vsftpd 2.3.4) na porta 21:

![nmap -sV](../imagens/ftp-01-nmap-sV.png)

**Resultado com `-sn`**, só com os hosts ativos:

![nmap -sn](../imagens/ftp-02-nmap-sn.png)

![nmap -sn com o alvo destacado](../imagens/ftp-03-nmap-sn-alvo-destacado.png)

Alvo encontrado: **192.168.170.128**.

## 2. Ataque de força bruta com Medusa
Primeiro rodei `medusa` sem parâmetros para entender as opções:

![Ajuda do medusa](../imagens/ftp-04-medusa-ajuda.png)

Com o IP e as wordlists em mãos, usei estes parâmetros:
- `-h`: host/IP alvo
- `-U`: lista de usuários
- `-P`: lista de senhas
- `-M`: protocolo/módulo (`ftp`)
- `-t`: quantas tentativas rodam em paralelo (vi a professora usando na aula e fui atrás de entender)

```bash
medusa -h 192.168.170.128 -U admin.txt -P pass.txt -M ftp -t 6
```

> **Obs.:** salvei os arquivos na pasta `Documentos` e na primeira vez tentei `/Documentos/admin.txt` e `Documentos/admin.txt`, sem sucesso. O caminho absoluto certo seria `~/Documentos/admin.txt` (ou `/home/kali/Documentos/admin.txt`), porque `/Documentos` aponta para a raiz do sistema. No fim, rodei o comando de dentro da pasta, usando só `admin.txt`, e funcionou.

![Medusa encontrando a credencial](../imagens/ftp-05-medusa-senha-encontrada.png)

Credencial encontrada: **usuário `msfadmin` / senha `msfadmin`**.

## 3. Acesso
Com a credencial validada, foi só entrar:

```bash
ftp 192.168.170.128
```

![Login FTP bem-sucedido](../imagens/ftp-06-login-ftp-sucesso.png)

## Mitigações
- Não usar credenciais padrão nem senhas iguais ao nome de usuário.
- Bloqueio ou atraso progressivo após várias tentativas falhas (ex.: `fail2ban`).
- Substituir FTP (texto puro) por SFTP/FTPS.
- Monitorar logs de autenticação para detectar muitas falhas seguidas.

---
⬅️ Anterior: [Lab 1. Preparação do ambiente](01-preparacao-do-ambiente.md) · ➡️ Próximo: [Lab 3. Login web](03-exploracao-login-web.md)
