# 1. Tipos de autenticação

> **Objetivo do projeto:** fazer uma simulação de ataque de força bruta usando um Kali Linux contra uma máquina vulnerável (Metasploitable 2), usando principalmente a ferramenta **Medusa**.

Antes de atacar um login, precisei entender como os logins funcionam por dentro.

### 1. Autenticação *stateless*
Autenticação sem estado. Cada requisição enviada ao servidor carrega todas as informações necessárias para validar a autenticação. O HTTP Basic Auth, por exemplo, envia o usuário e a senha em todas as requisições. Isso acontece porque o servidor não guarda a sessão do usuário, então precisa autenticar de novo a cada pedido. Como a credencial trafega o tempo todo, há mais oportunidades de ela ser interceptada.

### 2. Autenticação *stateful*
O usuário faz login uma única vez. Depois de autorizado, o servidor envia um identificador (cookie de sessão), que vai em todas as requisições seguintes no lugar do usuário e da senha.

### 3. Autenticação *federada*
O processo de autenticação é "terceirizado": outra entidade fica responsável por validar o acesso (Google, Facebook, GitHub etc.). Para provedores menores é uma boa saída, já que a estrutura de segurança desses provedores é muito maior e a chance de erro é menor.

---
➡️ Próximo: [2. Tipos de ataque](02-tipos-de-ataque.md)
