<html>
<body>
<h2>🌐 O que é e como funciona o protocolo HTTP</h2>
<p>O <strong>HTTP (HyperText Transfer Protocol)</strong> é o <strong>protocolo de comunicação usado na web</strong> para troca de dados entre clientes (navegadores, apps, etc.) e servidores. Ele define <strong>como</strong> as mensagens são formatadas e <strong>como</strong> os servidores e clientes devem reagir a diferentes comandos.</p>
<hr>
<h3>🚀 Como o HTTP funciona?</h3>
<p>O funcionamento básico do HTTP segue o modelo <strong>requisição → resposta</strong>:</p>
<ol>
<li>
<p>O cliente (ex: navegador) envia uma <strong>requisição HTTP</strong> para o servidor</p>
</li>
<li>
<p>O servidor processa essa requisição</p>
</li>
<li>
<p>O servidor responde com uma <strong>resposta HTTP</strong>, que pode conter dados (ex: HTML, JSON)</p>
</li>
</ol>
<hr>
<h3>🔄 Exemplo de fluxo HTTP</h3>
<pre><code class="language-plaintext">Cliente ➡️  GET /index.html HTTP/1.1
          Host: www.exemplo.com

Servidor ➡️  HTTP/1.1 200 OK
            Content-Type: text/html
            &lt;html&gt;...&lt;/html&gt;
</code></pre>
<hr>
<h3>📦 Componentes de uma requisição HTTP</h3>
<ul>
<li>
<p><strong>Método (Verbo HTTP)</strong>: define a ação desejada (GET, POST, PUT, DELETE, etc.)</p>
</li>
<li>
<p><strong>URL</strong>: o recurso desejado (ex: <code inline="">/produtos</code>)</p>
</li>
<li>
<p><strong>Headers</strong>: metadados (ex: tipo de conteúdo, autenticação)</p>
</li>
<li>
<p><strong>Body (corpo da requisição)</strong>: opcional, usado em POST, PUT etc., com os dados enviados</p>
</li>
</ul>
<hr>
<h3>📥 Métodos HTTP mais comuns</h3>

Método | Descrição
-- | --
GET | Solicita dados de um recurso
POST | Envia dados para criar um recurso
PUT | Atualiza um recurso existente
DELETE | Remove um recurso
PATCH | Atualiza parcialmente um recurso


<hr>
<h3>🔐 HTTP vs HTTPS</h3>
<ul>
<li>
<p><strong>HTTP</strong>: texto puro, não criptografado</p>
</li>
<li>
<p><strong>HTTPS</strong>: HTTP sobre TLS/SSL, <strong>criptografado</strong>, mais seguro</p>
</li>
<li>
<p>HTTPS é o padrão atual para segurança na web</p>
</li>
</ul>
<hr>
<h3>🧠 Por que entender o HTTP é importante?</h3>
<ul>
<li>
<p>Toda comunicação web é baseada nesse protocolo</p>
</li>
<li>
<p>Ajuda a <strong>depurar, testar e construir APIs</strong></p>
</li>
<li>
<p>Essencial para trabalhar com <strong>REST</strong>, <strong>GraphQL</strong>, <strong>fetch/Axios</strong>, etc.</p>
</li>
<li>
<p>Permite lidar com <strong>segurança, performance e arquitetura</strong> de forma mais consciente</p>
</li>
</ul>
<hr>
<h3>🛠️ Ferramentas para ver o HTTP em ação</h3>
<ul>
<li>
<p><strong>DevTools do navegador</strong>: aba Network</p>
</li>
<li>
<p><strong>Postman / Insomnia</strong>: simular requisições HTTP</p>
</li>
<li>
<p><strong>cURL / HTTPie</strong>: ferramentas via terminal</p>
</li>
</ul>
<hr>

</body>
</html>