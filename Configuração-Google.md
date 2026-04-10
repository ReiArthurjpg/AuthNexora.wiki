# 🔐 Configuração do Google Cloud Console

Para habilitar o login social no **AuthNexora**, é necessário registrar a aplicação no console de desenvolvedores do Google e obter as credenciais de OAuth2.

---

## 🏗️ Passo 1: Criar um Projeto
1. Acesse o [Google Cloud Console](https://console.cloud.google.com/).
2. No topo da página, clique no seletor de projetos e selecione **"Novo Projeto"**.
3. Dê um nome ao projeto (ex: `AuthNexora-API`) e clique em **Criar**.

---

## 📝 Passo 2: Configurar a Tela de Consentimento OAuth
Antes de criar as credenciais, você precisa definir o que o usuário verá ao tentar logar.

1. No menu lateral, vá em **APIs e Serviços** > **Tela de consentimento OAuth**.
2. Escolha o User Type **"Externo"** (ou Interno, se estiver em uma organização Google Workspace) e clique em **Criar**.
3. Preencha as informações básicas:
   - **Nome do App:** AuthNexora
   - **Email de suporte:** Seu email.
   - **Logo do App:** Opcional.
4. Em **Escopos (Scopes)**, clique em "Adicionar ou remover escopos" e selecione:
   - `.../auth/userinfo.email`
   - `.../auth/userinfo.profile`
   - `openid`
5. Adicione seu email em **Usuários de teste** (necessário enquanto o app estiver em modo "Draft").

---

## 🔑 Passo 3: Criar Credenciais OAuth 2.0
1. No menu lateral, vá em **Credenciais**.
2. Clique em **+ CRIAR CREDENCIAIS** > **ID do cliente OAuth**.
3. Em **Tipo de aplicativo**, selecione **Aplicativo da Web**.
4. Configure as URLs (importante para desenvolvimento local):
   - **Origens JavaScript autorizadas:** `http://localhost:8080` (e `http://localhost:3000` se estiver usando um front-end separado).
   - **URIs de redirecionamento autorizados:** `http://localhost:8080/auth/google/callback`.
5. Clique em **Criar**. Uma janela exibirá seu **Client ID** e **Client Secret**.

---

## 📄 Passo 4: Atualizar o Arquivo .env
Copie as credenciais geradas e cole no seu arquivo `.env` na raiz da pasta `api`:

```env
GOOGLE_CLIENT_ID=seu_client_id_aqui.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=seu_client_secret_aqui
GOOGLE_REDIRECT_URI=http://localhost:8080/auth/google/callback
```

---

## ⚠️ Observações Importantes
- **Modo de Produção:** Quando você levar o site para o ar, lembre-se de adicionar o domínio real (ex: `https://api.nexora.com.br`) tanto nas Origens quanto nos URIs de Redirecionamento no console do Google.
- **Segurança:** Nunca comite o seu `Client Secret` no GitHub. Certifique-se de que o arquivo `.env` está no seu `.gitignore`.

> [!IMPORTANT]
> Se você receber o erro `redirect_uri_mismatch`, verifique se a URL no `.env` é exatamente igual à configurada no Passo 3.
