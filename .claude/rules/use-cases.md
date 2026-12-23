---
paths:
  - "src/use-cases/**/*.ts"
  - "src/errors/**/*.ts"
---

# Use cases

Referência de implementação: `src/use-cases/UpdateWorkoutSession.ts`.

- Um arquivo por use case em `src/use-cases/`, com uma classe de nome iniciado por verbo e um método `execute(dto: InputDto): Promise<OutputDto>`.
- `InputDto` e `OutputDto` são interfaces no mesmo arquivo. Mapeie o resultado para o `OutputDto`; nunca devolva o model do Prisma.
- Chame o `prisma` diretamente, sem repository.
- Não use `try/catch`: quem trata erros é a rota. Para falhar, lance um erro de `src/errors/index.ts`, criando um novo se preciso. Erro novo também precisa ser mapeado nas rotas.
- **Toda leitura ou escrita de dados de usuário é limitada ao `dto.userId`**, inclusive em buscas auxiliares. Recurso de outro usuário gera `NotFoundError`, para não revelar que ele existe.
- Escritas que dependem umas das outras vão em `prisma.$transaction`, usando o `tx` lá dentro.
- Campo opcional: converta o `null` do banco em `undefined` no `OutputDto`.
