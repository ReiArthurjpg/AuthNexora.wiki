# 📡 Google Authentication (OAuth2)

Esta página descreve como funciona a integração de login social via Google OAuth2 no **AuthNexora**. O sistema permite que usuários se registrem ou façam login utilizando suas contas Google de forma segura.

---

## 🔄 Fluxo de Autenticação

O fluxo segue o padrão "Authorization Code Grant" do OAuth2:

1. **Frontend** solicita a URL de autenticação do Google à API.
2. **Usuário** é redirecionado para o Google e autoriza o acesso.
3. **Google** redireciona de volta para a API com um `code`.
4. **API** troca o `code` por um Token de Acesso e obtém os dados do perfil.
5. **API** valida o usuário no banco, gera um JWT e retorna ao Frontend.

---

## 🚀 Endpoints

### 1. Obter URL de Autenticação
Retorna a URL necessária para iniciar o redirecionamento para o Google.

- **URL:** `/auth/google`
- **Método:** `GET`
- **Resposta de Sucesso (200 OK):**
  ```json
  {
    "url": "https://accounts.google.com/o/oauth2/v2/auth?client_id=..."
  }
  ```

### 2. Callback de Autenticação
Este endpoint é chamado automaticamente pelo Google após o usuário autorizar a aplicação.

- **URL:** `/auth/google/callback`
- **Método:** `GET`
- **Parâmetros Query:**
  - `code`: O código de autorização enviado pelo Google.
- **Lógica de Processamento:**
  - **Vínculo por Google ID:** Se um usuário já possui o `google_id` cadastrado, o login é imediato.
  - **Vínculo por Email:** Se o email do Google já existe no sistema mas não está vinculado ao Google, a conta é vinculada automaticamente.
  - **Novo Usuário:** Se nem o email nem o ID existem, um novo usuário é criado.
- **Resposta de Sucesso (200 OK):**
  ```json
  {
    "accessToken": "eyJhbGci...",
    "tokenType": "Bearer",
    "expiresIn": 3600,
    "user": {
      "id": 15,
      "name": "Arhtur Santos",
      "email": "arthur@example.com"
    }
  }
  ```

---

## 🛠️ Regras de Negócio e Segurança

- **Unicidade:** O sistema garante que um email só tenha uma conta, mesmo que o usuário tente se registrar via formulário e depois via Google.
- **Senhas:** Usuários criados via Google não possuem senha definida inicialmente no banco (armazenado como `null`).
- **Scopes:** Solicitamos apenas `openid`, `email` e `profile`.

---

## ⚙️ Variáveis de Ambiente Necessárias

Para que este fluxo funcione, as seguintes chaves devem estar configuradas no `.env`:

```env
GOOGLE_CLIENT_ID=seu_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=seu_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8080/auth/google/callback
```

> [!TIP]
> Certifique-se de que a `GOOGLE_REDIRECT_URI` cadastrada no Google Cloud Console seja EXATAMENTE igual à configurada no arquivo `.env`.
