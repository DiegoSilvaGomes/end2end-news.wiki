# Infraestrutura, pg e módulo `database.js`

## 📁 1. Reorganizando a Estrutura do Projeto

Para organizar melhor os arquivos relacionados à infraestrutura, crie a pasta `infra` e mova o arquivo `compose.yaml` para dentro dela:

```bash
mkdir infra
mv compose.yaml infra/
```

---

## 📦 2. Instalando Dependência do PostgreSQL

Adicione o módulo `pg` na versão `8.11.3` ao projeto:

```bash
npm install pg@8.11.3
```

---

## 🔧 3. Atualizando Script de Teste no `package.json`

Atualize o script `test:watch` no `package.json` para utilizar o comando correto do Jest:

```json
"scripts": {
  "test": "jest",
  "test:watch": "jest --watchAll"
}
```

---

## 🗃️ 4. Criando o Arquivo `database.js` na Pasta `infra`

Crie o arquivo `infra/database.js` com a configuração da conexão com o PostgreSQL **sem uso de variáveis de ambiente**:

```js
// infra/database.js
import { Client } from "pg";

async function query(queryObject) {
  const client = new Client({
    host: "localhost",
    port: 5432,
    user: "postgres",
    database: "postgres",
    password: "local_password",
  });
  await client.connect();
  const result = await client.query(queryObject);
  await client.end();
  return result;
}

export default {
  query: query,
};

```

---

## 🔁 5. Utilizando a Conexão na Rota de Status

Edite a rota da API `/status/index.js` para chamar a função de conexão do banco e verificar se está ativa:

```js
import database from "../../../../infra/database.js";

async function status(request, response) {
  const result = await database.query("SELECT 1 + 1 as sum;");
  console.log("Database query result:", result.rows);
  response.status(200).json({ message: "API is working" });
}

export default status;

```

---

## ✅ Resultado Esperado

* Pasta `infra` criada e `compose.yaml` movido.
* Módulo `pg@8.11.3` instalado.
* Script `test:watch` ajustado para `jest --watchAll`.
* Arquivo `database.js` criado com conexão direta ao PostgreSQL.
* Rota `/status/index.js` atualizada para verificar a conexão com o banco.

---

