---
paths:
  - "src/routes/**/*.ts"
  - "src/schemas/**/*.ts"
  - "src/app.ts"
---

# Rotas e schemas

Referência de implementação: `src/routes/workout-plan.ts`.

## Rotas

- Cada módulo exporta um `FastifyPluginAsyncZod`, registrado com prefixo em `src/app.ts`. Siga REST nas URLs.
- A rota só valida, autentica, chama o use case e mapeia erros. Regra de negócio fica no use case.
- Rota protegida: `auth.api.getSession({ headers: fromNodeHeaders(request.headers) })`. Sem sessão, responda 401 com `{ error: "Unauthorized", code: "UNAUTHORIZED" }`.
- O `userId` vem sempre da sessão, nunca do body, dos params ou da query.
- Todo schema de rota tem `operationId`, `tags`, `summary` e `response` com todos os status possíveis. Erros usam `ErrorSchema`.
- Envolva o handler em `try/catch`, registre com `app.log.error(error)` e mapeie cada erro customizado para seu status. O restante vira 500 com `INTERNAL_SERVER_ERROR`.

## Schemas

- Schemas de body, query e resposta ficam em `src/schemas/index.ts`. Params simples podem ficar na própria rota.
- Use os validadores do Zod 4: `z.uuid()`, `z.url()`, `z.iso.date()`, `z.iso.datetime()`. Não use as formas antigas, como `z.string().uuid()`.
- Dia da semana é `z.enum(WeekDay)`, importado de `generated/prisma/enums.js`, nunca `z.string()`.
- A resposta é validada pelo schema: campo novo no `OutputDto` precisa entrar também no schema.
