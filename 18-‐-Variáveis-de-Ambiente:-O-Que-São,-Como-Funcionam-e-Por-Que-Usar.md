## 🧩 O Que São Variáveis de Ambiente?

Variáveis de ambiente (**environment variables**) são pares de chave-valor definidos fora do código-fonte da aplicação. Elas armazenam informações sensíveis ou específicas do ambiente, como:

* Credenciais de banco de dados
* Tokens de API
* Chaves secretas
* Portas de execução
* URLs de serviços externos

Exemplo:

```bash
DATABASE_URL=postgres://user:password@localhost:5432/mydb
```

---

## ⚙️ Como Funcionam?

Durante a execução da aplicação, o ambiente (sistema operacional ou servidor) disponibiliza essas variáveis, que podem ser acessadas via código.

### 📌 No Node.js / JavaScript:

Você acessa variáveis de ambiente com `process.env`:

```js
const dbUrl = process.env.DATABASE_URL;
```

### 📁 Com arquivos `.env` (via `dotenv` ou suporte nativo do Next.js):

Crie um arquivo `.env` na raiz do projeto:

```
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=local_user
POSTGRES_DB=local_db
POSTGRES_PASSWORD=local_password
```

No Next.js, variáveis com prefixo `NEXT_PUBLIC_` são expostas no frontend:

```env
NEXT_PUBLIC_API_URL=https://api.exemplo.com
```

E no código:

```js
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

No docker compose com a propriedade env_file:

```docker
services:
  database:
    image: "postgres:16.0-alpine3.18"
    env_file:
      - ../.env
    ports:
      - "5432:5432"
```
---

## 🚨 Por Que Variáveis de Ambiente São Importantes?

### ✅ **1. Separação de Configuração e Código**

Permite que você altere comportamentos do sistema (ex: conectar a outro banco) sem tocar no código-fonte.

### 🔐 **2. Segurança**

Mantém senhas, chaves e tokens fora do versionamento (e.g., Git). Nunca suba seu `.env` para o GitHub!

Adicione isso ao `.gitignore`:

```bash
.env
```

### 🔄 **3. Portabilidade**

Facilita a execução da mesma aplicação em diferentes ambientes (desenvolvimento, staging, produção) com configurações distintas.

### 🌍 **4. Compatibilidade com Plataformas de Deploy**

Plataformas como Vercel, Heroku, Netlify e AWS usam variáveis de ambiente para configurar aplicações em tempo de execução.

---

## 🧪 Boas Práticas

* ✅ Use `.env` para desenvolvimento local.
* ✅ Crie `.env.example` para documentar as variáveis necessárias.
* ❌ Nunca suba `.env` com dados reais para o Git.
* ✅ Use nomes descritivos e consistentes (`DATABASE_URL`, `JWT_SECRET`, etc).
* ✅ No Next.js, prefixe variáveis públicas com `NEXT_PUBLIC_`.

---

## 📁 Exemplo de `.env.example`

```env
# Banco de dados
DATABASE_URL=postgres://user:password@localhost:5432/mydb

# API externa
NEXT_PUBLIC_API_URL=https://api.exemplo.com

# Chave secreta do JWT
JWT_SECRET=sua_chave_jwt_super_secreta
```

---

## 📌 Conclusão

As variáveis de ambiente são essenciais para construir aplicações **seguras, configuráveis e portáveis**. Use-as sempre que for preciso armazenar dados sensíveis ou informações específicas do ambiente em que a aplicação está rodando.


