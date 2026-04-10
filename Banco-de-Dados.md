# 🗄️ Modelo de Dados - AuthNexora

O AuthNexora utiliza um modelo de dados relacional (MySQL) otimizado para segurança e rastreabilidade de ações de autenticação.

---

## 📊 Diagrama de Entidade e Relacionamento

Abaixo está a representação visual das tabelas e como elas se conectam:

```mermaid
erDiagram
    USERS ||--o{ PASSWORD_RESETS : "solicita"
    
    USERS {
        bigint id PK
        string name
        string email UK
        string password_hash
        boolean is_email_verified
        timestamp created_at
        timestamp updated_at
    }
    
    PASSWORD_RESETS {
        bigint id PK
        bigint user_id FK
        string token_hash
        datetime expires_at
        datetime used_at
        timestamp created_at
    }
```

---

## 📝 Descrição das Tabelas

### 1. Tabela `users`
Armazena as informações principais de cada usuário do sistema.

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | BIGINT (PK) | Identificador único incremental. |
| `name` | VARCHAR(120) | Nome completo do usuário. |
| `email` | VARCHAR(190) | E-mail (único) usado para login. |
| `password_hash` | VARCHAR(255) | Hash da senha (gerado com `password_hash`). |
| `is_email_verified`| TINYINT(1) | Status de verificação do e-mail (0 ou 1). |
| `created_at` | TIMESTAMP | Data e hora de criação. |
| `updated_at` | TIMESTAMP | Data e hora da última atualização. |

### 2. Tabela `password_resets`
Gerencia os tokens de recuperação de senha solicitados pelos usuários.

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | BIGINT (PK) | Identificador único incremental. |
| `user_id` | BIGINT (FK) | ID do usuário que solicitou o reset. |
| `token_hash` | VARCHAR(255) | Hash do token enviado por e-mail (para segurança). |
| `expires_at` | DATETIME | Data/hora limite para o token ser usado. |
| `used_at` | DATETIME | Registro de quando o token foi utilizado (null se não usado).|
| `created_at` | TIMESTAMP | Data e hora da solicitação. |

---

## 🛡️ Considerações de Segurança no Banco

1.  **Unique Indexes**: O campo `email` possui uma constraint UNIQUE para evitar duplicidade de contas.
2.  **Hashing**: Nunca armazenamos senhas ou tokens em texto puro. Sempre usamos hashes resistentes.
3.  **Foreign Keys**: Utilizamos integridade referencial (`fk_password_resets_user`) para garantir que os resets estejam sempre ligados a usuários válidos.

---
**Próximo Passo:** [Segurança e JWT](Segurança)
