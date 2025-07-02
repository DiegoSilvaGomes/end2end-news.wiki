## 🐳 Docker: O que é e como funciona

### 📦 O que é o Docker?

**Docker** é uma plataforma de código aberto que permite empacotar, distribuir e executar aplicações em **containers**.

Um **container** é uma unidade leve e portátil que contém tudo o que uma aplicação precisa para rodar: código, bibliotecas, dependências, ambiente e configurações.

> 🧠 Pense nos containers como “máquinas virtuais super leves” e rápidas, que compartilham o kernel do sistema operacional.

---

### 🔍 Por que usar Docker?

* ✅ **Ambiente padronizado**: “Funciona na minha máquina” não é mais um problema.
* ✅ **Portabilidade**: O container roda da mesma forma em qualquer lugar (local, cloud, CI/CD).
* ✅ **Isolamento**: Cada container roda de forma isolada, sem conflitos de dependência.
* ✅ **Rapidez**: Inicialização muito mais rápida que máquinas virtuais.
* ✅ **Fácil versionamento**: Com `Dockerfile`, você define exatamente como o ambiente é construído.

---

### 🏗️ Como o Docker funciona?

O Docker funciona com três principais conceitos:

#### 1. **Imagem (Image)**

* Um **snapshot imutável** do sistema de arquivos e dependências.
* Criada a partir de um **Dockerfile**.
* Pode ser versionada e reutilizada.

#### 2. **Container**

* Uma **instância executável** de uma imagem.
* Você pode iniciar, parar, destruir e recriar containers à vontade.

#### 3. **Dockerfile**

* Um arquivo que define os passos para construir uma imagem.
* Exemplo:

  ```Dockerfile
  FROM node:18
  WORKDIR /app
  COPY package*.json ./
  RUN npm install
  COPY . .
  CMD ["npm", "start"]
  ```

---

### 🚀 Ciclo de uso básico

```bash
# 1. Criar a imagem a partir do Dockerfile
docker build -t minha-app .

# 2. Rodar um container a partir da imagem
docker run -p 3000:3000 minha-app

# 3. Parar o container
docker stop <container_id>
```

---

### 🧱 Docker Compose (opcional)

Quando o projeto precisa de múltiplos containers (ex: app + banco de dados), usamos o **Docker Compose**.

**Exemplo de `docker-compose.yml`:**

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: app_db
```

---

### 🔐 Segurança e limites

* Containers **não são VMs**: compartilham o kernel com o host.
* Ainda assim, oferecem **bom isolamento** e controle de permissões.
* É possível usar limites de CPU, memória, e redes privadas entre containers.

---

### 📌 Conclusão

O Docker é uma ferramenta essencial para modernizar o desenvolvimento e deploy de aplicações:

* Simplifica o setup para novos devs.
* Facilita testes, CI/CD e deploy.
* Reduz problemas de compatibilidade entre ambientes.

