# ⚠️ Tratamento de Erros - AuthNexora

O AuthNexora utiliza um formato padronizado para respostas de erro, facilitando a interpretação e o tratamento dessas falhas pelos clientes (Frontend/Mobile).

---

## 🛑 Formato da Resposta de Erro

Sempre que ocorrer um erro, a API retornará um objeto JSON com a seguinte estrutura:

```json
{
  "error": {
    "code": "CÓDIGO_DO_ERRO",
    "message": "Mensagem amigável para o usuário",
    "details": {}
  }
}
```

### Campos:
- **code**: Uma string única (em letras maiúsculas) que identifica o tipo do erro. Útil para o frontend decidir qual lógica aplicar.
- **message**: Uma descrição curta do erro em linguagem humana.
- **details**: Um objeto opcional que contém detalhes técnicos ou mensagens específicas de cada campo (comum em erros de validação).

---

## 📋 Códigos HTTP e Signos

A API utiliza códigos de status HTTP semânticos para indicar a natureza do erro:

| Status | Código | Significado |
| :--- | :--- | :--- |
| `400` | `BAD_REQUEST` | A requisição está mal formatada ou faltam dados. |
| `401` | `INVALID_CREDENTIALS` | Falha na autenticação (email/senha incorretos). |
| `401` | `UNAUTHORIZED` | Token JWT ausente, expirado ou inválido. |
| `409` | `EMAIL_ALREADY_EXISTS` | Conflito: O recurso (e-mail) já está sendo usado. |
| `422` | `VALIDATION_ERROR` | Erro nos dados enviados (ex: senha curta, e-mail inválido). |
| `429` | `RATE_LIMIT` | Excesso de tentativas. Usuário temporariamente bloqueado. |
| `500` | `INTERNAL_SERVER_ERROR` | Erro inesperado no servidor. |

---

## 📝 Exemplos de Erro

### 1. Erro de Validação (422)
Ocorre quando os dados não passam nas regras de negócio (ex: signup).
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Dados inválidos",
    "details": {
      "name": ["Nome deve ter ao menos 3 caracteres"],
      "password": ["Senha deve conter ao menos uma letra maiúscula"]
    }
  }
}
```

### 2. Erro de Autenticação (401)
Ocorre quando as credenciais são inválidas ou o token expirou.
```json
{
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "E-mail ou senha incorretos",
    "details": {}
  }
}
```

### 3. Excesso de Tentativas (429)
Ocorre quando o sistema detecta muitas tentativas de login em um curto período.
```json
{
  "error": {
    "code": "RATE_LIMIT",
    "message": "Muitas tentativas. Tente novamente em 60 segundos.",
    "details": {}
  }
}
```

---
**Dica para Frontends**: Sempre verifique o campo `code` para exibir mensagens customizadas ou ícones de acordo com o tipo do problema.
