<html>
<body>
<h1>🛠️ Como investigar logs na Vercel (Produção)</h1>
<h2>📍 Cenário</h2>
<p>Você está publicando uma API na Vercel, mas a rota <code inline="">/api/v1/status</code> está retornando <strong>erro 500</strong>. Isso acontece porque o banco de dados ainda <strong>não está configurado em produção</strong> e as <strong>variáveis de ambiente não foram definidas na Vercel</strong>.</p>
<hr>
<h2>📊 Investigando Logs via <code inline="">console.log</code></h2>
<p>Antes de resolver o problema das variáveis ausentes, é importante <strong>diagnosticar</strong> o que a aplicação está tentando usar como credenciais.</p>
<p>Para isso, adicione um <code inline="">console.log</code> estratégico antes da conexão com o banco:</p>
<pre><code class="language-js">console.log("Connecting to database with config:", {
  host: process.env.POSTGRES_HOST,
  port: process.env.POSTGRES_PORT,
  user: process.env.POSTGRES_USER,
  database: process.env.POSTGRES_DB,
  password: process.env.POSTGRES_PASSWORD,
});
</code></pre>
<p>💡 Dica: Em ambientes produtivos, <strong>evite expor senhas reais</strong> em logs. Aqui estamos logando para fins de depuração inicial.</p>
<hr>
<h2>📋 Exemplo de Log Visualizado na Vercel</h2>
<p>Quando o código acima for executado, você verá algo como:</p>
<pre><code class="language-plaintext">Connecting to database with config: {
  host: undefined,
  port: undefined,
  user: undefined,
  database: undefined,
  password: undefined
}
</code></pre>
<p>Ou, se algumas variáveis foram configuradas parcialmente:</p>
<pre><code class="language-plaintext">Connecting to database with config: {
  host: 'db.production.example.com',
  port: '5432',
  user: 'admin_user',
  database: undefined,
  password: undefined
}
</code></pre>
<hr>
<h2>🛰️ Acessando os Logs na Vercel</h2>
<ol>
<li>
<p>Acesse o <a href="https://vercel.com/dashboard">Vercel Dashboard</a>.</p>
</li>
<li>
<p>Selecione o projeto da API.</p>
</li>
<li>
<p>Vá até a aba <strong>"Deployments"</strong>.</p>
</li>
<li>
<p>Clique no deployment ativo (Production).</p>
</li>
<li>
<p>Acesse a aba <strong>"Logs"</strong> no menu lateral.</p>
</li>
<li>
<p>Filtre por <strong>Function Logs</strong> (se necessário).</p>
</li>
<li>
<p>Busque pelo texto:<br>
<code inline="">Connecting to database with config:</code></p>
</li>
</ol>
<hr>
<h2>📌 Solução do Erro 500</h2>
<p>Após identificar que as variáveis estão ausentes (ou incorretas), configure as variáveis diretamente na Vercel:</p>
<ol>
<li>
<p>Em <strong>Settings</strong> do projeto na Vercel.</p>
</li>
<li>
<p>Vá até <strong>Environment Variables</strong>.</p>
</li>
<li>
<p>Defina:</p>
</li>
</ol>

Nome | Valor
-- | --
POSTGRES_HOST | (ex.: db.example.com)
POSTGRES_PORT | (ex.: 5432)
POSTGRES_USER | (ex.: user_prod)
POSTGRES_DB | (ex.: app_prod)
POSTGRES_PASSWORD | (senha segura)


<ol start="4">
<li>
<p>Reimplante (Redeploy) o projeto após salvar.</p>
</li>
</ol>
<hr>
<h2>🚨 Considerações Importantes</h2>
<ul>
<li>
<p><strong>Não</strong> mantenha <code inline="">console.log</code> de senhas em produção após concluir o diagnóstico.</p>
</li>
<li>
<p>Prefira mascarar informações sensíveis (ex.: <code inline="">password: process.env.POSTGRES_PASSWORD ? '[HIDDEN]' : undefined</code>).</p>
</li>
<li>
<p>Caso o erro persista, use tratamento adequado de exceções e envie mensagens descritivas para os logs.</p>
</li>
</ul>
<hr>
<h2>✅ Dicas Finais</h2>
<ul>
<li>
<p>Sempre configure variáveis de ambiente no ambiente correto (Production, Preview ou Development).</p>
</li>
<li>
<p>Use <code inline="">console.error</code> para registrar exceções capturadas.</p>
</li>
<li>
<p>Monitore os logs regularmente após cada deployment para detectar problemas rapidamente.</p>
</li>
</ul>
<hr>
<p>Se desejar, posso incluir exemplos de captura de erros (<code inline="">try/catch</code>) ou de logs mais seguros para ambientes produtivos. Quer adicionar isso?</p></body></html><!--EndFragment-->
</body>
</html>Aqui está uma página da **Wiki do GitHub** em **Markdown**, explicando como investigar logs na **Vercel** em ambiente de produção para diagnosticar o erro 500 da rota `/api/v1/status`:

---

# 🛠️ Como investigar logs na Vercel (Produção)

## 📍 Cenário

Você está publicando uma API na Vercel, mas a rota `/api/v1/status` está retornando **erro 500**. Isso acontece porque o banco de dados ainda **não está configurado em produção** e as **variáveis de ambiente não foram definidas na Vercel**.

---

## 📊 Investigando Logs via `console.log`

Antes de resolver o problema das variáveis ausentes, é importante **diagnosticar** o que a aplicação está tentando usar como credenciais.

Para isso, adicione um `console.log` estratégico antes da conexão com o banco:

```js
console.log("Connecting to database with config:", {
  host: process.env.POSTGRES_HOST,
  port: process.env.POSTGRES_PORT,
  user: process.env.POSTGRES_USER,
  database: process.env.POSTGRES_DB,
  password: process.env.POSTGRES_PASSWORD,
});
```

💡 Dica: Em ambientes produtivos, **evite expor senhas reais** em logs. Aqui estamos logando para fins de depuração inicial.

---

## 📋 Exemplo de Log Visualizado na Vercel

Quando o código acima for executado, você verá algo como:

```plaintext
Connecting to database with config: {
  host: undefined,
  port: undefined,
  user: undefined,
  database: undefined,
  password: undefined
}
```

Ou, se algumas variáveis foram configuradas parcialmente:

```plaintext
Connecting to database with config: {
  host: 'db.production.example.com',
  port: '5432',
  user: 'admin_user',
  database: undefined,
  password: undefined
}
```

---

## 🛰️ Acessando os Logs na Vercel

1. Acesse o [[Vercel Dashboard](https://vercel.com/dashboard)](https://vercel.com/dashboard).
2. Selecione o projeto da API.
3. Vá até a aba **"Deployments"**.
4. Clique no deployment ativo (Production).
5. Acesse a aba **"Logs"** no menu lateral.
6. Filtre por **Function Logs** (se necessário).
7. Busque pelo texto:
   `Connecting to database with config:`

---

## 📌 Solução do Erro 500

Após identificar que as variáveis estão ausentes (ou incorretas), configure as variáveis diretamente na Vercel:

1. Em **Settings** do projeto na Vercel.
2. Vá até **Environment Variables**.
3. Defina:

| Nome               | Valor                   |
| ------------------ | ----------------------- |
| POSTGRES\_HOST     | (ex.: `db.example.com`) |
| POSTGRES\_PORT     | (ex.: `5432`)           |
| POSTGRES\_USER     | (ex.: `user_prod`)      |
| POSTGRES\_DB       | (ex.: `app_prod`)       |
| POSTGRES\_PASSWORD | (senha segura)          |

4. Reimplante (Redeploy) o projeto após salvar.

---

## 🚨 Considerações Importantes

* **Não** mantenha `console.log` de senhas em produção após concluir o diagnóstico.
* Prefira mascarar informações sensíveis (ex.: `password: process.env.POSTGRES_PASSWORD ? '[HIDDEN]' : undefined`).
* Caso o erro persista, use tratamento adequado de exceções e envie mensagens descritivas para os logs.

---

## ✅ Dicas Finais

* Sempre configure variáveis de ambiente no ambiente correto (Production, Preview ou Development).
* Use `console.error` para registrar exceções capturadas.
* Monitore os logs regularmente após cada deployment para detectar problemas rapidamente.

