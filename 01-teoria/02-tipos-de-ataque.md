# 2. Tipos de ataque

![Tipos de ataque de força bruta: dicionário, força bruta pura e híbrido](../imagens/tipos-de-ataque-forca-bruta.png)

### Ataque de força bruta
O atacante testa uma lista de possíveis senhas (normalmente as mais usadas, senhas vazadas ou senhas que tenham alguma ligação com a vítima) até conseguir acesso.
- **Wordlists:** listas de senhas vazadas, senhas comuns etc. que alimentam o ataque.
- **Ataque de dicionário:** usa uma wordlist pronta.
- **Força bruta pura (permutação):** testa todas as combinações possíveis de caracteres.
- **Ataque híbrido:** mistura os dois, com *mangling rules* (variações como `senha` → `S3nh@2026`) ou junção de listas.

### Password spraying
O caminho contrário da força bruta tradicional: em vez de testar muitas senhas em um único usuário, testamos **uma (ou poucas) senha(s) comum(ns) em muitos usuários**. Assim o atacante evita o bloqueio de conta por excesso de tentativas.

### Credential stuffing
Uso de credenciais vazadas. O usuário repete a mesma senha em várias plataformas. Se essa senha vaza em um único lugar, o atacante testa o mesmo par usuário/senha em vários outros serviços.

---
⬅️ Anterior: [1. Tipos de autenticação](01-tipos-de-autenticacao.md) · ➡️ Próximo: [3. Medusa](03-medusa.md)
