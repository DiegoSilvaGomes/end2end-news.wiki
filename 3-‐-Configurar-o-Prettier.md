## 🎨 Como configurar o Prettier no projeto

**Prettier** é um formatador de código opinativo que ajuda a manter o código limpo e consistente. Esta página mostra como configurá-lo no seu projeto e no Visual Studio Code.

---

### ✅ 1. Instalar o Prettier no projeto

Execute o comando abaixo no terminal, dentro da pasta do seu projeto:

```bash
npm install prettier -D
```

### ✅ 2. Criar o arquivo de configuração

Crie um arquivo chamado `.prettierrc` na raiz do seu projeto com as regras desejadas. Exemplo:

```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

Você também pode usar o formato `.prettierrc.yaml`, `.prettierrc.js` ou adicionar as configurações no `package.json`.

---

### ✅ 3. (Opcional) Criar `.prettierignore`

Crie um arquivo `.prettierignore` para ignorar arquivos ou pastas:

```
.next
node_modules
dist
build
coverage
```

---

### ✅ 4. Usar Prettier no package.json


```json
"scripts": {
    "lint:check": "prettier --check .",
    "lint:fix": "prettier --write ."
  }

```
Agora você pode rodar:

```bash
npm run lint:check
npm run lint:fix
```


### ✅ 5. Configurar Prettier no VS Code

1. Instale a extensão **Prettier - Code formatter** no VS Code.

   * [[Link direto para a extensão](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

2. Abra as configurações do VS Code (`Ctrl + ,`) e adicione no seu `settings.json`:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

> Isso fará o Prettier formatar o código automaticamente ao salvar o arquivo.

---


