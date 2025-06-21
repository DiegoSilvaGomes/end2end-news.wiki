## 🏗️ Arquitetura MVC – O que é, como funciona e por que usamos

No desenvolvimento deste projeto, optamos por utilizar a **arquitetura MVC (Model-View-Controller)**, uma abordagem amplamente usada por sua clareza, separação de responsabilidades e escalabilidade.

---

### 📌 O que é MVC?

**MVC** é um padrão de arquitetura de software que separa uma aplicação em três camadas principais:

* **Model (Modelo)**: responsável pela lógica de dados
* **View (Visualização)**: responsável pela interface e exibição para o usuário
* **Controller (Controlador)**: responsável por receber as ações do usuário, processá-las e coordenar a comunicação entre Model e View

---

### 🧱 Estrutura do MVC

```plaintext
Usuário
  ↓
[ View ] ⇄ [ Controller ] ⇄ [ Model ]
```

---

### 🔍 Explicando cada camada

#### 🧠 Model (Modelo)

* Representa a **estrutura dos dados** e **lógica de negócio**
* Pode incluir interações com banco de dados, validações, regras de negócio
* Não sabe nada sobre a interface (View)

📌 Exemplo:

```js
class Usuario {
  constructor(nome, email) { ... }
  salvar() { ... }
  buscarPorId(id) { ... }
}
```

---

#### 🖼️ View (Visualização)

* Responsável por **exibir informações ao usuário**
* Não possui lógica de negócio nem acesso direto aos dados
* Pode ser HTML, JSX, componentes React, templates etc.

📌 Exemplo:

```html
<h1>Bem-vindo, {{ usuario.nome }}!</h1>
```

---

#### 🕹️ Controller (Controlador)

* Atua como intermediário entre **View** e **Model**
* Recebe as **requisições do usuário**, processa, e devolve respostas adequadas
* Chama os métodos do Model e seleciona qual View será renderizada

📌 Exemplo:

```js
function mostrarUsuario(req, res) {
  const usuario = Usuario.buscarPorId(req.params.id);
  res.render('perfil', { usuario });
}
```

---

### 🧭 Como o fluxo funciona na prática?

1. O usuário interage com a **View** (ex: envia um formulário)
2. A **View** envia a requisição para o **Controller**
3. O **Controller** processa a entrada e aciona o **Model**
4. O **Model** busca/processa os dados e envia de volta ao **Controller**
5. O **Controller** renderiza uma nova **View** com os dados atualizados

---

### ✅ Por que escolhemos MVC neste projeto?

* **Organização clara** do código por responsabilidade
* **Fácil de escalar e manter**
* Permite **testes mais simples e isolados**
* É um padrão conhecido e bem documentado

---

### 🧪 Benefícios na prática

* Alterações na interface (View) não afetam regras de negócio (Model)
* Permite reuso de lógica com diferentes interfaces (web, mobile, API)
* Mais fácil de trabalhar em equipe (cada membro pode atuar em uma camada)

---

