# 📡 Endpoint: `GET /status`

Este endpoint tem como objetivo fornecer informações sobre o estado atual da aplicação e do banco de dados.

## 🔍 Descrição

O endpoint `/status` retorna um JSON com dados diagnósticos úteis, como:

* Data/hora da última atualização da informação.
* Versão do servidor do banco de dados.
* Limite máximo de conexões configuradas.
* Quantidade atual de conexões abertas ao banco.

É especialmente útil para monitoramento e análise de saúde do sistema.

---

## 🧠 Implementação

```js
import database from "infra/database.js";

async function status(request, response) {
  const upddateAt = new Date().toISOString();

  const databaseVersionResult = await database.query("SHOW server_version;");
  const databaseVersionValue = databaseVersionResult.rows[0].server_version;

  const databaseMaxConnectionsResult = await database.query(
    "SHOW max_connections;",
  );
  const databaseMaxConnectionsValue =
    databaseMaxConnectionsResult.rows[0].max_connections;

  const databaseOpenedConnectionsResult = await database.query(
    "SELECT count(*) FROM pg_stat_activity;",
  );
  const databaseOpenedConnectionsValue =
    databaseOpenedConnectionsResult.rows[0].count;

  response.status(200).json({
    update_at: upddateAt,
    dependencies: {
      database: {
        version: databaseVersionValue,
        max_connections: parseInt(databaseMaxConnectionsValue),
        opened_connections: parseInt(databaseOpenedConnectionsValue),
      },
    },
  });
}

export default status;
```

---

## 🧾 Retorno (Response)

### ✅ Status Code: `200 OK`

### 💡 JSON

```json
{
  "update_at": "2025-07-10T15:23:01.123Z",
  "dependencies": {
    "database": {
      "version": "15.4",
      "max_connections": 100,
      "opened_connections": 5
    }
  }
}
```

---

## 🛠️ Consultas SQL Utilizadas

* `SHOW server_version;` → Recupera a versão atual do PostgreSQL.
* `SHOW max_connections;` → Retorna o número máximo de conexões permitidas.
* `SELECT count(*) FROM pg_stat_activity;` → Conta quantas conexões estão abertas no momento.

---

## 📌 Observações

* Todas as chamadas ao banco são **assíncronas**.
* O valor de `max_connections` e `opened_connections` é convertido para número usando `parseInt`.
* A chave `update_at` é gerada no formato ISO 8601, representando o momento da coleta dos dados.

<html>
<body>

<hr>
<h1>✅ Teste: <code inline="">GET /api/v1/status</code></h1>
<p>Este teste garante que o endpoint de status está funcionando corretamente e que retorna os dados esperados com integridade e consistência.</p>
<hr>
<h2>🧪 Descrição do Teste</h2>
<p>O teste verifica:</p>
<ul>
<li>
<p>Código de status da resposta HTTP (<code inline="">200 OK</code>);</p>
</li>
<li>
<p>Presença e validade da chave <code inline="">update_at</code>;</p>
</li>
<li>
<p>Dados corretos sobre a dependência do banco de dados:</p>
<ul>
<li>
<p>Versão exata (<code inline="">16.0</code>);</p>
</li>
<li>
<p>Conexões máximas (<code inline="">100</code>);</p>
</li>
<li>
<p>Conexões abertas (<code inline="">6</code>);</p>
</li>
</ul>
</li>
<li>
<p>Validação de tipo e valor para os campos numéricos.</p>
</li>
</ul>
<hr>
<h2>🧠 Código do Teste</h2>
<pre><code class="language-js">test("GET /api/v1/status", async () =&gt; {
  const response = await fetch("http://localhost:3000/api/v1/status");
  expect(response.status).toBe(200);

  const requestBody = await response.json();

  expect(requestBody.update_at).toBeDefined();

  const parsedUpdateAt = new Date(requestBody.update_at).toISOString();
  expect(requestBody.update_at).toBe(parsedUpdateAt);

  expect(requestBody.dependencies.database.version).toBe("16.0");

  expect(requestBody.dependencies.database.max_connections).toBe(100);
  expect(requestBody.dependencies.database.max_connections).toBeDefined();
  expect(requestBody.dependencies.database.max_connections).not.toBeNaN();

  expect(requestBody.dependencies.database.opened_connections).toBeDefined();
  expect(requestBody.dependencies.database.opened_connections).not.toBeNaN();
  expect(requestBody.dependencies.database.opened_connections).toBe(6);
});
</code></pre>
<hr>
<h2>🧾 Pré-requisitos</h2>
<p>Antes de rodar o teste, certifique-se de que:</p>
<ul>
<li>
<p>A API está rodando localmente em <code inline="">http://localhost:3000</code>;</p>
</li>
<li>
<p>O banco de dados PostgreSQL está ativo e configurado:</p>
<ul>
<li>
<p>Versão: <strong>16.0</strong></p>
</li>
<li>
<p><code inline="">max_connections</code>: <strong>100</strong></p>
</li>
<li>
<p><code inline="">pg_stat_activity</code> com <strong>6 conexões abertas</strong></p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🛠️ Como Rodar os Testes</h2>
<p>Execute o seguinte comando:</p>
<pre><code class="language-bash">npm test
</code></pre>
<p>ou, se estiver utilizando o Jest diretamente:</p>
<pre><code class="language-bash">npx jest
</code></pre>
<hr>
<h2>✔️ Critérios de Sucesso</h2>

Validação | Esperado
-- | --
Código HTTP da resposta | 200
update_at presente e em formato válido | ISO 8601
Versão do banco | "16.0"
Máximo de conexões | 100 (número)
Conexões abertas | 6 (número)
Campos numéricos não devem ser NaN | true


<hr>
<h2>🚨 Possíveis Falhas</h2>
<ul>
<li>
<p>Banco de dados não configurado corretamente.</p>
</li>
<li>
<p>Versão diferente do PostgreSQL.</p>
</li>
<li>
<p>Conexões reais diferentes do esperado (6).</p>
</li>
<li>
<p>Problemas de rede/localhost.</p>
</li>
</ul>
<blockquote>
<p>Dica: Se as conexões abertas variam em cada execução, considere usar <em>matchers</em> como <code inline="">toBeGreaterThan</code> ou <code inline="">toBeLessThanOrEqual</code>.</p>
</blockquote>
<hr>

</body>
</html>


