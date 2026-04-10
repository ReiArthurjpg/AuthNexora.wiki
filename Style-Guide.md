# 📏 Padrões de Código - AuthNexora

Para manter a consistência, legibilidade e manutenibilidade do projeto, seguimos os padrões recomendados pela comunidade PHP (PHP-FIG).

---

## 🏗️ PSR-4: Autoloading
Utilizamos o padrão **PSR-4** para o carregamento automático de classes. 
- O namespace base é `App\`.
- As classes estão localizadas na pasta `src/`.
- Cada arquivo deve conter apenas uma classe e o nome do arquivo deve ser idêntico ao nome da classe.

*Exemplo: `App\Controllers\AuthController` deve estar em `src/Controllers/AuthController.php`.*

---

## 🎨 PSR-12: Extended Coding Style
O AuthNexora segue a **PSR-12**, que define regras de formatação como:
- Uso de `<?php` no início do arquivo.
- Declaração de `declare(strict_types=1);` em todos os arquivos.
- Espaçamento consistente (4 espaços, não tabs).
- Abre chaves na mesma linha para métodos e classes.
- Limite suave de 120 caracteres por linha.

---

## 🛡️ Melhores Práticas PHP 8.2+

### 1. Tipagem Estrita (`Strict Types`)
Sempre ative a tipagem estrita no topo do arquivo para evitar conversões silenciosas de tipos.
```php
declare(strict_types=1);
```

### 2. Tipagem de Propriedades e Retornos
Sempre defina o tipo esperado para parâmetros de funções, propriedades de classe e valores de retorno.
```php
public function findById(int $id): ?User { ... }
```

### 3. Injeção de Dependências
Evite instanciar classes complexas dentro de outras. Prefira injetá-las através do construtor para facilitar testes unitários.

### 4. Nomenclatura
- **Classes**: `CamelCase` (ex: `EmailService`).
- **Métodos/Propriedades**: `camelCase` (ex: `sendPasswordReset`).
- **Constantes**: `UPPER_SNAKE_CASE` (ex: `JWT_SECRET`).

---

## 🛠️ Ferramentas Recomendadas
Para garantir que seu código segue os padrões, recomendamos o uso de:
- **PHP_CodeSniffer**: Para detectar violações de estilo.
- **PHPStan / Psalm**: Para análise estática de tipos.

---
**Próximo Passo:** [Tratamento de Erros](Exceptions)
