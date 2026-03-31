# QA Telecom Monitor — Guia de Setup

## Estrutura do projeto

```
projeto/
├── backend/
│   ├── server.js          ← Servidor Node.js (API key fica aqui)
│   ├── package.json
│   ├── .env               ← CRIAR MANUALMENTE (não commitar)
│   └── .env.example       ← Template do .env
├── frontend/
│   ├── src/
│   │   └── App.jsx        ← Interface React
│   ├── .env               ← CRIAR MANUALMENTE (não commitar)
│   └── .env.example       ← Template do .env
└── .gitignore
```

---

## 1. Configurar o Back-end

```bash
cd backend
npm install
```

Crie o arquivo `.env` copiando o exemplo:
```bash
cp .env.example .env
```

Edite o `.env` e coloque sua chave do OpenRouter:
```
OPENROUTER_API_KEY=sk-or-SUA_CHAVE_AQUI
ALLOWED_ORIGINS=http://localhost:5173
PORT=3001
```

Obtenha sua chave em: https://openrouter.ai/keys

Inicie o servidor:
```bash
node server.js
# ou em desenvolvimento:
node --watch server.js
```

---

## 2. Configurar o Front-end

```bash
cd frontend
npm install   # (se ainda não instalado no projeto Vite/React)
```

Crie o `.env`:
```bash
cp .env.example .env
```

O conteúdo padrão já aponta para localhost:3001, que é o back-end local.

Inicie o front-end:
```bash
npm run dev
```

---

## 3. Em Produção

**Back-end:**
- Hospede em Railway, Render, Fly.io, VPS, etc.
- Configure as variáveis de ambiente no painel do servidor
- NUNCA suba o arquivo `.env` para o repositório

**Front-end:**
- Altere `VITE_API_URL` no `.env` para a URL do seu servidor de produção
- Ex: `VITE_API_URL=https://api.seudominio.com.br`
- Altere `ALLOWED_ORIGINS` no back-end para o domínio do front-end de produção

---

## 4. Modelo de IA utilizado

**`google/gemini-2.0-flash-001`** via OpenRouter

Motivo da escolha:
- Melhor custo-benefício para tarefas estruturadas em PT-BR
- Segue formato JSON rigorosamente
- Contexto longo (suporta transcrições grandes)
- Resposta rápida (~2-4s)

Para trocar de modelo, edite a linha no `server.js`:
```js
model: "google/gemini-2.0-flash-001"
```

Alternativa premium (mais precisa, mais cara):
```js
model: "anthropic/claude-sonnet-4-5"
```

---

## 5. Segurança implementada

| Proteção | Onde | Como |
|---|---|---|
| API Key protegida | Back-end | Variável de ambiente, nunca vai ao browser |
| CORS restrito | Back-end | Só aceita requisições do seu domínio |
| Rate limiting | Back-end | 30 req / 15 min por IP |
| Sanitização de input | Back-end | Remove HTML, limita tamanho |
| Validação de campos | Back-end + Front | Campos obrigatórios e tipos verificados |
| Limite de caracteres | Front-end | Textarea limitada a 8.000 chars |
| Revogação de object URLs | Front-end | Evita vazamento de memória com áudios |
| .gitignore | Raiz | Protege .env de ser commitado |

---

## ATENÇÃO — Senha Iconnect

A senha `@S1r1USsupervisor` foi exposta em uma conversa não segura.
**Troque essa senha imediatamente** no painel do Iconnect antes de subir o projeto.
