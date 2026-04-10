# 🏗️ Arquitetura do Projeto - AuthNexora

O AuthNexora segue uma arquitetura modular e organizada com base na separação de responsabilidades (SoC). Utilizamos o padrão **Layered Architecture** (Arquitetura em Camadas), o que torna o sistema fácil de testar, manter e escalar.

---

## 📂 Camadas do Sistema

O fluxo de uma requisição na API segue o caminho:
`Request` -> `Middleware` -> `Controller` -> `Service` -> `Repository` -> `Database`

### 1. Controllers (`src/Controllers`)
Os Controllers são a porta de entrada da API. Suas responsabilidades são:
- Receber a requisição HTTP.
- Extrair os dados necessários (corpo, query strings).
- Chamar o **Service** apropriado.
- Devolver uma resposta (JSON) usando o Helper de Response.
*Exemplo: `AuthController.php` gerencia as rotas de login e registro.*

### 2. Services (`src/Services`)
Esta é a camada mais importante do projeto. É aqui que mora a **Regra de Negócio**.
- Validações complexas (ex: se o e-mail já existe).
- Lógica de autenticação (verificar senhas, gerar JWT).
- Coordenação de outras ferramentas (envio de e-mail, rate limit).
- O Service não conhece o banco de dados diretamente; ele usa o Repository.
*Exemplo: `AuthService.php` coordena o login comparando hashes e gerando tokens.*

### 3. Repositories (`src/Repositories`)
A camada de persistência.
- Contém as queries SQL brutas ou via PDO.
- Único lugar que interage diretamente com o banco de dados.
- Retorna dados puros para os Services.
*Exemplo: `UserRepository.php` possui métodos como `findByEmail` ou `create`.*

### 4. Middleware (`src/Middleware`)
Filtros que rodam antes de chegar ao Controller.
- Verificação de tokens JWT.
- Proteção de rotas privadas.
*Exemplo: `AuthMiddleware.php` barra usuários não autenticados em rotas sensíveis.*

---

## 🛠️ Outras Pastas Importantes

- **Config**: Contém os arquivos de configuração do sistema e do banco de dados.
- **Helpers**: Utilitários para abstrair objetos de Request e Response, facilitando a manipulação de dados.
- **Docs**: Centraliza as anotações do Swagger para geração automática da documentação OpenAPI.
- **Templates**: Armazena modelos HTML para e-mails (ex: recuperação de senha).

---

## 🎨 Design Patterns Utilizados

1.  **Dependency Injection (DI)**: Componentes são injetados uns nos outros (normalmente via construtor) para evitar acoplamento.
2.  **Singleton (opcional)**: Usado em conexões de banco de dados para garantir uma única instância.
3.  **Data Access Object (DAO)**: Implementado através dos Repositories.

---
**Próximo Passo:** [Modelo de Dados (DB)](Banco-de-Dados)
