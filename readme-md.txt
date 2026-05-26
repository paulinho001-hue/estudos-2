# 🧠 Hub de Estudos

Plataforma de estudos com IA integrada — flashcards, resumos, mapas mentais, pomodoro, controle de provas e trabalhos.

## ✨ Funcionalidades

- **Aprender** — Flashcards, Resumo, Mapa Mental, Explicação Simples, Identificar Erros, Passo a Passo
- **Provas** — Cadastro, notas, plano de revisão com IA
- **Trabalhos** — Progresso, prazos, estrutura gerada por IA
- **Materiais** — Upload de PDF + chat com o material
- **Pomodoro** — Timer com estatísticas por matéria
- **Desempenho** — Gráfico de evolução de notas
- **Config IAs** — Gerencie múltiplas APIs gratuitas com fallback automático

## 🤖 IAs suportadas (gratuitas)

| Provider | Onde pegar a key |
|---|---|
| Groq (Llama 3, Mixtral) | [console.groq.com](https://console.groq.com) |
| Google Gemini Flash | [aistudio.google.com](https://aistudio.google.com) |
| OpenRouter (vários modelos free) | [openrouter.ai](https://openrouter.ai) |
| Mistral AI | [console.mistral.ai](https://console.mistral.ai) |

## 🚀 Rodando localmente

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/hub-estudos.git
cd hub-estudos

# 2. Instale as dependências
npm install

# 3. Inicie o servidor de desenvolvimento
npm run dev
```

Acesse em `http://localhost:5173`

## 📦 Build para produção

```bash
npm run build
```

Os arquivos ficam na pasta `/dist` — suba no GitHub Pages, Vercel ou Netlify.

## ☁️ Deploy grátis na Vercel

```bash
npm i -g vercel
vercel
```

## 📁 Estrutura

```
hub-estudos/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx
    └── App.jsx   ← todo o código do app
```

## 📝 Licença

MIT
