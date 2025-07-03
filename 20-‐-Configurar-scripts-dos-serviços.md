# 🛠️ Scripts de Serviços no `package.json`

## 📋 Visão Geral

Este projeto utiliza scripts no `package.json` para facilitar o gerenciamento dos serviços Docker e a execução da aplicação em ambiente de desenvolvimento.

Esses scripts centralizam os comandos em um único lugar, tornando o fluxo de trabalho mais simples e padronizado para todos os desenvolvedores do time.

---

## ⚙️ Scripts Definidos

```json
"scripts": {
  "dev": "npm run services:up && next dev",
  "services:up": "docker compose -f infra/compose.yaml up -d",
  "services:stop": "docker compose -f infra/compose.yaml stop",
  "services:down": "docker compose -f infra/compose.yaml down"
}
```

---

## 🧩 Explicação de Cada Script

### ▶️ `npm run dev`

Este é o principal comando de desenvolvimento. Ele:

1. Sobe os serviços Docker definidos em `infra/compose.yaml`
2. Inicia o servidor de desenvolvimento do Next.js

```bash
npm run dev
```

---

### 🐳 `npm run services:up`

Sobe os serviços Docker em segundo plano (`-d`) usando o `compose.yaml` localizado na pasta `infra`.

```bash
docker compose -f infra/compose.yaml up -d
```

Este comando é útil caso você deseje subir apenas os serviços (por exemplo, banco de dados) sem iniciar a aplicação.

---

### ⏹️ `npm run services:stop`

Pausa (mas não remove) os containers dos serviços definidos no arquivo `compose.yaml`.

```bash
docker compose -f infra/compose.yaml stop
```

Isso mantém os volumes e dados intactos, permitindo retomar a execução posteriormente.

---

### 🧹 `npm run services:down`

Para e **remove** os containers, redes e volumes (se definidos como temporários) dos serviços Docker.

```bash
docker compose -f infra/compose.yaml down
```

Use este comando para "limpar" os serviços completamente ao encerrar ou reiniciar o ambiente.

---

## ✅ Benefícios de Usar Scripts

* 📦 Padronização entre ambientes de desenvolvimento
* 🧠 Menor necessidade de lembrar comandos complexos do Docker
* ⚡ Rapidez na configuração do ambiente local
* 🛡️ Menos erros manuais ao subir serviços externos

---

## 📌 Observação

Certifique-se de que o arquivo `infra/compose.yaml` esteja corretamente configurado com os serviços necessários (ex: banco de dados PostgreSQL) para que os comandos funcionem corretamente.

---

## ✅ Conclusão

Adicionar esses scripts ao `package.json` melhora significativamente a produtividade e a organização do time. Com um único comando, você prepara todo o ambiente para desenvolvimento com serviços externos e servidor Next.js funcionando em sincronia.

