# 📋 Plano do projeto: SK-Um-por-Um-22-12-J

_Gerado em 22/12/2026, 22:52:11 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 40 |
| Linhas | 1.258 |
| Telas/páginas | 2 |
| Rotas do backend | 0 |
| Chamadas do app | 3 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 0 |

**Linguagens:** JavaScript (16), Imagem (15), HTML (2), Imagem SVG (2), CSS (1), Markdown (1), Ícone (1), Outros (1), JSON (1)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 3 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 📝 Criar um README.md explicando como rodar
3. 🚫 Criar .gitignore (não mandar node_modules ao GitHub)

## 🚀 Por onde começa
- `index.html`

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `hub.html` | hub.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
_Nenhum encontrado._

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| GET | `/proxy/ia` | js/40-ia.js |
| GET | `/pc/verificar` | js/70-terminal.js |
| POST | `/pc/preparar-exe` | js/70-terminal.js |

## 🔌 O que falta no backend
✅ Tudo que o app chama tem rota no projeto (ou o app não usa servidor).

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
_Nenhuma._

## 🤖 IA usada
- api.groq.com
- generativelanguage.googleapis.com
- openrouter.ai
- api.anthropic.com
- api.openai.com

## 🌐 Serviços de fora que ele acessa
- api.anthropic.com
- api.deepseek.com
- api.github.com
- api.groq.com
- api.openai.com
- cdn.jsdelivr.net
- cdn.tailwindcss.com
- esm.sh
- generativelanguage.googleapis.com
- github.com
- openapi.monica.im
- openrouter.ai
- raw.github.com
- raw.githubusercontent.com
- stuartk.com
- stuk.github.io

## 🧹 Arquivos com coisa da Replit
- js/10-projeto.js
- js/40-ia.js
- service-worker.js

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Não tem backend: o site sozinho basta (Netlify ou GitHub Pages).
3. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
4. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 css/
│  └─ app.css
├─ 📁 docs/
│  └─ LEIA-ME.md
├─ 📁 icons/
│  ├─ apple-touch-icon.png
│  ├─ icon-128.png
│  ├─ icon-144.png
│  ├─ icon-152.png
│  ├─ icon-16.png
│  ├─ icon-180.png
│  ├─ icon-192.png
│  ├─ icon-32.png
│  ├─ icon-384.png
│  ├─ icon-48.png
│  ├─ icon-512.png
│  ├─ icon-72.png
│  ├─ icon-96.png
│  ├─ icon.svg
│  ├─ maskable-192.png
│  ├─ maskable-512.png
│  └─ maskable.svg
├─ 📁 js/
│  ├─ 📁 lib/
│  │  └─ jszip.min.js
│  ├─ 00-base.js
│  ├─ 10-projeto.js
│  ├─ 20-mapa.js
│  ├─ 30-fatiar.js
│  ├─ 40-ia.js
│  ├─ 41-voz-kit.js
│  ├─ 45-rascunho.js
│  ├─ 46-molde.js
│  ├─ 47-nuvem.js
│  ├─ 50-converter.js
│  ├─ 55-previa-viva.js
│  ├─ 60-previa.js
│  ├─ 70-terminal.js
│  └─ 99-app.js
├─ favicon.ico
├─ hub.html
├─ hub.webmanifest
├─ index.html
├─ manifest.json
└─ service-worker.js
```
