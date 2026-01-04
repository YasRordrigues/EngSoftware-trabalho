# Traceabilidade dos Requisitos

Este documento mapeia cada item do enunciado aos arquivos que comprovam sua implementação.

| Requisito (PDF) | Evidência prática | Localização |
| --- | --- | --- |
| CRUD mínimo (listar / criar / excluir) | Gateways com `list`, `create`, `remove` e UI chamando-os | `apps/*/src/api/restTodoGateway.ts`, `apps/*/src/api/realtimeTodoGateway.ts`, `apps/*/src/App.tsx` |
| Três arquiteturas (MVC / MVP / MVVM) | Pastas e componentes específicos de cada padrão | `apps/mvc/src/mvc/*`, `apps/mvp/src/mvp/*`, `apps/mvvm/src/mvvm/*` |
| Um backend, dois modos (REST pull / Realtime push) | `BackendMode`, factory e gateways REST/Realtime (com subscribe opcional) | `apps/*/src/api/types.ts`, `apps/*/src/api/todoGatewayFactory.ts`, `apps/*/src/api/restTodoGateway.ts`, `apps/*/src/api/realtimeTodoGateway.ts` |
| Sem Redux/MobX/Zustand/RxJS | Dependências enxutas só com React, backend local e Vite | `apps/*/package.json` |
| Empacotamento com Docker e Compose | Imagens individuais para MVC/MVP/MVVM e orquestração compartilhando o mesmo backend | `apps/*/Dockerfile`, `docker-compose.yml`, `.env.docker.example`, `.dockerignore`, `README.md` |
| Demonstração em duas instâncias | Passo a passo de gravação e checklist de capturas | `README.md` ("Roteiro de demonstração"), `evidencias/roteiro-video.md`, `evidencias/checklist-prints.md` |
| Evidências e relatório | Template e instruções para o relatório curto | `relatorio/relatorio.md` |
| Backend local (REST + Realtime) | Esquema, RLS habilitada e políticas públicas | `backend/local/server.js` |

## Como ler as provas

- **Arquiteturas**: cada pasta `apps/<padrao>` tem Model/Controller, Model/Presenter ou Repository/ViewModel explícitos, mantendo Clean Code (nomes claros, responsabilidades separadas) e SOLID (separação de interfaces via `TodoGateway`, `TodoView`).
- **Dois modos**: o `BackendMode` ativa REST (requisição manual) ou Realtime (subscribe com cleanup) sem duplicar código, evidenciando o comportamento pedido para o vídeo.
- **Sem libs de estado**: os `package.json` mostram ausência de Redux/MobX/Zustand/RxJS, provando aderência ao PDF.
- **Roteiro**: README e pasta `evidencias/` descrevem exatamente os passos para capturar as duas instâncias, reforçando o comportamento REST vs. Realtime.

