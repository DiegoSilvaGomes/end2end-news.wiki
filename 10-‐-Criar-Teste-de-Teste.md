## 🧪 Exemplo Educacional de Teste com Jest – Calculadora

Este exemplo demonstra como criar e testar uma função de calculadora com **Jest**, de forma simples e didática.

---

### 🧠 O que será testado?

Vamos criar uma função de **soma**, e escrever testes que garantam que ela funciona corretamente em diferentes situações.

---

### 📁 Estrutura dos arquivos

```
/calculadora/
├── soma.js
└── soma.test.js
```

---

### 🔧 1️⃣ Implementação: `soma.js`

```js
function soma(a, b) {
  return a + b;
}

module.exports = soma;
```

---

### 🧪 2️⃣ Teste com Jest: `soma.test.js`

```js
const soma = require('./soma');

describe('Função soma()', () => {
  test('soma de 1 + 2 deve ser 3', () => {
    expect(soma(1, 2)).toBe(3);
  });

  test('soma de números negativos (-1 + -2)', () => {
    expect(soma(-1, -2)).toBe(-3);
  });

  test('soma de número com zero', () => {
    expect(soma(0, 5)).toBe(5);
  });

  test('soma de decimais', () => {
    expect(soma(2.5, 1.2)).toBeCloseTo(3.7);
  });
});
```

---

### ▶️ 3️⃣ Rodando os testes

Com o Jest já instalado e o script configurado no `package.json`:

```bash
npm test
```

Você verá uma saída como:

```
PASS  ./soma.test.js
✓ soma de 1 + 2 deve ser 3
✓ soma de números negativos (-1 + -2)
✓ soma de número com zero
✓ soma de decimais
```

---

### 🎯 O que esse exemplo ensina?

* Como estruturar um teste básico com Jest
* Como usar `expect().toBe()` e `expect().toBeCloseTo()` para verificar valores
* A importância de testar casos simples, extremos e decimais

---
