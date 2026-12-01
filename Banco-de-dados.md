# Banco de dados


**PostgreSQL 16** (imagem `postgres:16-alpine`), acessado pelo **Prisma**. Na produção roda como contêiner **sem porta publicada**: só a API alcança o banco, pela rede interna do Docker. Os dados ficam no volume `codelab_prod_data`.

### 3.1 Modelo (18 tabelas)

| Grupo | Tabelas |
|---|---|
| Conta | `users` (papel `STUDENT` ou `ADMIN`; `session_version` para o logout), `auth_tokens` (reset de senha e verificação de e-mail, só o hash), `classes`, `class_members` |
| Conteúdo | `tracks` → `modules` → `lessons` e `challenges` (+ `tags`, `challenge_tags`), `test_cases` |
| Progresso | `lesson_completions`, `challenge_unlocks` (dicas e solução reveladas) |
| Juiz | `submissions`, `submission_test_results` (um por caso, com entrada, esperado, obtido, stderr, duração) |
| Social | `scores` (pontos totais por usuário), `comments`, `ratings` |

- **Chaves e integridade:** ids em texto; `users.email` único; `ratings` único por (usuário, desafio); chaves compostas nas tabelas de ligação; **`ON DELETE CASCADE`** quase em todo lugar (apagar um usuário apaga as submissões dele, por exemplo).
- **Índices** (os que as consultas usam): em `submissions` por usuário, desafio, status e data; em `challenges` por dificuldade, ativo, tópico e módulo.
- **Enums:** `SubmissionStatus` (os 8 vereditos), `SubmissionLanguage`, `Difficulty`, `UserRole`.
- **Senha:** só o hash **bcrypt** (`bcryptjs`) em `password_hash`; os tokens de e-mail guardam só o hash também.

### 3.2 Migrations e seed

- **7 migrations** em `apps/api/prisma/migrations/` (`initial`, `judge_feedback`, `c_estrutura_de_dados`, `challenge_subtopic`, `trilhas_multilinguagem`, `contas_turmas_rascunhos`, `session_version`).
- São aplicadas automaticamente na subida da API (`prisma migrate deploy`) e **testadas do zero no CI**, com verificação de drift.
- O **seed** carrega trilhas, lições, desafios e casos de teste, e cria as contas de demonstração.

### 3.3 Camada de acesso

A API depende de uma interface (`CodeLabStore`): em produção usa `PrismaStore` (`database/prisma-store.ts`); nos testes unitários usa um `InMemoryStore`. Por isso os testes são rápidos e há um conjunto separado de **testes de integração com Postgres real** (`npm run test:integration`).

### 3.4 Operação

- **Backup** (manual, documentado em `docs/deploy.md`): `pg_dump -Fc` e `pg_restore`.
- **Ver o banco na VM:** `docker exec code-lab-postgres-1 psql -U codelab -d codelab`.
- **Hoje** (via `codelab top`): ~18 MB, 4 conexões, 7 migrations aplicadas.

---