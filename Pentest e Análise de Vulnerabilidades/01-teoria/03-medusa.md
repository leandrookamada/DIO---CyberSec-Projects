# 3. Medusa

O Medusa é uma ferramenta de teste de força bruta que funciona com vários protocolos, como SSH, FTP, HTTP, SMB e Telnet.

Ela é **multithread**: faz várias tentativas ao mesmo tempo, o que acelera o ataque.

Principais parâmetros que usei no laboratório:

| Parâmetro | Para que serve |
|---|---|
| `-h` | host/IP alvo |
| `-U` | arquivo com a lista de usuários |
| `-P` | arquivo com a lista de senhas |
| `-M` | módulo/protocolo (`ftp`, `http`, `web-form`, `smbnt`...) |
| `-m` | opções específicas do módulo |
| `-t` | número de tentativas em paralelo |

---
⬅️ Anterior: [2. Tipos de ataque](02-tipos-de-ataque.md) · ➡️ Próximo: [4. Outras ferramentas](04-outras-ferramentas.md)
