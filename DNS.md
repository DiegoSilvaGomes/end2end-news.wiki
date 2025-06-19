<html>
<body>
<!--StartFragment--><html><head></head><body><p>Claro! Aqui está um conteúdo pronto para uma <strong>página da Wiki do GitHub</strong> explicando o que é <strong>DNS</strong> e como ele funciona. Você pode copiar e colar direto na sua Wiki:</p>
<hr>
<h2>🌐 O que é DNS e como funciona?</h2>
<h3>📌 O que é DNS?</h3>
<p><strong>DNS</strong> (Domain Name System) é o sistema que traduz nomes de domínio legíveis por humanos (como <code inline="">www.google.com</code>) em endereços IP (como <code inline="">142.250.190.4</code>), que são usados pelos computadores para se comunicarem na internet.</p>
<p>Sem o DNS, precisaríamos lembrar e digitar os endereços IP de cada site que queremos acessar, o que seria impraticável.</p>
<hr>
<h3>⚙️ Como o DNS funciona?</h3>
<p>O processo básico de funcionamento do DNS ocorre em etapas:</p>
<p>1️⃣ <strong>O usuário digita um endereço no navegador</strong><br>
Exemplo: <code inline="">www.exemplo.com</code></p>
<p>2️⃣ <strong>O navegador verifica se há cache local</strong><br>
O navegador, sistema operacional ou roteador podem ter o IP correspondente já salvo. Se sim, o site carrega imediatamente.</p>
<p>3️⃣ <strong>Consulta ao resolvedor DNS</strong><br>
Se o cache não tiver o IP, o computador envia a consulta ao servidor DNS configurado (normalmente o do seu provedor de internet).</p>
<p>4️⃣ <strong>Busca nos servidores DNS hierárquicos</strong><br>
Se o servidor do provedor não souber, ele consulta servidores na seguinte ordem:</p>
<ul>
<li>
<p><strong>Root servers (servidores raiz)</strong> — direcionam para o TLD correto (ex: <code inline="">.com</code>, <code inline="">.org</code>).</p>
</li>
<li>
<p><strong>Servidores TLD</strong> — informam quais são os servidores autoritativos do domínio.</p>
</li>
<li>
<p><strong>Servidor autoritativo</strong> — fornece o endereço IP real associado ao domínio.</p>
</li>
</ul>
<p>5️⃣ <strong>Resposta ao navegador</strong><br>
O resolvedor DNS retorna o IP ao navegador, que então conecta ao servidor web correto.</p>
<p>6️⃣ <strong>Cache da resposta</strong><br>
O resultado é armazenado temporariamente em cache para acelerar acessos futuros.</p>
<hr>
<h3>🔑 Tipos de registro DNS comuns</h3>

Tipo | Descrição | Exemplo
-- | -- | --
A | Associa um nome de domínio a um endereço IPv4 | example.com -> 192.0.2.1
AAAA | Associa um nome a um endereço IPv6 | example.com -> 2001:db8::1
CNAME | Alias para outro nome de domínio | www -> example.com
MX | Define servidor de e-mail para o domínio | mail.example.com
TXT | Armazena informações de texto (ex: SPF, verificação) | v=spf1 include:_spf.google.com ~all


<hr>
<h3>📝 Exemplo do fluxo DNS</h3>
<pre><code class="language-plaintext">Você digita: www.exemplo.com
↓
Seu computador pergunta: Qual IP do www.exemplo.com?
↓
Root server → TLD server (.com) → Servidor autoritativo (exemplo.com)
↓
Resposta: 192.0.2.1
↓
Seu navegador acessa o site no IP 192.0.2.1
</code></pre>
<hr>
[image](https://github.com/user-attachments/assets/9144653b-03f8-431e-aee4-6cf34771c277)

<h3>🚀 Dicas</h3>
<ul>
<li>
<p>Você pode usar DNS públicos como o <strong>Google DNS (8.8.8.8)</strong> ou <strong>Cloudflare DNS (1.1.1.1)</strong> para mais velocidade e privacidade.</p>
</li>
<li>
<p>Ferramentas como <code inline="">nslookup</code>, <code inline="">dig</code> ou <code inline="">whois</code> ajudam a inspecionar registros DNS.</p>
</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</body>
</html>