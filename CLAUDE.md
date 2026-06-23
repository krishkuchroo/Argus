# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Argus is a research implementation of an AI-assisted Security Operations Center: a set of independent FastAPI microservices that do ML intrusion detection, local-LLM alert triage, RAG over security knowledge, incident correlation, attack-campaign simulation, and response planning. It is local-first — LLM inference runs through Ollama, vectors through ChromaDB, feedback through PostgreSQL. There is no hosted-LLM dependency.

Read `README.md` for the full status table; it is honest about what is implemented vs. stubbed (firewall/EDR/identity adapters are stubs, `docker-compose/integrated-stack.yml` is stale).

## Commands

```bash
# Tests (pytest.ini is the active config; testpaths=tests)
pip install -r tests/requirements.txt
pytest tests/                               # full suite
pytest tests/unit/                          # one tier (unit|integration|e2e|security|load|browser)
pytest tests/unit/test_ml_inference.py -v   # single file
pytest -k "test_name"                       # single test by name
pytest -m "not requires_ollama"             # skip marker-gated tests (see markers below)
PYTHONIOENCODING=utf-8 python tests/validate_tests.py   # structural validator, no services needed

# Lint / format / type / security (config in pyproject.toml + .pylintrc; line length 120)
black services/ tests/
pylint services/alert-triage/*.py
mypy services/alert-triage/*.py
bandit -r services/

# Per-service unit tests live next to the service, e.g.
pytest services/alert-triage/tests/

# Deploy the full stack (SIEM → AI services → monitoring)
./deploy-ai-soc.sh           # Linux/macOS;  .\deploy-ai-soc.ps1 on Windows
./deploy-ai-soc.sh --stop
```

Pytest markers (gate slow/external tests): `requires_ollama`, `requires_docker`, `requires_gpu`, plus tier markers `unit/integration/e2e/security/load/browser/slow`.

## Running a single service locally

Each service in `services/<name>/` is a self-contained FastAPI app (`main.py`, `config.py`, `models.py`, `requirements.txt`, `Dockerfile`). Run it from inside its own directory:

```bash
cd services/alert-triage && pip install -r requirements.txt && python main.py
```

**Critical import convention:** services use *flat* imports (`from config import settings`, `from models import ...`, `from llm_client import ...`), not package-relative imports. The service only resolves when its own directory is on `sys.path`. That is why:
- Dockerfiles `COPY` the service into `/app` and run from there.
- `tests/conftest.py` inserts each service dir into `sys.path`.
- You must `cd` into the service dir (or replicate the path insertion) to import or run it.

`services/common/` holds shared utilities (`ollama_client`, `metrics`, `security`, `auth`, `logging_config`, `integration`, `pipeline`) and is the one place that uses real package imports (`from .ollama_client import ...`).

## Architecture

Services are wired by HTTP, not by shared process. The data flow (see the Mermaid diagram in README):

```
Wazuh/Suricata/Zeek → wazuh-integration(8002) → alert-triage(8100) ⇄ rag-service(8300)
                                                       ↓
                                                  ml-inference(8500)
alert-triage / wazuh-integration → correlation-engine(8600) ⇄ swarm sim → response-orchestrator(8800)
alert-triage → feedback-service(8400) → retraining → ml-inference (champion/challenger reload)
```

- **Port convention is two-layer.** Inside the container each service listens on `8000`/`8001` (see `uvicorn.run(... port=8000)` and `config.py: port: int = 8000`). Docker Compose remaps these to the external `8xxx` ports in the README's service-URL table (triage 8100, rag 8300, feedback 8400, ml 8500, correlation 8600, rule-gen 8700, orchestrator 8800). Don't "fix" the internal 8000 — it is intentional.
- **Config is per-service Pydantic `BaseSettings` with an env prefix:** `TRIAGE_`, `FEEDBACK_`, `CORRELATION_`, `ORCHESTRATOR_`, etc. All values come from `.env` (copy from `.env.example`). To change a service's behavior, set the prefixed env var, not code defaults.
- **ML feature contract: exactly 77 features**, in the order stored in `models/feature_names.pkl`. The inference API (`ml_training/inference_api.py`) enforces `min_length=77, max_length=77`. Trained artifacts (`random_forest_ids.pkl`, `xgboost_ids.pkl`, `decision_tree_ids.pkl`, `scaler.pkl`, `label_encoder.pkl`, `feature_names.pkl`) live in `models/`. ML training code is in `ml_training/`, separate from the `services/` tree.
- **Correlation engine is the largest/most research-heavy service.** Beyond incident grouping it contains the Monte Carlo swarm simulator (`swarm.py`, `simulator.py`, `archetypes.py`, `defender_archetypes.py`, `follower.py`) and committed experiment outputs under `experiments/`, `experiments_v2/`, `experiments_v3/` plus `paper_draft.md`. Treat those experiment JSON/PNG artifacts as research results, not code to refactor.
- **Compose stacks** are split by concern in `docker-compose/`: `phase1-siem-core.yml` (+ `-windows` variant), `ai-services.yml`, `monitoring-stack.yml`, `phase2-soar-stack.yml`, etc. The deploy scripts orchestrate phase1 → ai-services → monitoring. `AI-SOC-Launcher.py` is a Tkinter GUI wrapper over the same deploy flow.

## Gotchas

- **77 vs 78 features:** the live API and artifacts use **77**, but some older tests/CI snippets still assume 78. Match 77 in new code.
- **CI is not a release gate.** `.github/workflows/ci.yml` wraps nearly every step in `|| true` / `--exit-zero`, so it stays green even on failures. Run linters/tests locally and read the output; don't trust a green check.
- **Two pytest configs exist** (`pytest.ini` and `[tool.pytest.ini_options]` in `pyproject.toml`). `pytest.ini` wins and is the one to edit.
- **`conftest.py` references a `log-summarization` service** that is not present in `services/`; it is a leftover in `sys.path` setup and the CI docker-build matrix.
