# Juiz de código


### 1.1 O caminho de uma submissão

1. `POST /challenges/:slug/submissions` (`modules/submissions/submission.routes.ts:106`). Exige login e tem rate limit de 20 envios a cada 5 minutos por usuário. O corpo é validado com zod: linguagem em `javascript | c | python` e código de 1 a 20.000 caracteres.
2. `SubmissionService.submit` (`submission.service.ts:66`):
   1. busca o desafio (precisa estar ativo, publicado e ter casos de teste);
   2. **grava a submissão como `pending` antes de julgar**;
   3. chama o avaliador;
   4. fecha a submissão e dá os pontos (`scoreService.completeSubmission`).
3. Se o avaliador lança exceção, o status vira `internal_error` com a mensagem "Isso não é um erro da sua solução".
4. O fechamento (`database/prisma-store.ts:302`) é uma **transação `Serializable` com até 6 tentativas**. Só fecha submissões que ainda estão `pending` e só soma pontos se `scoreAwarded > 0`.

**E se a API cair no meio de uma avaliação?** Uma varredura (`submissions/stale-submissions.ts`) roda ao subir e **a cada 5 minutos**; as submissões presas em `pending` há mais de **10 minutos** viram `internal_error`.

### 1.2 Como o código do estudante é executado

| Linguagem | Como roda |
|---|---|
| JavaScript | checa a sintaxe sem processo (`vm.Script`); roda `unshare --user --map-root-user --net node --permission --allow-fs-read=<arquivo> --max-old-space-size=<MB>` |
| Python | checa a sintaxe com `compile()` dentro do bwrap; roda `python3 -I -S -B` |
| C | `gcc` roda **dentro** do bwrap, com `-std=gnu11 -O2 -Wall -Wextra -fsanitize=undefined -fno-sanitize-recover=all -fstack-protector-strong -D_FORTIFY_SOURCE=2`; o binário roda sob `prlimit` |

**Cada caso de teste roda num processo novo**, com ambiente limpo (nenhuma variável da API) e uma pasta temporária própria, apagada no final.

**Harness (modo função, estilo LeetCode).** O estudante envia só a função. O juiz monta um programa que lê os argumentos (JSON), converte `list`/`tree` em `ListNode`/`TreeNode`, chama a função e imprime o retorno em JSON depois de um marcador (`\u0001CODELAB_RESULT\u0001`). O que o estudante imprime para depurar é separado do resultado. (`modules/submissions/harness.ts`)

- JS: o harness é concatenado ao código do estudante.
- Python: vai num `harness.py` separado.
- C: vira `harness.c`, que faz `#include "solucao.c"` (o estudante não pode ter `main`).
- Modo `stdio`: o programa lê a entrada padrão e imprime, sem harness.

**Comparação** (`modules/submissions/checker.ts`): no modo função compara JSON com `deepEqual`; no `stdio`, a saída é normalizada (CRLF→LF, tira espaço no fim da linha) e comparada. O desafio pode escolher outro verificador: `exact`, `tolerance` (epsilon 1e-6, para ponto flutuante), `unordered-lines`, `unordered-tokens` ou `custom`.

**Regras do código-fonte** (`source-rules.ts`): um desafio pode proibir ou exigir construções (`forbid`, `require`) ou exigir recursão (`recursion`). Em C, a profundidade real de recursão é medida com `-finstrument-functions`. Se a solução "aceita" mas não cumpre a regra, vira `rule_violation`.

### 1.3 O sandbox (segurança)

Todo código enviado é tratado como **hostil**. Camadas:

- **bubblewrap** (`modules/submissions/sandbox.ts`): `--unshare-all` (sem rede, sem ver outros processos), `--die-with-parent`, `--new-session`, `--cap-drop ALL`, `/usr` somente leitura, `/tmp` em tmpfs, `--clearenv`.
- **seccomp** com filtro BPF próprio (C e Python): nega com `EPERM` uma lista de syscalls perigosas (`ptrace`, `mount`, `unshare`, `setns`, `bpf`, `io_uring_*`, `userfaultfd`, `perf_event_open`…) e recusa chamadas x32.
- **JavaScript**: `unshare` de usuário e rede + `node --permission` (só lê o arquivo da solução, sem escrever, sem processos filhos).
- **Limites reais** (`submissions/submission-evaluation.service.ts`):

| Limite | Valor |
|---|---|
| Tempo por caso | **1.500 ms** (o desafio pode mudar; Python recebe o dobro) |
| Memória | JS: heap de **64 MB**; C e Python: **256 MB** (`prlimit --as`) |
| Saída | **64 KB** de stdout e 64 KB de stderr; passou disso = `runtime_error` |
| Processos / arquivos (C, Python) | `--nproc=1` (sem `fork`), `--nofile=16`, `--fsize=0` (não grava arquivo) |
| Pilha | 64 MB |
| Compilação de C | `prlimit --as=2GB --cpu=20 --fsize=64MB`, timeout de 20 s |

- **No contêiner de produção** (`compose.prod.yaml`): usuário `node`, `cap_drop: ALL`, `no-new-privileges`, sistema de arquivos só leitura, `pids_limit: 512`, `mem_limit: 2g`. Três exceções necessárias ao juiz (`seccomp=unconfined`, `systempaths=unconfined`, `/tmp` com `exec`) estão explicadas em `docs/deploy.md`. O código do estudante continua sob o filtro seccomp do próprio juiz.

Documento de referência: `docs/seguranca-avaliacao.md`.

### 1.4 Vereditos e pontuação

`resolveStatus` (`submission-evaluation.service.ts:834`):

| Veredito | Quando |
|---|---|
| `accepted` | todos os casos passaram |
| `wrong_answer` | a saída não bate |
| `runtime_error` | o caso que falhou deu erro de execução (inclui estourar saída ou memória) |
| `timeout` | o caso que falhou estourou o tempo |
| `compile_error` | erro de compilação (sai antes dos testes) |
| `rule_violation` | quebrou a regra do desafio |
| `internal_error` | falha do juiz, não do estudante |
| `pending` | ainda avaliando |

- **Ordem dos casos:** públicos primeiro, depois os ocultos. O juiz **para no primeiro que falha**, então não dá para "sondar" os casos seguintes.
- **Primeiro caso que falhou:** a resposta traz entrada, saída esperada, saída obtida, stderr e duração. Se o caso for oculto, aparece marcado "(oculto)".
- **"Executar" sem pontuar** (`POST /challenges/:slug/run`): roda só os casos públicos (mais uma entrada própria opcional), não grava submissão e não dá ponto. Limite: 60 a cada 5 min.
- **Pontos:** os `points` do desafio (padrão **80** fácil, **150** médio, **250** difícil). **Reenviar algo já aceito não soma de novo** (só conta se não houver outra submissão `accepted` do mesmo usuário nesse desafio). Quem revela a **solução comentada** ainda pode ser aceito, mas ganha 0 ponto.

### 1.5 Casos de teste e concorrência

- Vêm do catálogo (`database/catalog/*.ts`): em geral **2 públicos e 12+ ocultos** por desafio, no máximo 48 KB cada.
- **Casos gerados** (`submissions/generated-input.ts`): em vez de gravar um vetor de 200 mil números, o caso guarda `{"$gen":"ints","n":200000,"seed":7}` e o juiz expande na hora (geradores: `ints`, `range`, `perm`, `string`, `matrix`, `grid`, `edges`…). A semente é fixa (PRNG determinístico), então a entrada e o gabarito não divergem. Servem para os **casos de complexidade**: uma solução ingênua estoura o tempo. O campo `complexity` do desafio é só informativo.
- **Concorrência:** um semáforo global limita quantas avaliações rodam juntas (`JUDGE_CONCURRENCY`, padrão 4 em produção). O resto espera numa fila em memória.
- **Métricas** (`GET /metrics`, com token): `codelab_judge_running`, `codelab_judge_waiting`, `codelab_submissions_total{language,status}`, `codelab_judge_duration_ms`.

---