# Observabilidade


- **Logs:** uma linha JSON por requisição em stdout, com `requestId` (também no header `X-Request-Id`), rota, status, duração e usuário. Para ver: `docker compose -f compose.prod.yaml logs -f api`.
- **Saúde:** `GET /health` para o balanceador. `GET /health?detalhes` informa também as linguagens disponíveis no juiz (`degraded` quando falta alguma).
- **Métricas:** `GET /metrics`, no formato Prometheus, com `Authorization: Bearer $METRICS_TOKEN`:
  - requisições e latência por rota;
  - submissões por linguagem e veredito;
  - tempo de avaliação;
  - fila do juiz (`codelab_judge_running`, `codelab_judge_waiting`).

  Exemplo de alerta: `codelab_judge_waiting > 10` por 5 minutos indica que é hora de aumentar `JUDGE_CONCURRENCY` ou a máquina.


## Painel ao vivo: `codelab top`

Programa em Python 3 (só biblioteca padrão), no estilo do bpytop, que roda na VM e mostra CPU, memória, rede, contêineres, a fila do juiz, submissões por veredito, o banco e as requisições da API em tempo real. Lê `/health`, `/metrics`, o log JSON da API e o PostgreSQL.
