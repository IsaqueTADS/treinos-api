---
paths:
  - "prisma/**"
  - "prisma.config.ts"
  - "src/lib/db.ts"
---

# Prisma

- Mudança de schema: edite `prisma/schema.prisma`, crie a migration com `pnpm db:migrate --name <nome_descritivo>` e rode `pnpm db:generate`.
- Nunca edite uma migration já commitada; crie outra.
- `pnpm db:push:reset` e `prisma migrate reset` apagam o banco. Só rode com pedido explícito do usuário.
- `Session`, `Account` e `Verification` pertencem ao Better-Auth. Não mude os campos sem conferir a documentação dele.
- Nos models de treino, datas usam `@db.Timestamptz()` e relações com o pai usam `onDelete: Cascade`.
- As unidades ficam no nome do campo: `weightInGrams`, `heightInCentimeters`, `restTimeInSeconds`.
