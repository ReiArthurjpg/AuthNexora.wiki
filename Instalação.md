# ⚙️ Guia de Instalação - AuthNexora

Siga este guia para configurar o ambiente de desenvolvimento local e colocar a API em funcionamento.

---

## 📋 Requisitos do Sistema

Antes de começar, certifique-se de ter instalado:
- **PHP 8.2 ou superior** (Recomendado 8.3)
- **MySQL 5.7 ou superior** (ou MariaDB)
- **Composer** (Gerenciador de dependências do PHP)
- Um ambiente de servidor local como **XAMPP**, **Laragon**, ou usar o servidor embutido do PHP.

---

## 🚀 Passo a Passo

### 1. Clonar o Repositório
Abra o terminal e execute:
```bash
git clone https://github.com/ReiArthurjpg/AuthNexora.git
cd AuthNexora
```

### 2. Instalar Dependências
Navegue até a pasta `api` e instale os pacotes via Composer:
```bash
cd api
composer install
```

### 3. Configurar o Banco de Dados
1. Acesse seu gerenciador de banco de dados (ex: phpMyAdmin ou CLI).
2. Crie um novo banco de dados chamado `authnexora`.
3. Importe o esquema inicial localizado em:
   ```bash
   api/database/schema.sql
   ```

### 4. Variáveis de Ambiente
A API utiliza o arquivo `api/src/Config/env.php` para carregar as configurações. Você pode configurar as variáveis de ambiente no seu sistema ou editar os valores padrão para testes locais.

As principais configurações incluem:
- **DB_HOST**: Geralmente `127.0.0.1`.
- **DB_DATABASE**: `authnexora`.
- **DB_USERNAME**: Seu usuário MySQL (ex: `root`).
- **DB_PASSWORD**: Sua senha do MySQL.
- **MAIL_HOST / MAIL_PORT**: Credenciais SMTP (recomendado usar [Mailtrap](https://mailtrap.io) para testes).

### 5. Iniciar o Servidor
Você pode subir a API rapidamente usando o servidor embutido do PHP:
```bash
# Dentro da pasta /api
php -S localhost:8080 -t public
```

---

## ✅ Verificação
Após iniciar o servidor, abra seu navegador e acesse:
```text
http://localhost:8080/swagger
```
Se você visualizar a interface do **Swagger UI**, a instalação foi concluída com sucesso!

---

## 🛠️ Solução de Problemas
- **Erro de Conexão com DB**: Verifique se o serviço do MySQL está rodando e se as credenciais no `env.php` estão corretas.
- **Composer Not Found**: Certifique-se de que o Composer está no seu PATH global.
- **Erro 404 nos Endpoints**: Certifique-se de que o comando do servidor está apontando para a pasta `public`.

---
**Próximo Passo:** [Configuração de Ambiente](Configuração-de-Ambiente)
