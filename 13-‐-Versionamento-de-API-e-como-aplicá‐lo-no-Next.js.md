
---

## 📦 Versionamento de API e como aplicá-lo no Next.js

### ✨ O que é Versionamento de API?

Versionamento de API é o processo de gerenciar mudanças em uma API sem quebrar a compatibilidade com clientes existentes. Ele permite:

* Evoluir a API de forma controlada
* Introduzir novos recursos sem afetar versões antigas
* Corrigir bugs em versões específicas

---

### 📌 Formas comuns de versionamento

1. **Via URL (mais comum)**
   Exemplo:

   ```
   /api/v1/users
   /api/v2/users
   ```

2. **Via Header**
   Exemplo:

   ```
   GET /users
   Headers: Accept-Version: v1
   ```

3. **Via Query String**
   Exemplo:

   ```
   /api/users?version=1
   ```

> No Next.js, a abordagem via **URL** é a mais prática e comum.

---

### 🚀 Versionamento de API no Next.js

O Next.js oferece suporte nativo a rotas de API em `pages/api`. Para implementar versionamento, podemos organizar as rotas com subpastas para cada versão:

#### 📁 Estrutura de exemplo

```
/pages
  /api
    /v1
      users.js
    /v2
      users.js
```

Cada arquivo corresponde a uma rota:

* `/api/v1/users`
* `/api/v2/users`

#### 📄 Exemplo de código

**`pages/api/v1/users.js`**

```js
export default function handler(req, res) {
  res.status(200).json({ version: "v1", users: ["Alice", "Bob"] });
}
```

**`pages/api/v2/users.js`**

```js
export default function handler(req, res) {
  res.status(200).json({ version: "v2", users: ["Alice", "Bob", "Charlie"] });
}
```

---

### 🛠️ Boas práticas

* Sempre documente as mudanças entre versões.
* Evite mudanças quebradoras (breaking changes) sem uma nova versão.
* Prefira usar `/v1`, `/v2`, etc., na URL para clareza e controle.
* Mantenha suporte às versões antigas até garantir que todos os clientes migraram.

---

### ✅ Conclusão

O versionamento é essencial para manter sua API estável e confiável à medida que ela evolui. No Next.js, a estrutura de diretórios permite implementar versionamento de forma simples e eficaz.

---

