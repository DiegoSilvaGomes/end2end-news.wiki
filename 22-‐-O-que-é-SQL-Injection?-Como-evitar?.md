<html>
<body>

<h1>🛡️ O que é SQL Injection? Como evitar?</h1>
<h2>🔍 Definição</h2>
<p><strong>SQL Injection</strong> é uma vulnerabilidade de segurança que ocorre quando comandos SQL são inseridos maliciosamente por usuários em campos de entrada, URLs ou variáveis, sendo interpretados diretamente pelo banco de dados.</p>
<p>Isso permite que um atacante:</p>
<ul>
<li>
<p>Visualize dados sensíveis sem autorização;</p>
</li>
<li>
<p>Modifique ou exclua registros;</p>
</li>
<li>
<p>Execute comandos perigosos no banco;</p>
</li>
<li>
<p>Comprometa a integridade da aplicação.</p>
</li>
</ul>
<hr>
<h2>💣 Exemplo de Código Vulnerável</h2>
<pre><code class="language-js">const databaseOpenedConnectionsResult = await database.query(
  "SELECT count(*) FROM pg_stat_activity WHERE datname = 'local_db';"
);
const databaseOpenedConnectionsValue =
  databaseOpenedConnectionsResult.rows[0].count;
</code></pre>
<h3>❌ Por que isso é perigoso?</h3>
<p>Se o valor <code inline="">'local_db'</code> viesse de uma entrada externa (como uma query string, body ou variável de ambiente não sanitizada), um atacante poderia injetar SQL malicioso, por exemplo:</p>
<pre><code class="language-js">const dbName = req.query.db; // Imagine que isso é 'local_db'; DROP TABLE users; --
await database.query(
  `SELECT count(*) FROM pg_stat_activity WHERE datname = '${dbName}';`
);
</code></pre>
<p>Esse código executaria <strong>dois comandos SQL</strong>, sendo o segundo destrutivo (<code inline="">DROP TABLE users;</code>), pois a interpolação direta de strings insere o valor sem nenhuma proteção.</p>
<hr>
<h2>✅ Correção Segura com Query Parametrizado</h2>
<pre><code class="language-js">const databaseName = process.env.POSTGRES_DB;
const databaseOpenedConnectionsResult = await database.query({
  text: `
    SELECT COUNT(*) AS count
    FROM pg_stat_activity
    WHERE datname = $1;
  `,
  values: [databaseName],
});
const databaseOpenedConnectionsValue =
  databaseOpenedConnectionsResult.rows[0].count;
</code></pre>
<h3>🧩 Por que isso é seguro?</h3>
<ul>
<li>
<p>O uso de <strong>placeholders</strong> (<code inline="">$1</code>) impede que valores injetados sejam interpretados como comandos SQL.</p>
</li>
<li>
<p>Os valores são enviados separadamente pelo driver do banco de dados, que os trata como <strong>dados literais</strong>, não como código.</p>
</li>
<li>
<p>Essa abordagem é conhecida como <strong>query parametrizada</strong> ou <strong>prepared statement</strong>.</p>
</li>
</ul>
<hr>
<h2>🛠️ Boas práticas para evitar SQL Injection</h2>

Prática recomendada | Descrição
-- | --
✅ Use sempre query parametrizada | Nunca monte SQL com concatenação direta de variáveis
✅ Valide e sanitize entradas do usuário | Use validações fortes para tipos, formatos e limites
✅ Restrinja permissões do usuário do banco | O usuário da aplicação deve ter apenas os acessos necessários
✅ Mantenha bibliotecas de banco atualizadas | Para garantir proteção contra vulnerabilidades conhecidas
✅ Use ORM ou query builders de confiança | Ferramentas como Prisma, Sequelize, Knex ajudam a abstrair e proteger


<hr>
<h2>🚨 Consequências de SQL Injection</h2>
<ul>
<li>
<p>Vazamento de dados sigilosos (ex: senhas, cartões, CPF).</p>
</li>
<li>
<p>Exclusão de tabelas.</p>
</li>
<li>
<p>Elevação de privilégio no sistema.</p>
</li>
<li>
<p>Perda de confiança por parte de usuários e clientes.</p>
</li>
</ul>
<hr>
<h2>📚 Conclusão</h2>
<p>Evitar SQL Injection é fundamental para garantir a segurança da sua aplicação. Sempre trate dados externos como não confiáveis e use consultas parametrizadas como padrão.</p>
<p>Se você estiver usando <code inline="">pg</code> (node-postgres), <code inline="">Sequelize</code>, <code inline="">Prisma</code> ou outro ORM, <strong>explore os recursos de segurança integrados</strong>.</p>
<hr>

</body>
</html>