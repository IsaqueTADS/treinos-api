@../AGENTS.md

# Complementos para o Claude Code

O `AGENTS.md` acima é a fonte principal sobre comandos, arquitetura e ambiente. As regras por tipo de arquivo ficam em `.claude/rules/`. Elas substituem `.agent/rules/`, que tem trechos desatualizados (pasta `usecases/`, porta 4949, build com `tsup`).

Bugs já identificados e ainda pendentes estão em `docs/problemas-conhecidos.md`. Ao corrigir um deles, atualize esse arquivo.

## Verificação

O projeto não tem testes. Depois de alterar código, rode:

```bash
pnpm exec tsc --noEmit    # typecheck; exige pnpm db:generate antes
pnpm exec eslint .        # inclui a ordem dos imports
pnpm exec prisma validate # só se mexeu no schema
```

Não rode o Prettier no projeto inteiro: há arquivos ainda não formatados, e isso polui o diff. Formate só os arquivos que você alterou.

## MCPs

- **Context7**: consulte antes de escrever código que use a API de uma biblioteca (Fastify, Prisma 7, Zod 4, Better-Auth, AI SDK 6). Passe a versão do `package.json`, porque várias dessas APIs mudaram entre versões maiores.
- **Graphify**: use para perguntas de estrutura, como quem chama um símbolo, o impacto de uma mudança e as dependências de um arquivo. O repositório é `IsaqueTADS/treinos-api`. Compare o `commitSha` da resposta com `git rev-parse HEAD`: para arquivos alterados depois dele, leia o arquivo local. Se o repositório não estiver indexado, use Grep e Read.
- Não envie segredos nem conteúdo do `.env` a nenhum MCP.

## Git

- O trabalho vai na branch `dev` e chega à `main` por pull request.
- Só faça commit quando o usuário pedir. Mensagens em inglês, em Conventional Commits.
