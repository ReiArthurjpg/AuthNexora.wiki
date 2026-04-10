# 📑 Sumário da Documentação - AuthNexora Wiki

Bem-vindo à documentação oficial do **AuthNexora**. Este guia centraliza todas as informações necessárias para configurar, entender e estender a API de autenticação.

---

## 🚀 Começando
Guia essencial para colocar o projeto no ar.
- [**Página Inicial**](Wiki-Home): Visão geral e objetivos do projeto.
- [**Guia de Instalação**](Instalação): Requisitos do sistema, Composer e configuração inicial.
- [**Variáveis de Ambiente**](Configuração-de-Ambiente): Detalhamento do arquivo `.env` e configurações globais.

## 🛠️ Detalhes Técnicos
Aprofunde-se na engenharia do sistema.
- [**Arquitetura do Projeto**](Arquitetura): Entenda o padrão Controllers, Services e Repositories usado no código.
- [**Modelo de Dados (DB)**](Banco-de-Dados): Diagrama e descrição das tabelas `users` e `password_resets`.
- [**Segurança e JWT**](Segurança): Como implementamos o hashing de senhas e a validação de tokens JWT.

## 📡 API Reference (Swagger)
Documentação dos endpoints e payloads.
- [**Endpoints de Autenticação**](Endpoints-Auth): Registro, Login, Logout e Perfil.
- [**Fluxo de Recuperação de Senha**](Endpoints-Recuperação): Esqueceu a senha, Validação de Token e Redefinição.
- [**Google Authentication**](Endpoints-Google): Como funciona o fluxo de login social via Google OAuth2.
- [**Gerando Spec OpenAPI**](OpenAPI-Swagger): Como atualizar o arquivo `openapi.json` via linha de comando.

---

## 🔐 Integrações e OAuth2
Configurações de terceiros.
- [**Google Cloud Console**](Configuração-Google): Passo a passo para criar credenciais e configurar a tela de consentimento.

---

## 💡 Contribuição e Padrões
- [**Padrões de Código**](Style-Guide): PSR-4, PSR-12 e melhores práticas PHP.
- [**Tratamento de Erros**](Exceptions): Como a API responde a falhas e validações.

---
<p align="center">
  <i>Precisa de ajuda adicional? Abra uma <a href="https://github.com/ReiArthurjpg/AuthNexora/issues">Issue</a> no repositório.</i>
</p>
