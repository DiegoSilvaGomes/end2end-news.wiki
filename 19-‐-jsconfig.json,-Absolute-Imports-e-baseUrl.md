# 📘 `jsconfig.json`, Absolute Imports e `baseUrl`

## 🧾 O Que é o `jsconfig.json`?

O `jsconfig.json` é um arquivo de configuração usado em projetos JavaScript para informar ao **Visual Studio Code** (e a ferramentas como o TypeScript, mesmo em JS puro) como interpretar os caminhos e estrutura do projeto.

Ele é especialmente útil para habilitar **imports absolutos** e melhorar a **inteligência de código**, como auto-importações, autocomplete e navegação com Ctrl+Click.

---

## 🎯 Para Que Serve?

Sem `jsconfig.json`, os imports em JavaScript/Next.js costumam ser relativos, como:

```js
import Header from '../../../components/Header';
```

Com `jsconfig.json`, é possível configurar **imports absolutos**, tornando o código mais limpo e fácil de manter:

```js
import Header from 'components/Header';
```

---

## 📁 Estrutura Básica do `jsconfig.json`

```json
{
  "compilerOptions": {
    "baseUrl": "."
  },
  "include": ["next-env.d.ts", "**/*.js"],
  "exclude": ["node_modules"]
}
```

### 🔍 Explicando as principais opções:

* `"baseUrl": "."`
  Define o diretório base para os imports. O ponto `"."` significa a raiz do projeto.

* `"include"`
  Define quais arquivos/pastas devem ser considerados pelo VS Code e outras ferramentas.

* `"exclude"`
  Ignora pastas como `node_modules` para melhorar o desempenho e evitar conflitos.

---

## 📦 Como Usar Absolute Imports no Next.js

1. Crie o arquivo `jsconfig.json` na raiz do projeto.

2. Use a seguinte configuração:

```json
{
  "compilerOptions": {
    "baseUrl": "."
  }
}
```

3. Agora, é possível importar arquivos diretamente da raiz do projeto:

```js
// Antes:
import Button from '../../components/ui/Button';

// Depois:
import Button from 'components/ui/Button';
```

---

## 💡 Vantagens dos Absolute Imports

✅ Código mais limpo e legível
✅ Facilidade na refatoração
✅ Menor chance de erro com caminhos relativos
✅ Melhora a produtividade no VS Code com auto-importações
✅ Recomendado para projetos em Next.js e aplicações de médio/grande porte

---

## 🛠️ Dica: Combine com Pastas Padrão

Exemplo de estrutura comum com `baseUrl: "."`:

```
/components
/pages
/styles
/utils
/public
```

Você pode importar qualquer arquivo com caminho direto a partir da raiz do projeto.

---

## ✅ Conclusão

O `jsconfig.json` é uma ferramenta simples mas poderosa para tornar seu projeto JavaScript mais organizado e produtivo. Usá-lo para configurar **absolute imports** com `baseUrl` melhora tanto o desenvolvimento quanto a manutenção do código.


