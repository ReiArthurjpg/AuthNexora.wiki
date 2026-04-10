# 📡 Endpoints de Autenticação - AuthNexora

Esta página descreve os principais endpoints responsáveis pelo fluxo de identidade dos usuários na API.

---

## 📝 Registro de Usuário

Cria uma nova conta no sistema.

- **URL:** `/auth/signup`
- **Método:** `POST`
- **Corpo da Requisição (JSON):**
```json
{
  "name": "João Silva",
  "email": "joao@exemplo.com",
  "password": "SenhaSegura123",
  "confirmPassword": "SenhaSegura123"
}
```
- **Respostas:**
  - `201 Created`: Usuário criado com sucesso.
  - `400 Bad Request`: Dados inválidos ou e-mail já cadastrado.

---

## 🔑 Login

Autentica um usuário e retorna um token JWT.

- **URL:** `/auth/login`
- **Método:** `POST`
- **Corpo da Requisição (JSON):**
```json
{
  "email": "joao@exemplo.com",
  "password": "SenhaSegura123"
}
```
- **Respostas:**
  - `200 OK`: Login bem-sucedido. Retorna o token.
    ```json
    {
      "status": "success",
      "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
      }
    }
    ```
  - `401 Unauthorized`: E-mail ou senha incorretos.

---

## 👤 Perfil (Me)

Retorna os dados do usuário atualmente autenticado.

- **URL:** `/auth/me`
- **Método:** `GET`
- **Requisito:** Requer Header `Authorization: Bearer <token>`.
- **Respostas:**
  - `200 OK`: Retorna os dados do usuário.
    ```json
    {
      "status": "success",
      "data": {
        "id": 1,
        "name": "João Silva",
        "email": "joao@exemplo.com"
      }
    }
    ```
  - `401 Unauthorized`: Token ausente, inválido ou expirado.

---

## 🚪 Logout

Invalida a sessão do usuário (no lado do cliente, removendo o token). 
*Nota: Como o JWT é stateless, o backend apenas confirma a solicitação. A invalidação real ocorre no client-side.*

- **URL:** `/auth/logout`
- **Método:** `POST`
- **Requisito:** Requer Header `Authorization: Bearer <token>`.
- **Respostas:**
  - `200 OK`: Logout processado.

---
**Próximo Passo:** [Fluxo de Recuperação de Senha](Endpoints-Recuperação)
