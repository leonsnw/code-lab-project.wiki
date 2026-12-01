# Arquitetura

## Visão de contêineres

```mermaid
flowchart LR
  user([Estudante / Professor<br/>navegador]) -->|HTTPS 443| caddy[Caddy<br/>proxy reverso + TLS]
  caddy -->|127.0.0.1:3333| api
  subgraph vm[VM Azure - Docker Compose]
    api["API Express 5 + TypeScript<br/>serve o frontend (SPA) e a API REST"]
    judge["Juiz de código<br/>bubblewrap + seccomp + prlimit<br/>JavaScript, Python e C"]
    db[(PostgreSQL 16<br/>volume codelab_prod_data)]
    api --> judge
    api -->|Prisma| db
  end
  api -. webhook .-> mail[Relay de e-mail<br/>MAIL_WEBHOOK_URL]
  gh[GitHub Actions<br/>CI/CD] -->|SSH restrito ao deploy.sh| vm
  prom[/metrics<br/>formato Prometheus/] --- api
```

## Camadas do backend

| Camada | Onde | Papel |
|---|---|---|
| Rotas HTTP | `apps/api/src/modules/*/*.routes.ts` | validação (zod), autenticação e autorização |
| Serviços (regras de negócio) | `modules/*/*.service.ts` | submissão, pontuação, contas, turmas, estatísticas |
| Domínio | `apps/api/src/domain/` | tipos, pontuação e estatísticas |
| Acesso a dados | `apps/api/src/database/` | interface `CodeLabStore` com `PrismaStore` (produção) e `InMemoryStore` (testes) |
| Juiz | `modules/submissions/` | harness, sandbox, verificador e regras de código |

## Fluxo de uma submissão

1. O navegador envia `POST /challenges/:slug/submissions` com a linguagem e o código.
2. A API valida o corpo, autentica o usuário e grava a submissão como `pending`.
3. O juiz executa cada caso de teste num processo novo e isolado.
4. A API fecha a submissão numa transação serializável, soma os pontos e devolve o veredito.

## Decisões

- **Express em vez de NestJS:** aprovado pelo avaliador; a API é pequena e modular, sem framework de injeção de dependência.
- **Frontend sem framework:** SPA em JavaScript puro com módulos ES; menos dependências e bundle simples.
- **Juiz próprio com bubblewrap:** isolamento sem rede nem acesso ao disco, sem depender de um serviço externo.
- **Docker Compose em uma VM:** simples de operar e auditar para o volume de uma turma.
