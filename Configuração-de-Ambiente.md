# 🔑 Configuração de Ambiente - AuthNexora

O AuthNexora utiliza variáveis de ambiente para gerenciar configurações sensíveis e específicas de cada ambiente (desenvolvimento, produção, etc.). Essas configurações são centralizadas no arquivo `api/src/Config/env.php`.

---

## 📂 Como configurar

Atualmente, a API lê as configurações diretamente das variáveis de ambiente do sistema ou utiliza valores padrão definidos no código. Para produção, recomendamos o uso de um arquivo `.env` (com uma biblioteca como `phpdotenv`) ou a configuração via painel da sua hospedagem.

---

## 🛠️ Variáveis Disponíveis

### 1. Aplicação (`app`)
| Variável | Descrição | Padrão |
| :--- | :--- | :--- |
| `APP_BASE_URL` | URL base da API | `http://localhost:8080` |
| `FRONTEND_RESET_URL` | URL da página de reset no frontend | `http://localhost:3000/reset-password` |

### 2. Banco de Dados (`db`)
| Variável | Descrição | Padrão |
| :--- | :--- | :--- |
| `DB_HOST` | Endereço do servidor MySQL | `127.0.0.1` |
| `DB_PORT` | Porta do servidor MySQL | `3306` |
| `DB_DATABASE` | Nome do banco de dados | `authnexora` |
| `DB_USERNAME` | Usuário do banco | `root` |
| `DB_PASSWORD` | Senha do banco | `""` (vazio) |

### 3. Segurança e JWT (`jwt`)
Atenção: Sempre altere o `JWT_SECRET` em ambientes de produção.
| Variável | Descrição | Padrão |
| :--- | :--- | :--- |
| `JWT_SECRET` | Chave secreta para assinar tokens | `change-me` |
| `JWT_ISSUER` | Identificador de quem emitiu o token | `authnexora-api` |
| `JWT_EXPIRES_IN` | Tempo de vida do token (segundos) | `3600` (1 hora) |

### 4. E-mail (`mail`)
Configurações para o envio de e-mails de recuperação de senha.
| Variável | Descrição | Padrão |
| :--- | :--- | :--- |
| `MAIL_HOST` | Servidor SMTP | `smtp.mailtrap.io` |
| `MAIL_PORT` | Porta SMTP | `587` |
| `MAIL_USERNAME` | Usuário do SMTP | `""` |
| `MAIL_PASSWORD` | Senha do SMTP | `""` |
| `MAIL_ENCRYPTION` | Tipo de criptografia (`tls` ou `ssl` ) | `tls` |
| `MAIL_FROM_EMAIL` | E-mail de remetente | `no-reply@nexora.com` |
| `MAIL_FROM_NAME` | Nome do remetente | `Nexora` |

---

## 🛡️ Configurações de Segurança Internas

Alem das variáveis acima, existem parâmetros de segurança definidos em `env.php`:
- `reset_token_ttl_minutes`: 30 minutos (tempo para o link de reset expirar).
- `rate_limit_max_attempts`: 5 tentativas (limite de erros no login).
- `rate_limit_window_seconds`: 60 segundos (tempo de bloqueio).

---

## 💡 Dica de Segurança
Nunca comite senhas ou chaves secretas reais no seu repositório Git. Use o `env.php` apenas para carregar os valores reais via `getenv()`.

---
**Próximo Passo:** [Arquitetura do Projeto](Arquitetura)
