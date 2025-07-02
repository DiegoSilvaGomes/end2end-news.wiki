## 🐘 Subindo o PostgreSQL com Docker Compose e acessando com `psql`

### 📦 Objetivo

Este guia mostra como:

* Subir um banco de dados **PostgreSQL 16** com **Docker Compose**
* Acessar o banco usando o cliente **`psql`** no **Windows** e **Linux**
* Tudo **sem variáveis de ambiente**, por enquanto

---

### 🧱 1. Compose básico para subir o Postgres

Crie um arquivo `docker-compose.yaml` com o seguinte conteúdo:

```yaml
services:
  database:
    image: "postgres:16.0-alpine3.18"
    environment:
      POSTGRES_PASSWORD: "password"
    ports:
      - "5432:5432"
```

📌 Esse banco estará acessível em `localhost:5432`.

---

### ▶️ 2. Subindo o banco de dados

Execute o comando:

```bash
docker compose up -d
```

Isso vai:

* Baixar a imagem do Postgres (se necessário)
* Subir o container
* Criar o banco `app_db` com o usuário `user` e senha `password`

✅ Para verificar se o container está rodando:

```bash
docker ps
```

---

### 🧪 3. Acessando com `psql`

#### 💻 No **Linux**

1. Instale o `psql` (cliente PostgreSQL):

```bash
sudo apt update
sudo apt install postgresql-client
```

2. Conecte ao banco:

```bash
psql -h localhost -U postgres -d postgres

```

Você será solicitado a digitar a senha: `password`

#### 🪟 No **Windows**

1. Instale o cliente `psql` via [PostgreSQL Installer](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) ou usando o **chocolatey**:

```powershell
choco install postgresql
```

2. Adicione o `psql` ao seu `PATH`, ou use o terminal do próprio instalador (`SQL Shell` ou `pgAdmin`).

3. Conecte via terminal do Windows (CMD ou PowerShell):

```powershell
psql -h localhost -U postgres -d postgres
```

Digite a senha `password` quando solicitado.

---

🧠 Explicação dos parâmetros:
-h localhost: o serviço está rodando localmente (via Docker)

-U postgres: usuário padrão criado pelo container

-d postgres: banco de dados padrão criado junto com o usuário

### 🧹 Parar e remover o container

```bash
docker compose down
```

Se quiser remover o volume (dados):

```bash
docker compose down -v
```

---

### ✅ Conclusão

Agora você tem um banco PostgreSQL rodando localmente com Docker e sabe como se conectar via `psql`, tanto no Linux quanto no Windows.

> Em breve, será possível configurar isso com variáveis de ambiente via `.env.development`.

---

