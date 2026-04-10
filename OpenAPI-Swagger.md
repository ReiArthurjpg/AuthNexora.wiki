# 📖 OpenAPI e Swagger - AuthNexora

O AuthNexora utiliza o **Swagger (OpenAPI 3.0)** para documentar seus endpoints. Isso permite que desenvolvedores testem a API de forma interativa sem precisar de ferramentas externas como Postman ou Insomnia.

---

## 🛠️ Como Funciona
A documentação é gerada automaticamente a partir de anotações (Attributes) no código PHP localizados na pasta `api/src`. O arquivo resultante é o `api/public/openapi.json`.

---

## 🚀 Gerando a Documentação (CLI)

Sempre que você adicionar um novo endpoint ou alterar um atributo no código (ex: mudar a descrição de um campo), você deve atualizar o arquivo JSON da especificação.

Navegue até a pasta `api` e execute o seguinte comando:

```bash
./vendor/bin/openapi ./src -o ./public/openapi.json
```

### O que este comando faz?
1.  **Exploração**: O binário do `swagger-php` varre a pasta `./src`.
2.  **Leitura**: Ele identifica anotações `@OA\...` ou Atributos PHP 8.
3.  **Saída**: Gera um novo arquivo `./public/openapi.json` com todas as definições da API.

---

## 🌐 Visualizando no Swagger UI

Por padrão, a interface do Swagger está configurada para ler o arquivo `openapi.json` que você gerou.

1.  Certifique-se de que o servidor local está rodando:
    ```bash
    php -S localhost:8080 -t public
    ```
2.  Acesse no navegador:
    ```text
    http://localhost:8080/swagger
    ```

---

## 🎨 Localização das Definições
- **Definições Gerais**: Configurações de servidor, info e esquemas de segurança estão em `api/src/Docs/OpenApi.php`.
- **Endpoints**: Cada controller ou classe específica de documentação contém as anotações de rota (`@OA\Post`, `@OA\Get`, etc).

---
**Dica**: Adicione o comando de geração ao seu workflow de desenvolvimento para garantir que a documentação nunca fique desatualizada!
