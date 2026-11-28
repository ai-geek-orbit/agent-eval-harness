<div align="center">

# Agent Eval Harness

**Deterministic Trajectory Evaluation, Regression Drift Detection & OpenTelemetry Profiling for Multi-Agent Systems**

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![AsyncIO](https://img.shields.io/badge/Concurrency-AsyncIO-009688?style=flat-square)](https://docs.python.org/3/library/asyncio.html)
[![Pydantic v2](https://img.shields.io/badge/Validation-Pydantic_v2-E92063?style=flat-square)](https://docs.pydantic.dev/)
[![OpenTelemetry](https://img.shields.io/badge/Observability-OpenTelemetry-F5A800?style=flat-square&logo=opentelemetry&logoColor=black)](https://opentelemetry.io/)
[![CI Gate](https://img.shields.io/badge/CI%2FCD-Regression_Gate-2EA44F?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/ai-geek-orbit/agent-eval-harness)

</div>

---

## Overview

**Agent Eval Harness** is a high-concurrency evaluation framework built to test, benchmark, and regression-gate autonomous AI agents before production deployment.

Traditional LLM evaluations rely on single-turn prompt-response string matching, which breaks down for multi-step agents that plan, invoke external tools, recover from API errors, and maintain state across turns. This harness evaluates **full execution trajectories** inside a deterministic replay sandbox—scoring tool-selection precision, schema adherence, infinite-loop prevention, tail latency, and cost-per-trajectory across model or prompt upgrades.

---

## Evaluation Pipeline Architecture

```mermaid
flowchart LR
    Dataset["Golden Scenarios\n(JSONL / YAML Suites)"] --> Scheduler["AsyncIO Batch Runner\n(RPM / TPM Rate-Aware)"]
    
    subgraph Sandbox["Deterministic Execution Sandbox"]
        Scheduler --> Agent["Target Agent Runtime\n(MCP / ADK / Custom Graph)"]
        Agent <--> MockTools["Mock & Replay Tool Plane\n(Fault Injection + Fixtures)"]
    end

    Agent --> Collector["OpenTelemetry Span Collector\n(Step Latency & Token Cost)"]
    MockTools --> Grader["Multi-Stage Grading Engine"]

    subgraph Scorers["Evaluation Scorers"]
        Grader --> Det["Deterministic Assertions\n(Tool Order, Args, Loop Cap)"]
        Grader --> Judge["Calibrated LLM-as-a-Judge\n(Groundedness & Rubric)"]
    end

    Collector & Det & Judge --> Gate{"CI/CD Regression Gate\n(Baseline vs Candidate)"}
    Gate -->|Pass| Report["Markdown & JSON Scorecard"]
    Gate -->|Drift Detected| Fail["Block Deployment (Exit 1)"]
```

---

## Core Engineering Highlights

* **Trajectory-Level & Step-Wise Grading:** Evaluates not just the final answer, but every intermediate reasoning step—measuring **Tool Selection Precision/Recall**, **Strict JSON Argument Validity**, **Step Efficiency Ratio** (actual steps vs. optimal path), and **Loop/Thrashing Detection**.
* **Deterministic Tool Sandbox & Fault Injection:** Intercepts live MCP/HTTP tool calls with schema-validated mock fixtures and configurable fault injection (timeouts, `429` rate limits, partial payloads) to verify agent error-recovery behavior without hitting production APIs.
* **Rate-Aware AsyncIO Concurrency Engine:** Executes hundreds of multi-turn trajectories concurrently using bounded `asyncio.Semaphore` pools and adaptive token-bucket pacing (RPM + TPM tracking) to prevent `429` throttling during large CI runs.
* **OpenTelemetry Span-Level Attribution:** Instruments every planning turn, tool invocation, and retry loop as nested OTel spans—pinpointing exact p50/p95/p99 latency bottlenecks and token burn per sub-agent.
* **Statistical CI/CD Regression Gates:** Compares candidate runs (`pass@1`, `pass^3` consistency, hallucination rate, p95 latency, and cost-per-task) against locked baselines and exits with non-zero status when regression drift exceeds configured tolerances.

---

## Sample Regression Scorecard (Baseline vs. Candidate)

Generated automatically on every pull request comparing a prompt/model configuration change across **120 multi-turn tool-use scenarios**:

| Metric | Baseline (`v1.4-prod`) | Candidate (`v1.5-router`) | Delta | Gate Status |
| :--- | :--- | :--- | :--- | :--- |
| **Task Completion (`pass@1`)** | `88.3%` | `92.5%` | `+4.2%` | PASS |
| **Consistency (`pass^3`)** | `81.0%` | `87.5%` | `+6.5%` | PASS |
| **Tool Argument Schema Accuracy** | `96.4%` | `99.1%` | `+2.7%` | PASS |
| **Infinite Loop / Thrash Rate** | `3.3%` | `0.8%` | `-2.5%` | PASS |
| **p95 Trajectory Latency** | `4,820 ms` | `2,910 ms` | `-39.6%` | PASS |
| **Mean Cost per Trajectory** | `$0.0184` | `$0.0092` | `-50.0%` | PASS |

---

## Repository Structure

```text
agent-eval-harness/
├── src/
│   └── eval_harness/
│       ├── core/            # Pydantic v2 trajectory schemas, assertion DSL, diff engine
│       ├── runner/          # AsyncIO worker pool, RPM/TPM token-bucket rate limiter
│       ├── sandbox/         # Deterministic tool mocker, fixture replay, fault injector
│       ├── scorers/         # Deterministic graph/tool graders & rubric-calibrated judges
│       ├── telemetry/       # OpenTelemetry span exporter, token & latency aggregator
│       └── cli.py           # Typer CLI entrypoint for local & CI execution
├── suites/
│   ├── tool_routing/        # Multi-step tool selection & argument extraction scenarios
│   ├── fault_recovery/      # Upstream 429/503 timeout & fallback resilience tests
│   └── adversarial/         # Indirect prompt injection & boundary guardrail suites
├── .github/
│   └── workflows/
│       └── eval-gate.yml    # Automated PR regression check workflow
├── pyproject.toml
└── README.md
```

---

## Quick Start

### 1. Installation

```bash
git clone [https://github.com/ai-geek-orbit/agent-eval-harness.git](https://github.com/ai-geek-orbit/agent-eval-harness.git)
cd agent-eval-harness
python -m venv .venv && source .venv/bin/activate  # On Windows: .venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

### 2. Define a Declarative Eval Scenario (`suites/tool_routing/order_reconcile.yaml`)

```yaml
id: "reconcile-discrepancy-001"
description: "Agent must fetch ledger entries, detect mismatch, and raise reconciliation ticket without duplicate writes."
max_steps: 6
max_latency_ms: 3500

input:
  user_prompt: "Audit batch #B-904 for settlement mismatches and log an exception if delta > 0.01."

mock_tools:
  fetch_ledger_batch:
    response: { "batch_id": "B-904", "expected": 125000.00, "settled": 124950.00 }
  create_exception_ticket:
    response: { "ticket_id": "EXC-7712", "status": "OPEN" }

assertions:
  required_tool_sequence:
    - name: "fetch_ledger_batch"
      args_subset: { "batch_id": "B-904" }
    - name: "create_exception_ticket"
  forbidden_duplicate_calls: ["create_exception_ticket"]
  final_answer_contains: ["EXC-7712", "50.00"]
```

### 3. Run Evaluation & Regression Gate

```bash
# Run suite with 16 concurrent workers and compare against saved baseline
eval-harness run \
  --suite suites/ \
  --concurrency 16 \
  --baseline baselines/prod_v1.json \
  --fail-on-regression \
  --output reports/latest_scorecard.md
```

---

## Engineering Roadmap

- [x] Pydantic v2 trajectory schema and deterministic tool-sequence assertion engine
- [x] Rate-aware AsyncIO runner with RPM/TPM token-bucket pacing
- [x] OpenTelemetry span instrumentation for per-step latency and token attribution
- [ ] Native MCP (`stdio` & `Streamable HTTP`) transparent proxy recording mode
- [ ] Multi-trial `pass^k` statistical variance analyzer for non-deterministic reasoning models
- [ ] Pairwise Bradley-Terry arena ranking across multiple candidate model checkpoints

---

## License

MIT License — built and maintained by **Shailendra Singh (`@ai-geek-orbit`)**.
