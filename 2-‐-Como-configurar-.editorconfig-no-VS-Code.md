## 🛠️ Como configurar `.editorconfig` no VS Code

O arquivo `.editorconfig` ajuda a manter estilos de formatação consistentes entre diferentes editores e IDEs. No VS Code, o suporte ao `.editorconfig` é nativo, com possibilidade de ajustes adicionais.

---

### ✅ 1. Criar o arquivo `.editorconfig`

Crie um arquivo chamado `.editorconfig` na raiz do seu projeto, com o conteúdo abaixo como exemplo:

```ini
root = true

[*]
ident_style = space
ident_size = 2
```

> 💡 Esse exemplo define configurações para todos os arquivos (`[*]`).

---

### ✅ 2. Instalar extensão

O VS Code já possui **suporte nativo** ao `.editorconfig`, mas para garantir que todas as configurações sejam respeitadas corretamente, você pode instalar a extensão oficial:

1. Abra a **Visual Studio Code Extension Marketplace** (atalho: `Ctrl + Shift + X`).
2. Procure por **EditorConfig for VS Code**.
3. Clique em **Install**.

Ou use este link direto: [[EditorConfig for VS Code (Marketplace)](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

---

### ✅ 3. Reiniciar o VS Code (se necessário)

Depois de instalar a extensão (caso use), reinicie o VS Code para garantir que o `.editorconfig` será aplicado corretamente.

---

### ✅ 4. Testar se está funcionando

1. Edite um arquivo qualquer (por exemplo, `.js`, `.ts` ou `.html`).
2. Verifique se:

   * O tamanho da indentação está de acordo.
   * Espaços em branco no final das linhas são removidos automaticamente.
   * Uma nova linha é adicionada ao final do arquivo ao salvar.

---

### ✅ 5. Dicas úteis

* Combine o `.editorconfig` com Prettier ou ESLint para um setup de formatação ainda mais consistente.
---

