## 🌐 Como registrar um domínio próprio no Registro.br e conectar à Vercel

Se você deseja usar um domínio próprio para seu site hospedado na Vercel, siga este guia para registrar e configurar tudo corretamente pelo **Registro.br**.

---

### ✅ 1️⃣ Acesse o Registro.br e crie uma conta

1. Vá até [https://registro.br/](https://registro.br).
2. Clique em **Criar conta** no topo direito (caso ainda não tenha).
3. Preencha seus dados pessoais ou empresariais corretamente, pois eles estarão vinculados ao domínio.

---

### ✅ 2️⃣ Verifique a disponibilidade do domínio

1. No campo de busca da página inicial, digite o domínio desejado (ex: `meusite.com.br`).
2. Clique em **Pesquisar**.
3. Se estiver disponível, clique em **Registrar**.
4. Escolha o período de registro (mínimo de 1 ano).
5. Complete o pagamento.

---

### ✅ 3️⃣ Obtenha os servidores DNS da Vercel

1. Acesse seu painel na Vercel: [https://vercel.com/dashboard](https://vercel.com/dashboard)
2. No projeto desejado, clique em **Settings > Domains**.
3. Adicione o domínio (ex: `meusite.com.br`).
4. A Vercel mostrará os **nameservers** que você deve configurar no Registro.br.
   Exemplo:

   ```
   ns1.vercel-dns.com
   ns2.vercel-dns.com
   ```

---

### ✅ 4️⃣ Configure os servidores DNS no Registro.br

1. No **painel do Registro.br**, clique no domínio registrado.
2. Clique em **Alterar servidores DNS**.
3. Marque a opção **Utilizar servidores DNS próprios**.
4. Informe os nameservers fornecidos pela Vercel:

   ```
   ns1.vercel-dns.com
   ns2.vercel-dns.com
   ```
5. Salve as alterações.

---

### ✅ 5️⃣ Aguarde a propagação do DNS

A alteração dos DNS pode levar **até 24-48 horas** para propagar globalmente (embora geralmente funcione em poucas horas).

Você pode acompanhar a propagação em:
👉 [https://dnschecker.org/](https://dnschecker.org)

---

### ✅ 6️⃣ Finalize a configuração na Vercel

1. Na Vercel, o domínio deverá aparecer como **verified** após a propagação dos DNS.
2. A Vercel cuidará automaticamente do certificado SSL (HTTPS).

---

### ⚡ Dicas importantes

* Ative a **renovação automática** do domínio no Registro.br para não correr risco de expiração.
* Se quiser gerenciar subdomínios ou entradas DNS específicas (ex: `blog.seudominio.com.br`), você pode criar registros na Vercel via painel de Domains.
* O Registro.br não oferece serviço de privacidade WHOIS (os dados do titular ficam públicos no registro).

---
