# CodeLab

Plataforma de treino de programação com **juiz online** (estilo LeetCode): o estudante resolve desafios em **JavaScript, Python ou C**, o servidor executa o código num sandbox contra casos de teste e devolve o veredito, com ranking, trilhas, turmas e painel administrativo.

- **Aplicação em produção:** https://codelab-17928a.northcentralus.cloudapp.azure.com
- **Repositório:** https://github.com/leonsnw/code-lab-project
- **RFC do projeto (PDF):** https://github.com/leonsnw/code-lab-project/blob/main/docs/rfc/RFC_CodeLab_VersaoFinal.pdf

## Documentação

| Página | O que tem |
|---|---|
| [Arquitetura](Arquitetura) | componentes, fluxo de uma requisição, stack e decisões |
| [Requisitos](Requisitos) | requisitos funcionais e não funcionais, com implementação e testes |
| [Juiz de código](Juiz-de-codigo) | como a correção dos desafios roda, sandbox, limites e vereditos |
| [Banco de dados](Banco-de-dados) | modelo, migrations, índices e operação |
| [CI/CD e deploy](CI-CD-e-Deploy) | pipeline, deploy contínuo, rollback e instalação |
| [Segurança](Seguranca) | modelo de ameaça e isolamento da avaliação |
| [Qualidade e testes](Qualidade-e-Testes) | TDD, cobertura, análise estática |
| [Observabilidade](Observabilidade) | logs, métricas e o painel `codelab top` |

## Stack

Express 5 + TypeScript + Prisma · PostgreSQL 16 · frontend em JavaScript puro (SPA) com Tailwind v4 · Docker · GitHub Actions · Azure (VM) com Caddy e HTTPS.
