# Sorteio de Times 🏐

Aplicativo web para sortear times de 4 jogadores, registrar vitórias e eliminar derrotados automaticamente.

## 🔧 Funcionalidades
- Adição de jogadores
- Sorteio automático de times
- Registro do time vencedor
- Eliminação automática dos perdedores
- Redistribuição dos vencedores em novos times
- Inserção de reservas automaticamente

## 🚀 Tecnologias
- React
- Tailwind CSS
- Vite (recomendado)

## 📦 Instalação

```bash
npm create vite@latest sorteio-times --template react
cd sorteio-times
npm install
```

### Instale o Tailwind CSS
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### Configure `tailwind.config.js`
```js
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: { extend: {} },
  plugins: [],
}
```

### Edite `src/index.css`
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### Coloque os arquivos:
- `App.jsx` com o código do app
- `main.jsx`, `index.html`, `index.css` conforme este projeto

### Inicie o servidor de desenvolvimento
```bash
npm run dev
```

## 🌐 Deploy no GitHub Pages

1. Instale:
```bash
npm install gh-pages --save-dev
```

2. Altere `vite.config.js`:
```js
export default defineConfig({
  base: '/nome-do-repositorio/',
  plugins: [react()]
})
```

3. Adicione ao `package.json`:
```json
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

4. Execute:
```bash
npm run deploy
```

---

Feito com 💙 para jogos entre amigos!
