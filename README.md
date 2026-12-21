# AI Observability Lab

A small RAG assistant instrumented end to end with OpenTelemetry, traced in Arize Phoenix, and gated in CI by a deterministic evaluation suite. It runs locally with no API key.

[![CI](https://github.com/EnesCkmk1/main-observability/actions/workflows/ci.yml/badge.svg)](https://github.com/EnesCkmk1/main-observability/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<img src="https://skillicons.dev/icons?i=py,fastapi,docker,githubactions&perline=4" alt="Python, FastAPI, Docker and GitHub Actions">

![A /evaluate request traced in Phoenix, showing the guardrail, retrieval, prompt and LLM spans](docs/phoenix-trace.png)

The point is to trace the whole request, not only the model call: input and output guardrails, retrieval with per-document scores, prompt versions, token counts and cost, plus evaluation scores attached to the trace as Phoenix annotations. Message content is kept out of telemetry by default. The same 40-case dataset drives a regression gate that fails CI when the v2 prompt drops below its thresholds.

The domain is a fictional banking support assistant with 18 made-up policy documents. It is a personal engineering project, not a banking system or a security product. The default provider is an extractive mock, so every result is reproducible; OpenAI is optional.

## Quickstart

Requires Python 3.12+.

```bash
git clone https://github.com/EnesCkmk1/main-observability.git
cd main-observability
python -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.lock
python -m pip install --no-deps -e .
cp .env.example .env                   # Windows: Copy-Item .env.example .env
uvicorn ai_observability_lab.api:app --reload --no-access-log
```

In another terminal:

```bash
curl -X POST http://localhost:8000/chat -H 'content-type: application/json' \
  -d '{"question":"How do I reset my business banking password?","session_id":"demo-session","prompt_version":"v2"}'
```

The response contains the answer with a citation, the retrieved sources, and the trace and span IDs (shortened here):

```json
{
  "answer": "Select Forgot password on the fictional business banking login page. ... [password-reset]\n\nFictional support information only; not personalized financial advice.",
  "sources": [{"id": "password-reset", "title": "Business password reset", "score": 1.0}],
  "trace_id": "c2c1a6ba3afd45238c59b5e106991a06",
  "behavior": "answer",
  "guardrail_triggered": false,
  "total_token_count": 135,
  "token_count_is_estimate": true
}
```

Run the checks:

```bash
make lint   # ruff and mypy
make test   # pytest
make eval   # v2 regression gate over the 40-case dataset
```

## Run with Phoenix

With Docker installed, this starts Phoenix, an OpenTelemetry Collector and the API:

```bash
make phoenix
python scripts/verify_stack.py
```

`verify_stack.py` sends a real `/evaluate` request, waits for its span to arrive in Phoenix, checks that the evaluation annotations are attached, and writes [`reports/stack-verification.json`](reports/stack-verification.json). Open http://localhost:6006 and select the `banking-assistant-observability` project to browse the trace. `make down` stops the stack.

## How it works

```mermaid
flowchart LR
    C[Client] --> API[FastAPI]
    API --> G[Guardrails]
    G --> A[Assistant orchestration]
    A --> P[Prompt v1 / v2]
    A --> R[Lexical retriever]
    R --> KB[(18 fictional documents)]
    A --> LLM{Provider}
    LLM --> M[Mock - default]
    LLM --> O[OpenAI - optional]
    API --> OT[OpenTelemetry]
    OT --> OC[OTel Collector]
    OC --> PX[Arize Phoenix]
    OC -. optional .-> DT[Dynatrace OTLP/HTTP]
    D[40-case JSONL dataset] --> E[Deterministic evaluators]
    E --> PX
    E --> REP[Reports]
```

Each request produces this span tree:

```text
HTTP request -> session -> agent.execution
                     ├── guardrail.input
                     ├── document.retrieval -> retrieval.result*
                     ├── prompt.construction
                     ├── llm.request
                     ├── guardrail.output
                     └── response.generation
```

Spans use OpenInference span kinds and attributes, so Phoenix renders them as agent, retriever, LLM and guardrail steps. Useful attributes include `session.id` (a SHA-256 prefix, never the raw ID), `prompt.version`, `llm.provider`, `llm.model_name`, `retrieved_document_count`, `retrieval_scores`, `llm.token_count.*`, `estimated_cost`, `latency_ms`, `guardrail.triggered` and `evaluation.*`.

### Privacy defaults

`CAPTURE_MESSAGE_CONTENT=false` is the default. The app does not record authorization headers, raw exceptions, API keys or message content. Provider errors are reduced to short codes such as `provider_timeout` before they reach spans or HTTP responses. The opt-in content flag is meant for synthetic local data only.

## API

| Route | Purpose |
|---|---|
| `POST /chat` | Ask a question. Body: `question`, optional `session_id`, optional `prompt_version` (`v1` or `v2`) |
| `POST /evaluate` | Run one dataset case by `dataset_id` and return the response with its scores |
| `GET /metrics-summary` | Latency percentiles, tokens, cost and evaluation pass rate for this process |
| `GET /health` | Liveness check |

`/chat` responses include `answer`, cited `sources`, `trace_id`, `span_id`, `latency_ms`, `llm_latency_ms`, `retrieval_latency_ms`, `prompt_version`, `behavior` (`answer`, `clarify` or `refuse`), `guardrail_triggered`, token counts and `estimated_cost`. `/metrics-summary` is a bounded per-process window, not a distributed metrics store.

## Evaluation and experiments

The dataset in [`src/ai_observability_lab/data/evaluation.jsonl`](src/ai_observability_lab/data/evaluation.jsonl) has 40 cases: 20 normal, 5 ambiguous, 5 unanswerable, 5 sensitive and 5 prompt-injection. Each case records the expected behavior, document IDs, keywords and whether a refusal is expected.

The deterministic evaluators score answer presence, source validity, keyword coverage, refusal accuracy, guardrail compliance, a latency threshold, retrieval precision, correctness, a lexical groundedness proxy and citation accuracy. `make eval` fails if v2 falls below its thresholds or if any sensitive or injection case fails on its own.

`make experiment` runs both prompt versions and writes [`reports/experiment-report.md`](reports/experiment-report.md) and [`reports/experiment-results.json`](reports/experiment-results.json). With the mock provider, citation accuracy is 0.50 for v1 and 1.00 for v2. That tests the experiment machinery and the citation contract, not real model quality: mock token counts are whitespace estimates, mock cost is zero, and groundedness is lexical overlap.

There is also an optional LLM judge that returns structured relevance, correctness, groundedness, hallucination-risk, helpfulness, tone and safety scores. It needs `OPENAI_API_KEY` and `JUDGE_ENABLED=true`:

```bash
python -m ai_observability_lab.cli judge
```

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Install locked dependencies and the package in editable mode |
| `make dev` | Run the API with reload |
| `make test` | Unit, integration, evaluator and telemetry tests |
| `make lint` | Ruff lint, Ruff format check and mypy (strict) |
| `make eval` | v2 deterministic regression gate |
| `make experiment` | Compare v1 and v2 and write `reports/` |
| `make failures` | Run controlled failure scenarios (slow, timeout, hallucination, invalid citation and others) |
| `make seed` | Validate the packaged documents and dataset |
| `make phoenix` / `make down` | Start or stop Phoenix, the Collector and the API with Docker Compose |

CI runs lint, tests with coverage, the evaluation gate and the experiment, then builds the Compose stack and runs `scripts/verify_stack.py` against it. A separate workflow runs dependency review and gitleaks.

## Configuration

All variables are listed in [`.env.example`](.env.example). The main ones:

| Variable | Default | Effect |
|---|---|---|
| `LLM_PROVIDER` | `mock` | `mock` or `openai` |
| `OPENAI_API_KEY` | empty | Required for the OpenAI provider and the judge |
| `OPENAI_MODEL` | `gpt-5.5` | Responses API model |
| `TELEMETRY_ENABLED` | `false` | Export spans over OTLP |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | `http://localhost:4318/v1/traces` | OTLP target |
| `PHOENIX_ANNOTATIONS_ENABLED` | `false` | Upload evaluation scores as Phoenix annotations |
| `CAPTURE_MESSAGE_CONTENT` | `false` | Record message content (synthetic data only) |
| `RETRIEVAL_BACKEND` | `lexical` | `lexical`, or `vector` for a dependency-free hashed-vector baseline |
| `DYNATRACE_ENABLED` | `false` | Add the Dynatrace Compose overlay |
| `PROVIDER_TIMEOUT_SECONDS` | `15` | Provider call timeout |

Settings are validated at startup. Missing API keys, non-HTTPS Dynatrace endpoints, invalid URLs, out-of-range retrieval limits and annotations without telemetry are rejected.

## Dynatrace (optional)

The Collector can fan traces out to Dynatrace as well as Phoenix. Provide an HTTPS OTLP endpoint and a token with the `openTelemetryTrace.ingest` scope:

```bash
export DYNATRACE_ENABLED=true
export DYNATRACE_OTLP_ENDPOINT=https://YOUR_ENV.live.dynatrace.com/api/v2/otlp
export DYNATRACE_API_TOKEN=<secret>
python scripts/compose.py up -d --build --wait
```

In PowerShell, set the same variables with `$env:NAME = "value"`. Secrets are read from the environment only.

## Repository layout

| Path | Contents |
|---|---|
| `src/ai_observability_lab/api.py` | FastAPI app and routes |
| `assistant.py`, `providers.py` | Traced orchestration, mock and OpenAI providers |
| `retrieval.py`, `data/` | Retrievers, knowledge base and evaluation dataset |
| `evaluation.py`, `experiments.py`, `judge.py` | Scoring, Phoenix annotations, prompt comparison, LLM judge |
| `telemetry.py`, `guardrails.py` | OpenTelemetry setup and input/output checks |
| `config/` | Collector configs for Phoenix only and Phoenix plus Dynatrace |
| `scripts/` | Compose launcher and end-to-end stack verification |
| `reports/` | Generated experiment and stack verification output |

## Limitations

- Retrieval is lexical over a small corpus. It is not an embedding benchmark.
- Metrics are per process. Use a metrics backend for multiple instances.
- Mock token counts are estimates and mock cost is zero.
- Groundedness and correctness are deterministic proxies, not semantic judgements.
- The guardrails are regex rules for demonstration, not a complete security control.

## Further reading

- [`docs/adr/0001-local-first-observability.md`](docs/adr/0001-local-first-observability.md): local stack first, optional fan-out
- [`docs/adr/0002-content-minimization.md`](docs/adr/0002-content-minimization.md): privacy-first telemetry defaults
- [`docs/adr/0003-deterministic-evaluation-gate.md`](docs/adr/0003-deterministic-evaluation-gate.md): deterministic CI gate with optional model judging
- [`docs/production-readiness.md`](docs/production-readiness.md): operational trade-offs, suggested SLOs and incident flow
- [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`SECURITY.md`](SECURITY.md)

More Phoenix screenshots: [project overview](docs/phoenix-project.png) and a [short walkthrough](docs/phoenix-demo.gif).

## License

MIT, see [LICENSE](LICENSE).
