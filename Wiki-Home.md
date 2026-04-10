# 🏠 Página Inicial - AuthNexora

Bem-vindo à Wiki do **AuthNexora**!

O **AuthNexora** é uma solução de backend especializada em autenticação e gestão de usuários, construída com foco em segurança, performance e simplicidade de integração. Este projeto serve como um "mecanismo central" para aplicações que precisam de um sistema de login robusto, seguindo as melhores práticas do ecossistema PHP moderno.

---

## 🎯 Objetivos do Projeto

O principal objetivo do AuthNexora é fornecer uma base sólida e reutilizável para autenticação de APIs, resolvendo problemas comuns como:
1.  **Segurança de Credenciais**: Implementação de hashing seguro para senhas.
2.  **Autenticação Stateless**: Uso de tokens JWT (JSON Web Tokens) para escalabilidade.
3.  **Fluxo de Recuperação**: Sistema completo de "esqueci minha senha" com validação de tokens temporários.
4.  **Desenvolvedor em Primeiro Lugar**: Documentação interativa via Swagger para facilitar a integração com frontends (React, Vue, Next.js, etc.).
5.  **Arquitetura Limpa**: Separação clara de responsabilidades (Controllers, Services, Repositories).

---

## 🔥 Principais Funcionalidades

- **Registro de Usuário**: Validação de e-mail único e confirmação de senha.
- **Login Gerenciado**: Emissão de tokens JWT com tempo de expiração configurável.
- **Perfil do Usuário**: Endpoint protegido para recuperação de dados do usuário logado.
- **Recuperação de Senha**: Envio de e-mails de recuperação e redefinição segura.
- **Dashboard de Documentação**: Interface visual para testar todos os endpoints em tempo real.
- **Rate Limiting**: Proteção básica contra tentativas excessivas de login (Brute force).

---

## 🛠️ Stack Tecnológica

O núcleo do projeto é composto por:
- **Linguagem**: PHP 8.2+ (Typed code)
- **Banco de Dados**: MySQL
- **Autenticação**: Firebase JWT
- **E-mails**: PHPMailer
- **Documentação**: Swagger-PHP / OpenAPI 3.0
- **Autoloading**: Composer (PSR-4)

---

## 🗺️ Próximos Passos
Para começar a usar o AuthNexora no seu ambiente local, siga para o nosso [**Guia de Instalação**](Instalação).
