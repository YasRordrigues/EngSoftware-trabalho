# EngSoftware - Arquiteturas de Frontend e Backend

Este repositorio contem tres implementacoes React (MVC, MVP e MVVM) usando um backend local unico com dois modos:
- REST (pull) para atualizacao manual.
- Realtime (push) com SSE para atualizacao automatica.

O foco e demonstrar arquitetura, separacao de responsabilidades e fluxo de dados, com o minimo de complexidade.

## Estrutura do repositorio

```
/EngSoftware-trabalho
|-- /apps
|   |-- /mvc
|   |-- /mvp
|   `-- /mvvm
|-- /backend
|-- /evidencias
|-- /relatorio
|-- .dockerignore
|-- .env.docker.example
|-- .gitignore
|-- docker-compose.yml
|-- README.md
`-- TRACEABILIDADE.md
```

## Backend local (REST + Realtime)

- Base: Express + SSE.
- REST: `GET /todos`, `POST /todos`, `DELETE /todos/:id`.
- Realtime: `GET /todos/events/stream` (Server-Sent Events).
- Variavel: `VITE_API_URL` (padrao `http://localhost:4000`).

### Backend local (estrutura)

```
backend/local/
  src/
    app.js
    server.js
    routes/
      todos.js
    services/
      todoService.js
    store/
      memoryStore.js
    realtime/
      sseHub.js
    middleware/
      errorHandlers.js
  package.json
  Dockerfile
```

## Como executar (dev)

Cada app fica em `apps/<arquitetura>`:

```bash
cd apps/mvc   # ou apps/mvp, apps/mvvm
cp .env.example .env  # VITE_API_URL=http://localhost:4000
npm install
npm run dev
```

Em outra aba, rode o backend local:

```bash
cd backend/local
npm install
npm start
```

## Docker / Docker Compose

Suba backend + tres frontends:

```bash
cp .env.docker.example .env
# VITE_API_URL=http://localhost:4000

docker compose up --build
```

URLs:
- MVC: http://localhost:4173
- MVP: http://localhost:4174
- MVVM: http://localhost:4175

## Estrutura dos apps

Cada app segue a mesma organizacao:

```
src/
  domain/       -> tipos do dominio (Todo)
  api/          -> contrato e gateways REST/Realtime + factory
  ui/           -> componentes visuais
  mvc|mvp|mvvm/  -> logica especifica da arquitetura
  App.tsx       -> composicao da View
  main.tsx      -> bootstrap React
```

## Camada de backend (frontend)

- `api/types.ts`: contrato `TodoGateway` e `BackendMode` (`rest` | `realtime`).
- `api/apiClient.ts`: resolve `VITE_API_URL`.
- `api/restTodoGateway.ts`: chamadas HTTP; estado muda no `list()`.
- `api/realtimeTodoGateway.ts`: usa SSE e chama `list()` ao receber eventos.
- `api/todoGatewayFactory.ts`: seleciona gateway por modo.

## MVC / MVP / MVVM

- MVC: `apps/mvc/src/mvc/*` (Model e Controller separados da View).
- MVP: `apps/mvp/src/mvp/*` (Presenter orquestra Model e View).
- MVVM: `apps/mvvm/src/mvvm/*` (ViewModel como fonte de verdade).

## Comportamento a demonstrar

1. Abrir duas abas do mesmo app.
2. Modo REST em ambas: criar tarefa na aba A e ver que a aba B nao atualiza sem `Atualizar`.
3. Modo Realtime em ambas: criar/excluir na aba A e ver a aba B atualizar automaticamente.

## Evidencias e entrega

- `evidencias/checklist-prints.md`
- `evidencias/roteiro-video.md`
- `relatorio/relatorio.md`
- `TRACEABILIDADE.md`
