# Treinos API: guia para o app mobile

Este documento descreve como a API funciona para quem vai construir o cliente mobile, em React Native com Expo. Os exemplos vêm de chamadas reais feitas em 23/12/2026 contra um banco temporário (commit `2b467f7`). A exceção é a resposta do chat com IA, que não foi testada com o Gemini.

Contratos completos em OpenAPI, bons para gerar tipos ou client:

- `docs/openapi/treinos-api.json`: rotas da aplicação
- `docs/openapi/auth-api.json`: rotas do Better-Auth (prefixo `/api/auth`)

O OpenAPI não mostra tudo: faltam o body de `POST /ai`, o erro 400 da maioria das rotas e o erro 429. Além disso, ele anuncia `bearerAuth`, que **não está habilitado**. Nesses pontos, vale este documento.

## Resumo

- API REST em JSON para planos de treino semanais, com um personal trainer por IA que cria os planos pelo chat.
- **Autenticação:** Better-Auth, com sessão em cookie. Login por e-mail e senha ou Google.
- **A API já está preparada para o app**, com o scheme provisório `treinos://`. Veja [Autenticação](#autenticação).
- Um usuário tem um plano ativo. O plano tem dias da semana, cada dia tem exercícios, e cada treino feito é uma sessão.

## Tecnologias

| Item | Versão | Relevância para o app |
|---|---|---|
| Fastify | 5.8.5 | servidor HTTP |
| Better-Auth | 1.6.18 | use a mesma versão no client |
| AI SDK (`ai`) | 6.0.100 | o chat usa o protocolo de stream da versão 6 |
| Google Gemini | `gemini-2.5-flash` | modelo do chat, chamado só pelo servidor |
| Zod | 4.3.6 | validação de entrada e saída |
| Prisma e PostgreSQL | 7.4.0 e 16 | internos |

## Endereços

| Ambiente | URL |
|---|---|
| Local | `http://localhost:3333` |
| Produção | `https://api-apptreinos.isaque.dev.br` |

Documentação interativa em `/docs`. Num celular físico, `localhost` é o próprio aparelho: veja [Desenvolvimento local](#desenvolvimento-local).

## Autenticação

A mesma API atende o site em Next.js e o app. As contas e os dados são os mesmos; muda só a forma de guardar e enviar a sessão.

### Como funciona

1. O login cria uma sessão e devolve o cookie `better-auth.session_token`. Em produção, o nome ganha o prefixo `__Secure-`.
2. As rotas protegidas leem esse cookie no header `Cookie`. Sem ele, respondem 401.
3. A sessão dura 7 dias e é renovada com o uso, no máximo uma vez por dia.

No site, o navegador faz isso sozinho. No app, o plugin `expoClient` do Better-Auth guarda o cookie no armazenamento seguro do celular e identifica o app para a API pelo header `expo-origin`.

O campo `token` da resposta de login **não serve** como `Authorization: Bearer`: testado, responde 401.

### O que já está pronto na API

- O plugin `expo()` está ativo em `src/lib/auth.ts`.
- A API confia no scheme definido pela variável `MOBILE_APP_ORIGIN`. Qualquer outro recebe 403 (`INVALID_ORIGIN` ou `INVALID_CALLBACK_URL`).
- **`treinos://` é provisório.** É o valor padrão durante o desenvolvimento; o nome definitivo será escolhido antes de publicar o app.
- Nada muda no Google Cloud Console: o Google volta para a API, e ela devolve o usuário ao app.

Cadastro, login, logout e login com Google foram testados simulando o app, com as respostas do Google simuladas. Falta validar num aparelho real.

**Confira se a versão publicada já tem o ajuste** antes de testar contra a produção:

```bash
curl -s -o /dev/null -w "%{http_code}" https://api-apptreinos.isaque.dev.br/api/auth/expo-authorization-proxy
```

`400` indica que já tem. `404` indica que o deploy ainda não foi feito.

### Configuração do app

Instale as dependências, com o Better-Auth na mesma versão da API:

```bash
npx expo install expo-secure-store expo-web-browser expo-linking expo-constants expo-network
npm install --save-exact better-auth@1.6.18 @better-auth/expo@1.6.18
```

Use Expo SDK 53 ou superior: o Better-Auth depende de package exports no Metro, ativos por padrão a partir dessa versão. Não os desative no `metro.config.js`.

Defina o scheme no `app.json`. Ele precisa ser igual ao `MOBILE_APP_ORIGIN` da API, sem o `://`:

```json
{ "expo": { "scheme": "treinos" } }
```

Para trocar o nome depois, mude nos dois lados: `MOBILE_APP_ORIGIN` na API e `scheme` no `app.json`. No app, isso exige gerar um novo build; uma atualização OTA não basta. Por isso, leia o scheme do `app.json` em vez de repeti-lo no código, como abaixo.

Crie o client:

```ts
// lib/auth-client.ts
import { expoClient } from "@better-auth/expo/client";
import { createAuthClient } from "better-auth/react";
import * as SecureStore from "expo-secure-store";

export const API_URL = process.env.EXPO_PUBLIC_API_URL!; // sem barra no final

export const authClient = createAuthClient({
  baseURL: API_URL,
  plugins: [
    expoClient({
      // sem "scheme": o plugin usa o do app.json
      storagePrefix: "treinos", // só nomeia os dados salvos no aparelho
      storage: SecureStore,
    }),
  ],
});
```

### Login, cadastro e logout

Use sempre o `authClient`. Se chamar as rotas `/api/auth/*` com `fetch` direto, a sessão não é guardada e o logout recebe 403.

```ts
await authClient.signUp.email({ name, email, password });
await authClient.signIn.email({ email, password });
await authClient.signOut();

const { data: session, isPending } = authClient.useSession();
```

Cada chamada devolve `{ data, error }`. Confira `error` antes de navegar.

Login com Google:

```ts
const { error } = await authClient.signIn.social({
  provider: "google",
  callbackURL: "/home", // vira treinos://home
});
if (!error) {
  const { data } = await authClient.getSession();
  if (data) router.replace("/home"); // sem sessão, o usuário fechou o navegador
}
```

O app abre o navegador do sistema, o usuário escolhe a conta e volta para o app já com a sessão guardada. A navegação depois disso é por conta do app.

### Chamadas às outras rotas

Fora do `authClient`, envie o cookie manualmente. Centralize isso numa função:

```ts
// lib/api.ts
import { API_URL, authClient } from "./auth-client";

export const requestApi = async <T>(
  path: string,
  options: { method?: string; body?: unknown } = {},
): Promise<T> => {
  const response = await fetch(`${API_URL}${path}`, {
    method: options.method ?? "GET",
    credentials: "omit", // evita conflito com o cookie definido abaixo
    headers: {
      Cookie: authClient.getCookie(),
      ...(options.body !== undefined && { "Content-Type": "application/json" }),
    },
    body: options.body === undefined ? undefined : JSON.stringify(options.body),
  });
  if (!response.ok) throw await response.json();
  return response.json() as Promise<T>;
};
```

Só envie `Content-Type: application/json` quando houver body. Em `POST .../sessions`, que não tem body, esse header causa 400 `FST_ERR_CTP_EMPTY_JSON_BODY`.

### Desenvolvimento local

- No `.env` da API, defina `API_URL` com o IP da máquina, como `http://192.168.0.10:3333`, e use o mesmo valor em `EXPO_PUBLIC_API_URL`.
- No Expo Go, o app usa `exp://` em vez de `treinos://`. A API só aceita `exp://` com `NODE_ENV=development` escrito no `.env`. Em produção, ele é recusado.
- Para o login com Google, use um development build e aponte para a API de produção. O Google não aceita endereços de IP local como retorno.

### Rotas principais

Referência do que o `authClient` chama por baixo.

**`POST /api/auth/sign-up/email`** cria a conta e já inicia a sessão. A senha tem de 8 a 128 caracteres.

```json
{ "name": "Ana", "email": "ana@ex.com", "password": "12345678" }
```

Resposta 200:

```json
{
  "token": "lnQyu1Ft...",
  "user": {
    "id": "z1tvSdXP5HxPk4RPxnkO7AYRgYbSCGn4",
    "name": "Ana",
    "email": "ana@ex.com",
    "emailVerified": false,
    "image": null,
    "createdAt": "2026-12-23T11:35:33.396Z",
    "updatedAt": "2026-12-23T11:35:33.396Z"
  }
}
```

**`POST /api/auth/sign-in/email`** recebe `{ "email", "password" }`. A resposta é igual, com `"redirect": false` a mais.

**`POST /api/auth/sign-in/social`** recebe `{ "provider": "google", "callbackURL": "..." }` e devolve em `url` o endereço do Google a abrir.

**`GET /api/auth/get-session`** devolve `{ "session": {...}, "user": {...} }`. Sem sessão, devolve **200 com `null`**, não 401.

**`POST /api/auth/sign-out`** recebe `{}` e devolve `{ "success": true }`.

Erros desta seção têm o formato `{ "message", "code" }`:

| Status | `code` | Quando |
|---|---|---|
| 400 | `PASSWORD_TOO_SHORT` | senha com menos de 8 caracteres |
| 401 | `INVALID_EMAIL_OR_PASSWORD` | credenciais erradas |
| 422 | `USER_ALREADY_EXISTS_USE_ANOTHER_EMAIL` | e-mail já cadastrado |

**Recuperação de senha e verificação de e-mail não estão disponíveis:** as rotas aparecem no OpenAPI, mas a API não tem envio de e-mail configurado. Não crie essas telas sem combinar a mudança no backend.

## Convenções

- **Datas de calendário:** `YYYY-MM-DD`.
- **Data e hora:** ISO 8601 em UTC, terminando em `Z`. Com fuso, como `-03:00`, a API responde 400. Use `new Date().toISOString()`.
- **Dias são calculados em UTC.** Um treino às 22h no horário de Brasília conta como o dia seguinte. Leve isso em conta ao exibir a semana e a sequência.
- **IDs** são UUID, exceto os de usuário, que são strings do Better-Auth.
- **Unidades:** peso em gramas, altura em centímetros, durações em segundos.
- **`weekDay`:** `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`, `SATURDAY`, `SUNDAY`.
- **Campos opcionais** sem valor são omitidos, não vêm como `null`.
- **Os dias do plano não têm ordem garantida.** Ordene por `weekDay` no app.

### Erros

Erros das rotas da aplicação:

```json
{ "error": "Workout plan not found", "code": "NOT_FOUND_ERROR" }
```

| Status | `code` | Significado |
|---|---|---|
| 400 | `FST_ERR_VALIDATION` | entrada inválida |
| 401 | `UNAUTHORIZED` | sem sessão válida; leve ao login |
| 404 | `NOT_FOUND_ERROR` | não existe ou é de outro usuário |
| 409 | `SESSION_ALREADY_STARTED_ERROR` | o dia já tem sessão |
| 422 | `WORKOUT_PLAN_NOT_ACTIVE_ERROR` | o plano não está ativo |
| 429 | sem `code` | limite de requisições |
| 500 | `INTERNAL_SERVER_ERROR` | erro interno |

O 400 costuma trazer `statusCode` e `message`, com o campo que falhou. Em `POST /workout-plans` vêm só `error` e `code`, sem dizer qual campo. A validação roda **antes** da autenticação, então uma chamada inválida sem login recebe 400.

### Limite de requisições

A contagem é por IP. Ao receber 429, aguarde os segundos indicados no header `retry-after`.

| Rotas | Limite |
|---|---|
| `/ai` | 20 a cada 10 minutos |
| `/api/auth/*` | 80 a cada 10 minutos |
| demais | 150 a cada 14 minutos |

Em produção, login e cadastro têm um limite extra do Better-Auth: 3 tentativas a cada 10 segundos. O erro é 429 com `{ "message" }`, e o tempo de espera vem no header `x-retry-after`. Desabilite o botão enquanto a chamada estiver em andamento.

Evite polling e guarde respostas em cache: 150 requisições em 14 minutos acabam rápido se cada tela refizer todas as buscas. Usuários na mesma rede dividem o limite.

## Endpoints

Todos exigem sessão.

| Método | Rota | Função |
|---|---|---|
| GET | `/home/:date` | dados da tela inicial |
| GET | `/me` | dados físicos do usuário |
| PUT | `/me` | salva os dados físicos |
| GET | `/stats?from=&to=` | estatísticas do período |
| GET | `/workout-plans?active=` | lista os planos |
| POST | `/workout-plans` | cria um plano |
| GET | `/workout-plans/:workoutPlanId` | resumo do plano |
| GET | `/workout-plans/:workoutPlanId/days/:workoutDayId` | dia com exercícios e sessões |
| POST | `/workout-plans/:workoutPlanId/days/:workoutDayId/sessions` | inicia o treino |
| PATCH | `/workout-plans/:workoutPlanId/days/:workoutDayId/sessions/:sessionId` | conclui o treino |
| POST | `/ai` | chat com o personal trainer (stream) |

### `GET /home/:date`

`date` é o dia atual do usuário, em `YYYY-MM-DD`.

```json
{
  "activeWorkoutPlanId": "233adab2-76f0-4d5d-b99c-7facf249c32b",
  "todayWorkoutDay": {
    "workoutPlanId": "233adab2-76f0-4d5d-b99c-7facf249c32b",
    "id": "8dd73d03-6435-4669-98ca-88d2456b0f11",
    "name": "Treino de quarta",
    "isRest": false,
    "weekDay": "WEDNESDAY",
    "estimatedDurationInSeconds": 3600,
    "coverImageUrl": "https://...",
    "exercisesCount": 1
  },
  "workoutStreak": 1,
  "consistencyByDay": {
    "2026-12-20": { "workoutDayCompleted": false, "workoutDayStarted": false },
    "2026-12-23": { "workoutDayCompleted": true, "workoutDayStarted": true }
  }
}
```

- Sem plano ativo, responde 200 sem `activeWorkoutPlanId` e `todayWorkoutDay`. Use isso para levar o usuário a criar um plano.
- `coverImageUrl` é opcional.
- `consistencyByDay` traz sempre 7 dias, de domingo a sábado (acima, encurtado).
- `workoutStreak` conta os dias de descanso e fica em 0 enquanto o treino do dia não for concluído.

### `GET /me`

Devolve **`null`** com status 200 enquanto o usuário não preencher os dados físicos.

```json
{
  "userId": "z1tvSdXP5HxPk4RPxnkO7AYRgYbSCGn4",
  "userName": "Ana",
  "weightInGrams": 70000,
  "heightInCentimeters": 175,
  "age": 28,
  "bodyFatPercentage": 18
}
```

### `PUT /me`

Todos os campos são obrigatórios. Envie números inteiros: a parte decimal é descartada. `bodyFatPercentage` vai de 0 a 100.

```json
{ "weightInGrams": 70000, "heightInCentimeters": 175, "age": 28, "bodyFatPercentage": 18 }
```

A resposta 200 traz os mesmos campos e o `userId`, sem `userName`.

### `GET /stats?from=2026-12-01&to=2026-12-23`

```json
{
  "workoutStreak": 1,
  "consistencyByDay": {
    "2026-12-23": { "workoutDayCompleted": true, "workoutDayStarted": true }
  },
  "completedWorkoutsCount": 1,
  "conclusionRate": 1,
  "totalTimeInSeconds": 3000
}
```

- Sem plano ativo, responde **404**, diferente da `/home`.
- Considera só as sessões do plano ativo.
- `conclusionRate` vai de 0 a 1: treinos concluídos divididos por iniciados.
- `consistencyByDay` traz só os dias com sessão, sem ordem garantida.
- `workoutStreak` é contado de `to` para trás. Use o dia atual em `to`: com data futura, tende a dar 0.
- Aqui os dias de descanso não somam na sequência, então o valor pode ser diferente do da `/home`.

### `GET /workout-plans`

`active` é opcional e aceita só `true` ou `false`. Lista do plano mais recente para o mais antigo, com os exercícios completos.

```json
[
  {
    "id": "233adab2-76f0-4d5d-b99c-7facf249c32b",
    "name": "Plano A",
    "isActive": true,
    "workoutDays": [
      {
        "id": "81b23b2b-351e-4bb1-b5b3-8330b35a8ca8",
        "name": "Treino de segunda",
        "weekDay": "MONDAY",
        "isRest": false,
        "estimatedDurationInSeconds": 3600,
        "exercises": [
          {
            "id": "31f3265c-8ca3-4d73-aae3-d98e695210d0",
            "order": 1,
            "name": "Supino reto",
            "sets": 4,
            "reps": 10,
            "restTimeInSeconds": 90
          }
        ]
      }
    ]
  }
]
```

### `POST /workout-plans`

Cria o plano já ativo. No produto, o caminho principal para criar planos é o chat.

```json
{
  "name": "Plano A",
  "workoutDays": [
    {
      "name": "Peito e tríceps",
      "weekDay": "MONDAY",
      "isRest": false,
      "estimatedDurationInSeconds": 3600,
      "coverImageUrl": "https://...",
      "exercises": [
        { "order": 1, "name": "Supino reto", "sets": 4, "reps": 10, "restTimeInSeconds": 90 }
      ]
    }
  ]
}
```

- `coverImageUrl` é opcional e `isRest` é `false` por padrão. `exercises` é obrigatório, mas pode ser `[]`.
- `order` começa em 0. `sets`, `reps`, `restTimeInSeconds` e `estimatedDurationInSeconds` têm mínimo 1, **inclusive em dias de descanso**.
- A API não confere se há 7 dias nem se algum dia se repete.
- A resposta 201 traz o `id` do plano, mas **não** os ids dos dias e exercícios. Busque-os em `GET /workout-plans`.

### `GET /workout-plans/:workoutPlanId`

Resumo do plano: `id`, `name` e `workoutDays`, em que cada dia tem `id`, `weekDay`, `name`, `isRest`, `coverImageUrl` (opcional), `estimatedDurationInSeconds` e `exercisesCount`. Não traz a lista de exercícios nem `isActive`.

### `GET /workout-plans/:workoutPlanId/days/:workoutDayId`

```json
{
  "id": "8dd73d03-6435-4669-98ca-88d2456b0f11",
  "name": "Treino de quarta",
  "isRest": false,
  "estimatedDurationInSeconds": 3600,
  "weekDay": "WEDNESDAY",
  "exercises": [
    {
      "id": "8450d6b0-f867-4d13-b7f0-9df6d3a84974",
      "workoutDayId": "8dd73d03-6435-4669-98ca-88d2456b0f11",
      "name": "Supino reto",
      "order": 1,
      "sets": 4,
      "reps": 10,
      "restTimeInSeconds": 90
    }
  ],
  "sessions": [
    {
      "id": "dc0e2197-d9bb-4928-ada0-9ea898b8b208",
      "workoutDayId": "8dd73d03-6435-4669-98ca-88d2456b0f11",
      "startedAt": "2026-12-23",
      "completedAt": "2026-12-23"
    }
  ]
}
```

- Os exercícios vêm ordenados por `order`.
- Sessão sem `completedAt` está em andamento.
- Aqui `startedAt` e `completedAt` trazem **só a data**. Para um cronômetro, guarde no app a hora em que o treino começou.

### `POST .../sessions`

Inicia o treino, sem body e sem `Content-Type`. O horário de início é o do servidor. Resposta 201:

```json
{ "userWorkoutSessionId": "dc0e2197-d9bb-4928-ada0-9ea898b8b208" }
```

Guarde esse id para concluir o treino. Erros próprios: 409 se o dia já tem sessão e 422 se o plano não está ativo.

### `PATCH .../sessions/:sessionId`

Conclui o treino.

```json
{ "completedAt": "2026-12-23T12:25:34.082Z" }
```

Resposta 200, desta vez com data e hora completas:

```json
{
  "id": "dc0e2197-d9bb-4928-ada0-9ea898b8b208",
  "startedAt": "2026-12-23T11:35:34.053Z",
  "completedAt": "2026-12-23T12:25:34.082Z"
}
```

### `POST /ai`

Chat com o personal trainer. A resposta é um **stream** no formato UI Message Stream do AI SDK 6, não um JSON.

```json
{
  "messages": [
    {
      "id": "msg-1",
      "role": "user",
      "parts": [{ "type": "text", "text": "Quero um plano para hipertrofia" }]
    }
  ]
}
```

- **O servidor não guarda a conversa.** Envie o histórico completo a cada mensagem e salve-o no app se quiser mantê-lo.
- O body não é validado: sem `messages`, a resposta é 500. O 401 desta rota vem sem `code`.
- A IA executa ações no servidor: `getUserTrainData`, `updateUserTrainData`, `getWorkoutPlans` e `createWorkoutPlan`. Elas aparecem nas mensagens como partes `tool-<nome>`. Depois de `createWorkoutPlan` ou `updateUserTrainData`, recarregue planos, `/home` e `/me`.
- A IA responde em português e pede os dados físicos se ainda não existirem, então o chat pode servir de onboarding.

O stream exige o `fetch` de `expo/fetch` (Expo 52 ou superior):

```tsx
import { useChat } from "@ai-sdk/react";
import { DefaultChatTransport } from "ai";
import { fetch as expoFetch } from "expo/fetch";

const { messages, sendMessage, status, error } = useChat({
  transport: new DefaultChatTransport({
    api: `${API_URL}/ai`,
    fetch: expoFetch as unknown as typeof globalThis.fetch,
    headers: { Cookie: authClient.getCookie() },
    credentials: "omit",
  }),
});
```

O AI SDK também precisa de polyfills de `structuredClone`, `TextEncoderStream` e `TextDecoderStream` no React Native. Siga o guia oficial: <https://ai-sdk.dev/v6/docs/getting-started/expo>.

## Fluxo típico do app

1. Abrir o app: `GET /api/auth/get-session`. Se vier `null`, mostrar o login.
2. Depois do login: `GET /me`. Se vier `null`, coletar os dados com `PUT /me` ou pelo chat.
3. Tela inicial: `GET /home/:date`. Sem `activeWorkoutPlanId`, levar ao chat para criar o plano.
4. Abrir o treino: `GET /workout-plans/:id/days/:dayId`.
5. Iniciar com `POST .../sessions` e concluir com `PATCH .../sessions/:sessionId`.
6. Evolução: `GET /stats`, tratando o 404 como "sem plano ativo".

## Limitações atuais

Detalhes em [`problemas-conhecidos.md`](./problemas-conhecidos.md). As que afetam o app:

- O plano ativo de um usuário pode ser desativado quando **outra pessoa** cria um plano. Não presuma que sempre haverá um plano ativo.
- Cada dia do plano só pode ser iniciado **uma vez**. Na semana seguinte, a API responde 409.
- Dia de descanso com duração 0 é recusado em `POST /workout-plans`.
- Em `/home`, o sábado sempre aparece como não treinado em `consistencyByDay`.

A API também não tem rotas para editar ou excluir planos, reativar um plano antigo ou registrar carga e repetições por exercício.

## Como atualizar os arquivos OpenAPI

Com a API rodando:

```bash
curl http://localhost:3333/swagger.json -o docs/openapi/treinos-api.json
curl http://localhost:3333/api/auth/open-api/generate-schema -o docs/openapi/auth-api.json
```
