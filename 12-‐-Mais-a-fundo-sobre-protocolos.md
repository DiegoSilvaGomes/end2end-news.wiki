<html>
<body>
<h2>🌐 Acessando diretamente o IP da Vercel (<code inline="">76.76.21.21</code>) e como o cabeçalho <code inline="">Host</code> afeta a resposta</h2>
<p>Ao tentar depurar um domínio apontado para a Vercel, é comum testar a resposta do servidor diretamente pelo IP. No entanto, isso pode <strong>causar confusão</strong>, pois a Vercel depende fortemente do <strong>campo <code inline="">Host</code></strong> da requisição HTTP para decidir <strong>qual projeto</strong> deve ser servido.</p>
<hr>
<h3>🧪 Cenário: Vercel como servidor DNS autoritativo com múltiplos domínios</h3>
<p>Imagine que a Vercel está servindo <strong>vários domínios</strong> no mesmo IP (<code inline="">76.76.21.21</code>). Quando você acessa esse IP diretamente sem informar qual domínio deseja, o servidor <strong>não sabe qual site mostrar</strong>.</p>
<hr>
<h3>❌ Acessando sem <code inline="">Host</code>: resposta genérica da Vercel</h3>
<pre><code class="language-bash">curl -i https://76.76.21.21
</code></pre>
<p>📥 Resposta típica:</p>
<pre><code class="language-http">HTTP/2 308
location: https://vercel.com/
content-type: text/html; charset=utf-8
x-vercel-id: iad1::xxxxxxx
...
</code></pre>
<p>🧠 <strong>Explicação</strong>:</p>
<ul>
<li>
<p>Como não foi especificado o campo <code inline="">Host</code>, o servidor Vercel <strong>redireciona para a página principal da Vercel</strong> (<code inline="">https://vercel.com/</code>).</p>
</li>
<li>
<p>Isso ocorre porque <strong>o servidor compartilha o IP entre múltiplos domínios</strong> e precisa do <code inline="">Host</code> para identificar o projeto certo.</p>
</li>
</ul>
<hr>
<h3>✅ Acessando com <code inline="">Host</code>: resposta correta do seu projeto</h3>
<pre><code class="language-bash">curl -i -H "Host: meusite.com" https://76.76.21.21
</code></pre>
<p>📥 Resposta esperada (se domínio estiver configurado na Vercel):</p>
<pre><code class="language-http">HTTP/2 200
content-type: text/html; charset=utf-8
x-vercel-id: iad1::xxxxxxx
...
&lt;html&gt;... seu site ...&lt;/html&gt;
</code></pre>
<p>🧠 <strong>Explicação</strong>:</p>
<ul>
<li>
<p>Agora o servidor <strong>sabe que você está requisitando <code inline="">meusite.com</code></strong> e consegue servir a aplicação correta.</p>
</li>
<li>
<p>Isso simula o comportamento de um navegador ao acessar <code inline="">https://meusite.com</code>.</p>
</li>
</ul>
<hr>
<h3>🔍 Por que isso importa?</h3>
<ul>
<li>
<p>A Vercel usa <strong>virtual hosts baseados no campo <code inline="">Host</code></strong>.</p>
</li>
<li>
<p>Sem <code inline="">Host</code>, a requisição <strong>não será roteada ao seu projeto</strong>, mesmo que o domínio aponte corretamente.</p>
</li>
<li>
<p>Testar com <code inline="">curl</code> e <code inline="">-H "Host:..."</code> permite <strong>depurar o DNS e o deploy</strong>.</p>
</li>
</ul>
<hr>
<h3>🧠 Dica extra: o campo <code inline="">Host</code> é essencial em HTTP/1.1+</h3>
<p>Desde o HTTP/1.1, o cabeçalho <code inline="">Host</code> é <strong>obrigatório</strong> para que servidores consigam <strong>identificar qual domínio</strong> o cliente está tentando acessar, principalmente em hospedagens com IP compartilhado (como a Vercel).</p>
<hr>
<h3>✅ Resumo</h3>

Comando curl | Comportamento
-- | --
curl -i https://76.76.21.21 | Redireciona para página genérica da Vercel
curl -i -H "Host: meusite.com" https://76.76.21.21 | Responde corretamente com seu site (se configurado)


<hr>

</body>
</html>