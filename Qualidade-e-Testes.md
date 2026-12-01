# Qualidade de código e análise estática

O projeto tem três camadas de análise estática:

1. **ESLint** (`typescript-eslint`) e **Prettier**: rodam no CI (`npm run lint`, `npm run format:check`).
2. **TypeScript em modo `strict`**: roda no `build` do CI.
3. **SonarQube**: bugs, vulnerabilidades, code smells, duplicação e cobertura, descritos abaixo.

A configuração do Sonar está em `sonar-project.properties` (código da API e do frontend; o catálogo de desafios, que é dado, fica de fora).

## Rodar localmente (SonarQube Community em Docker)

```bash
# 1. servidor (a primeira subida leva 1 a 2 minutos; acesse http://localhost:9000, admin/admin e troque a senha)
docker run -d --name sonarqube -p 127.0.0.1:9000:9000 \
  -e SONAR_SEARCH_JAVAADDITIONALOPTS="-Dnode.store.allow_mmap=false" sonarqube:community

# 2. crie o projeto "codelab" e um token em Minha conta > Segurança

# 3. cobertura em lcov
npm run test:coverage -w apps/api
npm run test:coverage -w apps/web

# 4. análise
SONAR_TOKEN=<token> scripts/sonar-local.sh
```

Resultado em `http://localhost:9000/dashboard?id=codelab`. **Não rode o servidor do Sonar junto com a suíte de testes**: ele usa cerca de 2 GB, e os testes do juiz medem tempo.

## No CI (opcional, desligado por padrão)

O job `sonar` do `.github/workflows/ci.yml` só roda quando o repositório define a **variável** `SONAR_ENABLED=true`. Com o **SonarCloud**:

1. Importe o repositório em sonarcloud.io e copie o identificador da organização.
2. Em *Settings > Secrets and variables > Actions*:
   - segredo `SONAR_TOKEN` (token do SonarCloud);
   - variáveis `SONAR_ENABLED=true` e `SONAR_ORGANIZATION=<organização>`.
3. Com um servidor SonarQube próprio e acessível pela internet, defina também o segredo `SONAR_HOST_URL`.

## Leitura dos achados (análise de 30/11/2026)

Quality Gate aprovado, 0% de duplicação, 0 security hotspots, cobertura combinada de 68%.

- **Execução dinâmica de código (S1523)**: uso intencional de `vm.runInNewContext` (verificador personalizado, checagem de sintaxe, ferramentas do administrador), em contexto isolado e com tempo limite.
- **"Senha fixa" (S2068)**: são hashes bcrypt (hash falso para igualar o tempo do login e hash do seed), não senhas.
- **Gerador pseudoaleatório (S2245)**: `Math.random()` só dá *jitter* ao tempo de espera entre tentativas de uma transação.
- **Promessas sem tratamento (S9383)**: o achado real; promessas disparadas sem `await` nem `.catch`.
- **`sort()` sem comparação (S2871)**: textos ordenados pela ordem padrão, que é a desejada.


## SonarQube Cloud (integrado ao GitHub)

O repositório está importado no **SonarQube Cloud (SonarCloud)** com a **Análise Automática**: a cada push na `main` e a cada pull request o próprio serviço analisa o código e publica o resultado no GitHub como o check **"SonarCloud Code Analysis"**, visível ao lado dos jobs do pipeline. A análise cobre bugs, vulnerabilidades, hotspots de segurança, code smells e duplicação.

Além disso, o mesmo projeto pode ser analisado localmente (SonarQube Community em Docker, `scripts/sonar-local.sh`), com a cobertura do Vitest importada. O job `sonar` do CI é a alternativa por pipeline com cobertura: só liga com `SONAR_ENABLED=true` e exige desligar a Análise Automática (os dois modos não convivem).

## Testes e cobertura

- **Backend:** 629 testes (Vitest), **92,97%** de cobertura (meta da disciplina: 75%).
- **Frontend:** 167 testes (Vitest + jsdom), **56,26%** de cobertura (meta: 25%).
- **Integração com PostgreSQL:** 11 testes, rodam no CI com um banco real e verificação de drift das migrations.
- Comandos: `npm test`, `npm run test:coverage -w apps/api`, `npm run test:web:coverage`, `npm run test:integration`.

# Registros de TDD

## tdd-administracao-desafios


## Objetivo

Implementar o RF06 com autorizacao por papel e persistencia consistente. Administradores podem cadastrar, consultar, editar, desativar e reativar desafios, incluindo tags, exemplos, restricoes e casos de teste publicos ou privados.

## Red

Os testes foram escritos antes do modulo administrativo e falharam inicialmente com modulos ausentes e respostas HTTP 404.

Os cenarios definidos foram:

- responder 401 sem autenticacao e 403 para estudantes;
- atribuir `createdBy` a partir da sessao do administrador;
- exigir dados validos e ao menos um caso de teste;
- impedir slugs duplicados;
- criar desafio com tags e casos publicos e privados;
- substituir os relacionamentos durante a edicao;
- preservar id e criador na edicao;
- remover por desativacao, preservando dados relacionados;
- impedir acesso, comentario, avaliacao e submissao em desafio inativo;
- manter desafios inativos visiveis na listagem administrativa;
- respeitar o limite de desempenho do RNF03.

## Green

Foram implementados `AdminChallengeService`, `AdminRouter` e novos contratos no `CodeLabStore`. `InMemoryStore` e `PrismaStore` oferecem o mesmo comportamento. No PostgreSQL, desafio, tags e casos de teste sao escritos por uma unica operacao aninhada do Prisma.

Endpoints:

```txt
GET    /api/admin/challenges
GET    /api/admin/challenges/:challengeId
POST   /api/admin/challenges
PUT    /api/admin/challenges/:challengeId
DELETE /api/admin/challenges/:challengeId
```

## Refactor

A exclusao foi modelada como `isActive = false`. Isso evita apagar submissoes, resultados, comentarios, avaliacoes e pontuacoes. O mesmo desafio pode ser reativado pela edicao administrativa.

A interface HTML exibe o gerenciamento somente quando `/api/me` informa papel `admin`. Essa ocultacao e apenas ergonomica: a seguranca efetiva permanece no middleware do backend.

## Evidencias

```bash
npm test
npm run test:integration
npm run build
```

Os arquivos centrais de evidencia sao `admin-challenge.service.test.ts`, `server.admin.test.ts`, `server.performance.test.ts` e `prisma.integration.test.ts`.


## tdd-autenticacao


## Objetivo

Implementar o RF01 (cadastro e autenticacao), o RNF02 (controle de acesso) e o RNF06 (senha com hash), seguindo o ciclo Red, Green e Refactor usado como referencia no FitTrack.

## Red: testes antes da implementacao

Os testes foram criados antes dos servicos e endpoints. Na primeira execucao, a suite registrou as falhas esperadas:

- `AuthService` e `JwtTokenService` ainda nao existiam;
- `POST /api/auth/register` e `POST /api/auth/login` retornavam 404;
- `GET /api/me` ainda aceitava acesso sem login;
- a submissao ainda permitia que o cliente informasse outro `userId`.

Esse resultado confirmou que os cenarios realmente testavam comportamento novo.

## Green: comportamento implementado

Foram implementados:

- cadastro com nome e e-mail normalizados;
- validacao de entrada com Zod;
- bloqueio de e-mail duplicado;
- hash da senha com bcrypt e custo 10;
- login com mensagem generica para e-mail ou senha incorretos;
- token JWT com expiracao de 8 horas em cookie HttpOnly e SameSite Strict;
- middleware por cookie e Bearer para rotas autenticadas;
- middleware de papel para rotas administrativas;
- identidade da submissao obtida apenas do token;
- respostas publicas sem `passwordHash`;
- tela minima para cadastro, login e logout.
- JWT_SECRET obrigatorio em producao;
- CORS por origem permitida e limite de tentativas de autenticacao.

## Refactor: separacao de responsabilidades

| Arquivo | Responsabilidade |
|---|---|
| `src/modules/auth/auth.service.ts` | Regras de cadastro e login |
| `src/modules/auth/bcrypt-password-hasher.ts` | Hash e comparacao de senha |
| `src/modules/auth/jwt-token.service.ts` | Emissao e validacao de JWT |
| `src/modules/auth/auth.middleware.ts` | Autenticacao e autorizacao HTTP |
| `src/database/codelab-store.ts` | Contrato de persistencia |
| `src/database/in-memory-store.ts` | Repositorio rapido para testes |
| `src/database/prisma-store.ts` | Persistencia real em PostgreSQL |

## Cenarios automatizados

Os testes cobrem:

- cadastro valido;
- normalizacao de nome e e-mail;
- campos invalidos e senha curta;
- e-mail duplicado;
- chamada do bcrypt e ausencia do hash na resposta;
- login valido;
- e-mail inexistente e senha incorreta;
- token valido e token adulterado;
- rota sem token;
- estudante bloqueado em rota administrativa;
- administrador permitido em rota administrativa;
- cadastro, login, perfil e logout pela API;
- perfil, historico e submissao protegidos;
- tentativa de enviar submissao em nome de outro usuario.

## Execucao e evidencia

```bash
npm test
npm run test:coverage
```

O resultado atualizado deve ser consultado no relatorio produzido por `npm run test:coverage`. A suite principal tambem cobre catalogo, submissao, pontuacao, progresso, seguranca e desempenho, enquanto `npm run test:integration` valida bcrypt, persistencia e concorrencia no PostgreSQL real.


## tdd-comentarios-avaliacoes


## Objetivo

Implementar o RF05 sem colocar regras de negocio no navegador. Comentarios e avaliacoes pertencem ao usuario autenticado, sao persistidos no PostgreSQL e podem ser consultados no contexto de um desafio.

## Red

Os testes foram criados antes dos modulos. A primeira execucao falhou porque `CommentService`, `RatingService` e as quatro rotas do RF05 ainda nao existiam.

Os cenarios especificados foram:

- normalizar o texto e obter a autoria exclusivamente da sessao;
- rejeitar comentario vazio ou acima de 1.000 caracteres;
- devolver erro 404 para desafio inexistente;
- listar comentarios do mais recente para o mais antigo;
- aceitar somente notas inteiras entre 1 e 5;
- substituir o voto anterior do mesmo usuario;
- calcular media, total e voto do usuario atual;
- exigir autenticacao para leitura e escrita;
- comprovar persistencia e unicidade no PostgreSQL real.

## Green

Foram adicionados os modulos `comments` e `ratings`, contratos no `CodeLabStore` e implementacoes equivalentes em `InMemoryStore` e `PrismaStore`. A restricao composta `userId + challengeId` do Prisma sustenta a unicidade da avaliacao.

Endpoints implementados:

```txt
GET  /api/challenges/:slug/comments
POST /api/challenges/:slug/comments
GET  /api/challenges/:slug/rating
PUT  /api/challenges/:slug/rating
```

## Refactor

As rotas ficaram responsaveis por HTTP e validacao estrutural com Zod. Os servicos concentram as regras do RF05, enquanto os stores cuidam da persistencia. O frontend apenas coleta dados, chama a API e escapa o conteudo antes de renderiza-lo.

## Evidencias

```bash
npm test
npm run test:integration
npm run build
```

Os arquivos principais de teste sao `comment.service.test.ts`, `rating.service.test.ts`, `server.community.test.ts` e `prisma.integration.test.ts`.


## tdd-estatisticas-administrativas


## Objetivo

Implementar o RF07 com indicadores reproduziveis e acesso exclusivo de administradores. O painel apresenta um retrato atual da plataforma, sem expor codigo submetido ou detalhes dos casos de teste.

## Definicao das metricas

- taxa de aceite: submissoes aceitas divididas pelo total de submissoes;
- taxa de erro: submissoes nao aceitas divididas pelo total de submissoes;
- participante: usuario distinto que submeteu ao menos uma vez;
- solucionador: usuario distinto com ao menos uma submissao aceita;
- media de avaliacao: soma das notas dividida pela quantidade de avaliacoes;
- percentuais e medias: arredondados para uma casa decimal;
- desafios inativos: permanecem nas estatisticas para preservar a leitura historica.

## Red

Os testes foram escritos antes da funcao de dominio e do endpoint. A primeira execucao falhou com modulo ausente e respostas 404.

Os cenarios especificados foram:

- calcular totais de usuarios por papel e desafios por estado;
- distribuir submissoes por todos os status;
- evitar divisao por zero;
- contar participantes e solucionadores sem duplicidade;
- agregar por desafio, dificuldade e usuario;
- destacar o desafio mais resolvido e a maior taxa de erro;
- responder 401 sem sessao e 403 para estudantes;
- nao expor codigo-fonte, identificadores de casos ou entradas privadas;
- reproduzir os calculos com dados reais do PostgreSQL;
- responder dentro do limite academico de dois segundos.

## Green

`buildAdminStatistics` concentra as formulas. `InMemoryStore` e `PrismaStore` fornecem somente os campos necessarios: usuario, papel, pontuacao, relacionamentos, status e notas. `AdminStatisticsService` gera o retrato e adiciona o horario da consulta.

Endpoint:

```txt
GET /api/admin/statistics
```

## Refactor

A coleta do Prisma usa consultas paralelas e selecoes restritas. Nao sao carregados `sourceCode`, resultados de teste, entradas, saidas esperadas ou erros de execucao. A mesma funcao de dominio calcula dados da memoria e do PostgreSQL, reduzindo divergencias.

## Evidencias

```bash
npm test
npm run test:integration
npm run test:coverage
npm run build
```

Os testes centrais sao `admin-statistics.test.ts`, `server.statistics.test.ts`, `server.performance.test.ts` e `prisma.integration.test.ts`.
