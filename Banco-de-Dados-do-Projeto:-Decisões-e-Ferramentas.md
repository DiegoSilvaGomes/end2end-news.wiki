## 🗄️ Banco de Dados do Projeto: Decisões e Ferramentas

### 🚀 Banco de Dados escolhido: **PostgreSQL**

O projeto utiliza o **PostgreSQL** como banco de dados relacional.
Principais motivos para essa escolha:

* **Robustez e maturidade**: PostgreSQL é amplamente utilizado em aplicações de missão crítica.
* **Suporte a recursos avançados**: transações ACID, JSONB, índices poderosos, funções customizadas.
* **Open Source e amplamente suportado**: grande comunidade e compatibilidade com diversas plataformas.

---

### 🔗 Conexão e queries: **pg**

Para conectar o Node.js ao banco de dados usamos o pacote **pg** (node-postgres).

#### Por que o `pg`?

* É o cliente oficial e mais popular para Node.js + Postgres.
* Simples e flexível: permite escrever queries SQL diretamente.
* Permite uso de **pool de conexões** para melhorar o desempenho.
* Fácil integração com outras ferramentas do ecossistema Node.

#### Exemplo básico de uso:

```js
import { Pool } from 'pg';

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

export async function query(text, params) {
  const res = await pool.query(text, params);
  return res;
}
```

---

### ⚙️ Migrations: **node-pg-migrate**

Para gerenciar as mudanças no esquema do banco de dados, usamos **node-pg-migrate**.

#### Por que o `node-pg-migrate`?

* Permite versionar o esquema do banco via arquivos de migration.
* Facilita o controle de versões em ambientes diferentes (dev, staging, prod).
* Suporte a migrações reversíveis (up e down).
* Compatível com CI/CD.

#### Estrutura típica:

```
/migrations
  001-create-users-table.js
  002-add-index-to-users.js
```

#### Exemplo de migration:

```js
exports.shorthands = undefined;

exports.up = (pgm) => {
  pgm.createTable('users', {
    id: 'id',
    name: { type: 'varchar(100)', notNull: true },
    email: { type: 'varchar(100)', notNull: true, unique: true },
    created_at: { type: 'timestamp', default: pgm.func('current_timestamp') }
  });
};

exports.down = (pgm) => {
  pgm.dropTable('users');
};
```

#### Rodando migrations:

```bash
npx node-pg-migrate up
npx node-pg-migrate down
```

---

### 📌 Boas práticas adotadas

✅ Migrations sempre revisadas no code review.
✅ Proibido alterar migrations já aplicadas; novas alterações devem ser feitas em novas migrations.
✅ Todas as queries SQL mantidas simples e explícitas (evitar ORM pesado).
✅ Variáveis de ambiente centralizam as configurações (ex: `DATABASE_URL`).

---

### 🌱 Conclusão

O stack escolhido (PostgreSQL + pg + node-pg-migrate) oferece:

* Controle total sobre o banco e suas estruturas.
* Simplicidade e clareza no acesso ao banco.
* Facilidade para evoluir o esquema ao longo do ciclo de vida do projeto.

---

Se quiser, posso gerar um arquivo `wiki.md` formatado, ou preparar comandos de setup para novos desenvolvedores. Deseja isso? 🚀
