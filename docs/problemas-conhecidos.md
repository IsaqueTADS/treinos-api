# Problemas conhecidos

Problemas encontrados na análise do código em 23/12/2026 (commit `0d435c5`), por leitura, sem reprodução com a API rodando. Nenhum foi corrigido ainda. Ao resolver um item, marque-o na tabela.

| # | Problema | Gravidade | Resolvido |
|---|---|---|---|
| 1 | Criar um plano pode desativar o plano de outro usuário | Alta | [ ] |
| 2 | Cada dia de treino só pode ser iniciado uma vez | Média | [ ] |
| 3 | `POST /workout-plans` recusa dia de descanso com duração 0 | Baixa | [ ] |

## 1. Criar um plano pode desativar o plano de outro usuário

**Onde:** `src/use-cases/CreateWorkoutPlan.ts`, linha 45. Afeta `POST /workout-plans` e a tool `createWorkoutPlan` do chat (`POST /ai`).

**O que acontece:** antes de criar o plano, o use case busca o plano ativo para desativá-lo, mas não filtra por usuário:

```ts
const existingWorkoutPlan = await prisma.workoutPlan.findFirst({
  where: {
    isActive: true,
  },
});
```

A busca pode devolver o plano de qualquer pessoa. Isso tem dois efeitos:

- outro usuário perde o plano ativo sem ter feito nada;
- o plano antigo de quem está criando pode continuar ativo, deixando essa pessoa com dois planos ativos.

**Correção sugerida:** filtrar pelo usuário e desativar todos os planos ativos dele dentro da transação:

```ts
await tx.workoutPlan.updateMany({
  where: { userId: dto.userId, isActive: true },
  data: { isActive: false },
});
```

**Depois de corrigir:** verificar no banco se há usuários com planos mas nenhum ativo, ou com mais de um ativo. A correção não conserta os dados já afetados.

## 2. Cada dia de treino só pode ser iniciado uma vez

**Onde:** `src/use-cases/StartWorkoutSession.ts`, linha 44. Afeta `POST /workout-plans/:workoutPlanId/days/:workoutDayId/sessions`.

**O que acontece:** o use case lança `SessionAlreadyStartedError` (409) se existir qualquer sessão para aquele dia, sem olhar a data. Como o plano é semanal, quem treinou na segunda-feira desta semana não consegue iniciar o treino da segunda seguinte.

**A decidir antes de corrigir:** a regra "se o dia já tem sessão iniciada, retorne 409" veio da especificação original (`tasks/01.md`). É preciso definir o comportamento esperado:

- bloquear só se já houver sessão iniciada na mesma data (sugestão); ou
- bloquear só se houver uma sessão ainda não concluída.

Se a escolha for por data, definir também o fuso horário. Hoje os cálculos por dia usam UTC, e um treino às 22h no Brasil já conta como o dia seguinte.

## 3. `POST /workout-plans` recusa dia de descanso com duração 0

**Onde:** `src/schemas/index.ts`, linha 176, em `WorkoutPlanSchema`.

**O que acontece:** o schema exige `estimatedDurationInSeconds` de no mínimo 1, inclusive quando `isRest` é `true`. Já o prompt da IA (`src/routes/ai.ts`) define que dias de descanso têm duração 0. O chat não é afetado, porque a tool tem um schema próprio, mas um cliente que envie o mesmo plano pela rota recebe erro de validação.

**Correção sugerida:** aceitar 0 com `z.number().min(0)`. Se for importante garantir duração nos dias de treino, exigir valor maior que 0 apenas quando `isRest` for `false`.
