# 🔑 Fluxo de Recuperação de Senha - AuthNexora

O AuthNexora possui um fluxo completo e seguro para que os usuários recuperem o acesso às suas contas caso esqueçam a senha.

---

## 1. Solicitação de Recuperação

Inicia o processo enviando um e-mail com o link de recuperação.

- **URL:** `/auth/forgot-password`
- **Método:** `POST`
- **Corpo da Requisição (JSON):**
```json
{
  "email": "usuario@exemplo.com"
}
```
- **Processo Interno:**
  - Verifica se o e-mail existe.
  - Gera um token único e seguro.
  - Salva o hash do token no banco (`password_resets`) com data de expiração.
  - Envia um e-mail formatado via PHPMailer.
- **Respostas:**
  - `200 OK`: "Se o e-mail existir, um link de recuperação será enviado." (Resposta genérica para evitar enumeração de e-mails por atacantes).

---

## 2. Validação de Token

Verifica se o token recebido no link do e-mail ainda é válido antes de mostrar o formulário de nova senha no frontend.

- **URL:** `/auth/reset-password/validate`
- **Método:** `GET`
- **Parâmetros de Query:** `token=...`
- **Respostas:**
  - `200 OK`: Token válido.
  - `400 Bad Request`: Token inválido, já utilizado ou expirado.

---

## 3. Redefinição de Senha

Efetiva a troca da senha antiga pela nova.

- **URL:** `/auth/reset-password`
- **Método:** `POST`
- **Corpo da Requisição (JSON):**
```json
{
  "token": "token_recebido_no_email",
  "password": "NovaSenhaSegura123",
  "confirmPassword": "NovaSenhaSegura123"
}
```
- **Processo Interno:**
  - Valida o token novamente.
  - Faz o hash da nova senha.
  - Atualiza a tabela `users`.
  - Marca o token na tabela `password_resets` como utilizado (`used_at`).
- **Respostas:**
  - `200 OK`: Senha alterada com sucesso.
  - `400 Bad Request`: Falha na validação dos dados ou token.

---

## ⏳ Tempo de Expiração
Por padrão, os links de recuperação expiram em **30 minutos**. Este valor pode ser ajustado internamente no arquivo de configuração se necessário.

---
**Próximo Passo:** [Documentação OpenAPI / Swagger](OpenAPI-Swagger)
