---
paths:
  - "**/*.ts"
---

# TypeScript

- Nunca use `any`.
- Prefira named exports, `interface` a `type` e arrow functions a `function`.
- Prefira early returns a ifs aninhados e `map`/`filter`/`reduce` a loops.
- Função com mais de 2 parâmetros recebe um objeto. Nomes de funções são verbos.
- Arquivos em kebab-case, exceto use cases, que usam PascalCase.
- Imports internos terminam em `.js`. Em código novo, prefira o alias `@/`. Em arquivo existente, siga o estilo que ele já usa.
- Datas: use `dayjs`, com o plugin `utc` (`dayjs/plugin/utc.js`) para cálculos por dia.
- Variáveis de ambiente: leia de `@/env/index.js`, nunca de `process.env`. Variável nova entra no schema de `src/env/index.ts` e no `.env.example`.
