# 🛡️ Segurança e JWT - AuthNexora

A segurança é o pilar central do AuthNexora. Utilizamos padrões da indústria para garantir que os dados dos usuários estejam protegidos e que o acesso à API seja controlado de forma eficiente.

---

## 🔒 Hashing de Senhas

Nunca armazenamos senhas em texto puro. O PHP fornece funções nativas robustas que utilizamos para este fim:

1.  **Criação (Signup)**: Ao registrar um usuário, usamos a função `password_hash($password, PASSWORD_BCRYPT)`. O algoritmo BCRYPT é resistente a ataques de força bruta devido ao seu "cost factor" ajustável.
2.  **Verificação (Login)**: No momento do login, recuperamos o hash do banco e usamos `password_verify($password, $hash)` para comparar a senha digitada com o hash armazenado.

---

## 🎫 Autenticação via JWT (JSON Web Token)

O AuthNexora utiliza **JWT** para autenticação stateless. Isso significa que o servidor não precisa armazenar sessões em memória, tornando a API mais escalável.

### Estrutura do Token
Nossos tokens são compostos por três partes:
- **Header**: Define o algoritmo (HS256).
- **Payload**: Contém os *claims* (dados):
  - `sub`: ID do usuário.
  - `iss`: Emissor do token (`JWT_ISSUER`).
  - `iat`: Timestamp de quando foi criado.
  - `exp`: Timestamp de expiração (`JWT_EXPIRES_IN`).
- **Signature**: Assinatura criptográfica usando o `JWT_SECRET`.

### Fluxo de Validação
1. O cliente envia o token no header: `Authorization: Bearer <seu_token>`.
2. O **AuthMiddleware** intercepta a requisição.
3. A assinatura do token é verificada.
4. Se o token for válido e não estiver expirado, o ID do usuário é anexado à requisição e o fluxo segue para o Controller.

---

## 🚀 Proteções Adicionais

### Rate Limiting
Para evitar ataques de força bruta no login, implementamos um sistema de **Rate Limit** via `RateLimitService`. 
- **Configuração**: 5 tentativas por minuto (ajustável no `env.php`).
- **Bloqueio**: Se o limite é excedido, a API retorna um erro `429 Too Many Requests`.

### Proteção de Recuperação de Senha
Os tokens de reset de senha:
- São hashed antes de ir para o banco de dados (`token_hash`).
- Possuem tempo de vida curto (padrão 30 minutos).
- São invalidados imediatamente após o uso bem-sucedido.

---

## 💡 Recomendações de Produção
- Use sempre **HTTPS** para evitar ataques de interceptação (Man-in-the-Middle).
- Troque o `JWT_SECRET` para uma chave longa e aleatória.
- Configure o `JWT_EXPIRES_IN` para um tempo curto (ex: 1 hora) para minimizar riscos em caso de vazamento de token.

---
**Próximo Passo:** [Endpoints de Autenticação](Endpoints-Auth)
