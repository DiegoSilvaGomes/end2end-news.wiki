## 🧪 Configurando o Jest no Projeto

Neste guia, vamos instalar o **Jest** como dependência de desenvolvimento e configurar os scripts de testes no `package.json`.

---

### 📦 1️⃣ Instalando o Jest

Use o seguinte comando para instalar o Jest como dependência de desenvolvimento:

```bash
npm install --save-dev jest
```
---

### ⚙️ 2️⃣ Configurando o `package.json`

Abra seu arquivo `package.json` e adicione (ou edite) a seção de **scripts** para incluir os comandos de teste:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch"
  }
}
```

Agora você pode executar:

* `npm test` – roda todos os testes uma vez
* `npm run test:watch` – roda os testes e continua observando por mudanças nos arquivos

---

### 📁 3️⃣ Estrutura de testes

Por padrão, o Jest procura por arquivos de teste que terminem com:

* `.test.js`
* `.spec.js`

Exemplo:

```
src/
├── somar.js
└── somar.test.js
```

---

### ✅ 4️⃣ Rodando os testes

Execute os testes com os comandos:

```bash
npm test
```

ou, para rodar em modo de observação contínua:

```bash
npm run test:watch
```

No modo watch, o Jest irá monitorar seus arquivos e executar os testes automaticamente ao detectar mudanças.

---


