# Lab 3. Exploração 2: força bruta em formulário web (DVWA)

> 🚧 **Em andamento**

Admito que bati cabeça com a ferramenta aqui. O desafio é usar força bruta contra uma página de login web, com o Medusa.

## 1. Entendendo o formulário
Primeiro precisei entender como a página funcionava. Inspecionando o HTML, vi que se trata de um `<form>` que envia via `POST` para `login.php`, com os campos `username` e `password`:

![Inspecionando o formulário de login](../imagens/web-01-formulario-login-inspecionar.png)

O Medusa tem um módulo próprio para formulários: o `web-form`.

## 2. Como o módulo `web-form` funciona
Ele recebe as opções via `-m`:
- `-m FORM:` caminho da aplicação, por exemplo `dvwa/login.php`
- `-m FORM-DATA:` o que vai no corpo da requisição
- `-m DENY-SIGNAL:` o texto que aparece na resposta quando o login **falha**

## 3. Próximos passos
- [ ] Montar e rodar o comando completo
- [ ] Registrar o print do resultado
- [ ] Testar o acesso com a credencial encontrada
- [ ] Escrever as mitigações

---
⬅️ Anterior: [Lab 2. Exploração FTP](02-exploracao-ftp.md)
