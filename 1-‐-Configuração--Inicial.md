Welcome to the end2end-news wiki!

# 🚀 Criando o Projeto do Zero (Node 18 + NVM + Next.js 13 + React 18)

## 📦 Pré-requisitos

- [Git](https://git-scm.com/)
- [NVM](https://github.com/nvm-sh/nvm) instalado
-- Se for Windows tem que instalar o nvm-windows: https://github.com/coreybutler/nvm-windows/releases e baixar o arquivo nvm-setup.exe
- Editor de código (ex: VSCode)

---

## 🔧 Passo a Passo

### 1. Crie a pasta do projeto

```bash
mkdir nome-do-projeto
cd nome-do-projeto
```

### 2. Configure o Node 18 com NVM

```bash
nvm install 18
nvm use 18
echo "18" > .nvmrc
```

### 3. Inicie o projeto com `npm init`

```bash
npm init -y
```

### 4. Instale as dependências

```bash
npm install next@13.1.6 react@18.2.0 react-dom@18.2.0
```

### 5. Estrutura inicial dos scripts no `package.json`

Edite o `package.json` para incluir os scripts:

```json
"scripts": {
  "dev": "next dev",
  "build": "next build",
  "start": "next start"
}
```

### 6. Crie a estrutura de pastas/pages

```bash
mkdir pages
echo "export default function Home() { return <h1>Hello World</h1> }" > pages/index.js
```

### 7. Rode o servidor de desenvolvimento

```bash
npm run dev
```

> Acesse em: [http://localhost:3000](http://localhost:3000)

---

## 📝 Resultado esperado

Seu `package.json` deve conter algo como:

```json
{
  "name": "nome-do-projeto",
  "version": "1.0.0",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "^13.1.6",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  }
}
```

# 🔁 Rodando um Projeto Existente (Com NVM e Node 18)

## 📦 Pré-requisitos

- [Git](https://git-scm.com/)
- [NVM](https://github.com/nvm-sh/nvm)
-- Se for Windows tem que instalar o nvm-windows: https://github.com/coreybutler/nvm-windows/releases e baixar o arquivo nvm-setup.exe
- Editor de código (ex: VSCode)

---

## 🔧 Passo a Passo

### 1. Clone o repositório

```bash
git clone https://github.com/usuario/nome-do-projeto.git
cd nome-do-projeto
```

### 2. Use o Node 18 com NVM

Se houver um `.nvmrc`, apenas rode:

```bash
nvm install
nvm use
```

Se não houver:

```bash
nvm install 18
nvm use 18
echo "18" > .nvmrc
```

### 3. Instale as dependências

```bash
npm install
```

---

## 🏃‍♂️ Rodando o Projeto

### Modo desenvolvimento:

```bash
npm run dev
```

### Modo produção:

```bash
npm run build
npm start
```

> A aplicação estará disponível em: [http://localhost:3000](http://localhost:3000)

---

## 📄 Exemplo de `dependencies` esperadas

```json
"dependencies": {
  "next": "^13.1.6",
  "react": "^18.2.0",
  "react-dom": "^18.2.0"
}
```

---

## ✅ Checklist rápido

- [ ] Node 18 ativado com NVM
- [ ] `npm install` executado
- [ ] Projeto iniciado com `npm run dev`
