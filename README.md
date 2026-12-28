<div align="center">

# Agents Playbook for Scale

**From a 1-file Mini ChatGPT to a production-ready, cloud-scale Multi-Agent System — built branch by branch.**

[![Branch](https://img.shields.io/badge/branch-09--advanced--harness-2563eb?style=for-the-badge&logo=git&logoColor=white)](https://github.com/YODHAA/agents-playbook-for-scale/tree/09-advanced-harness)
[![Python](https://img.shields.io/badge/Python-3.11+-3776ab?style=for-the-badge&logo=python&logoColor=white)](pyproject.toml)
[![uv](https://img.shields.io/badge/uv-managed-de5fe9?style=for-the-badge)](https://docs.astral.sh/uv/)
[![Offline Ready](https://img.shields.io/badge/Offline%20Mode-MODEL%3Dfake-16a34a?style=for-the-badge)](#quick-start)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)](LICENSE)

[⬅️ Prev: `08-tracing-and-evals`](https://github.com/YODHAA/agents-playbook-for-scale/tree/08-tracing-and-evals) · [🔍 Diff vs Prev](https://github.com/YODHAA/agents-playbook-for-scale/compare/08-tracing-and-evals...09-advanced-harness) · [🏠 `main`](https://github.com/YODHAA/agents-playbook-for-scale/tree/main) · [Next: `10-aws-ready` ➡️](https://github.com/YODHAA/agents-playbook-for-scale/tree/10-aws-ready)

</div>

---

> **📍 You are on Stage 09: `09-advanced-harness` — Advanced Production Harness**
>
> `█████████░` **90%** (Stage 09/10)
>
> - **What this branch adds:** Full service API, ports & adapters architecture, Postgres persistence, rate limiting, structured logging, and containers
> - **Core takeaway:** Production-grade High-Level Design (HLD) and Low-Level Design (LLD) for scaling agents
> - **Step guide:** [`docs/steps/09-advanced-harness.md`](docs/steps/09-advanced-harness.md)
> - **Key files to inspect:** [`docs/HLD.md`](docs/HLD.md), [`docs/LLD.md`](docs/LLD.md), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
> - **Try it:** Explore `docs/HLD.md` and `docs/LLD.md`, and run the test suite with `uv run pytest -q`.
- **See exact changes from previous stage:** `git diff 08-tracing-and-evals 09-advanced-harness` ([view on GitHub](https://github.com/YODHAA/agents-playbook-for-scale/compare/08-tracing-and-evals...09-advanced-harness))

---

## Architecture Progression

Each branch adds **one production layer** on top of the previous one. Click any branch in the roadmap below to jump straight into its code or inspect the exact diff.

```mermaid
flowchart LR
    S01["01 · Mini ChatGPT"] --> S02["02 · Agent & Tools"]
    S02 --> S03["03 · MCP Servers"]
    S03 --> S04["04 · Middleware Harness"]
    S04 --> S05["05 · Memory"]
    S05 --> S06["06 · Guardrails & HITL"]
    S06 --> S07["07 · Multi-Agent"]
    S07 --> S08["08 · Tracing & Evals"]
    S08 --> S09["09 · Prod Service"]
    S09 --> S10["10 · AWS Ready"]
    style S09 fill:#2563eb,stroke:#1e40af,stroke-width:3px,color:#ffffff
```

The demo application is the **CreateHQ Assistant** — an internal assistant for employees of CreateHQ that answers company policy questions, searches the web, looks up colleagues via MCP, performs calculations, remembers preferences across sessions, and sends emails with human-in-the-loop approval.

---

## Interactive Branch Roadmap

| Stage | Branch | What It Adds | Key Takeaway | Diff |
|:---:|---|---|---|:---:|
| **01** | [`01-mini-chatgpt`](https://github.com/YODHAA/agents-playbook-for-scale/tree/01-mini-chatgpt) | Setup, single model call per turn, token streaming, swappable providers (OpenAI, Anthropic, OpenRouter, or offline `fake`) | What a chatbot really is; treating the LLM as a swappable dependency | *(start)* |
| **02** | [`02-agent-and-tools`](https://github.com/YODHAA/agents-playbook-for-scale/tree/02-agent-and-tools) | `create_agent`, tool calling (company docs search, calculator), and user context | The agent loop: the model decides when to act, your code executes the tools | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/01-mini-chatgpt...02-agent-and-tools) |
| **03** | [`03-mcp-connections`](https://github.com/YODHAA/agents-playbook-for-scale/tree/03-mcp-connections) | Real MCP servers: Tavily web search, company people directory, time, and web page fetch | Tools served by external programs via Model Context Protocol; adapters and graceful degradation | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/02-agent-and-tools...03-mcp-connections) |
| **04** | [`04-harness-middleware`](https://github.com/YODHAA/agents-playbook-for-scale/tree/04-harness-middleware) | Call limits, retries, fallback model, tool error handling, PII redaction, policy hook, context editing, summarization, dynamic tool selection | The agent harness: deterministic rules in code wrapping every model and tool call | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/03-mcp-connections...04-harness-middleware) |
| **05** | [`05-memory`](https://github.com/YODHAA/agents-playbook-for-scale/tree/05-memory) | SQLite conversation persistence, automatic & tool-driven long-term memory across sessions, and an in-app memory panel | Short-term thread state vs. long-term user memory that survives restarts | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/04-harness-middleware...05-memory) |
| **06** | [`06-guardrails-and-approval`](https://github.com/YODHAA/agents-playbook-for-scale/tree/06-guardrails-and-approval) | Input & output guardrails driven by a decision model, risky-tool screening, and human-in-the-loop approval for emails | Guardrails as thresholded decisions; pausing execution for human approval on high-impact actions | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/05-memory...06-guardrails-and-approval) |
| **07** | [`07-multi-agent`](https://github.com/YODHAA/agents-playbook-for-scale/tree/07-multi-agent) | Supervisor agent delegating to docs, web, and people specialists, to-do planning, and model routing | When and how to split work across specialized sub-agents without losing control | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/06-guardrails-and-approval...07-multi-agent) |
| **08** | [`08-tracing-and-evals`](https://github.com/YODHAA/agents-playbook-for-scale/tree/08-tracing-and-evals) *(default `main`)* | Langfuse tracing, an in-app trace inspector panel, and a golden evaluation dataset with an LLM judge (`pass^k`) | Production observability and proving reliability with automated evaluations | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/07-multi-agent...08-tracing-and-evals) |
| **09** | 👉 [`09-advanced-harness`](https://github.com/YODHAA/agents-playbook-for-scale/tree/09-advanced-harness) | Full service API, ports & adapters architecture, Postgres persistence, rate limiting, structured logging, and containers | Production-grade High-Level Design (HLD) and Low-Level Design (LLD) for scaling agents | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/08-tracing-and-evals...09-advanced-harness) |
| **10** | [`10-aws-ready`](https://github.com/YODHAA/agents-playbook-for-scale/tree/10-aws-ready) | Amazon Bedrock, Aurora Postgres, S3, Secrets Manager, ECS Fargate, CloudWatch, and AWS CDK Infrastructure as Code | Mapping a multi-agent harness architecture onto production AWS cloud primitives | [diff](https://github.com/YODHAA/agents-playbook-for-scale/compare/09-advanced-harness...10-aws-ready) |

> **Tip:** Because every branch builds incrementally on the previous one, the diff between two adjacent branches *is* the lesson:
> ```bash
> git diff 03-mcp-connections 04-harness-middleware
> ```

---

<a id="quick-start"></a>
<details open>
<summary><h2>⚡ Quick Start (Run in 60 Seconds — Works Offline Without API Keys)</h2></summary>

### 1. Prerequisites
Install [`uv`](https://docs.astral.sh/uv/getting-started/installation/) (fast Python package & virtualenv manager).

### 2. Clone & Sync
```bash
git clone https://github.com/YODHAA/agents-playbook-for-scale.git
cd agents-playbook-for-scale
git checkout 09-advanced-harness
uv sync
```

### 3. Configure Environment (Keys Stay Local & Ignored)
```bash
cp .env.example .env
```
- **Zero-key offline mode (default):** Keep `MODEL=fake` in `.env` — everything runs locally, fast, and free.
- **Live LLM mode:** Set `MODEL` and your provider API key in `.env` (see the provider matrix below). `.env` is listed in [`.gitignore`](.gitignore) so keys are never committed.

### 4. Verify, Run & Test
```bash
# Verify environment setup
uv run python scripts/check_setup.py

# Launch the interactive Streamlit app
uv run streamlit run app.py

# Run the test suite
uv run pytest -q
```

### 5. Move to Another Stage
```bash
git checkout 02-agent-and-tools && uv sync
```

</details>

---

<details>
<summary><h2>🔑 Model Provider Matrix (.env Configuration)</h2></summary>

| Provider | `.env` Settings | Where to Get a Key |
|---|---|---|
| **Offline (No Key)** | `MODEL=fake` | None required |
| **Anthropic** | `MODEL=anthropic:claude-haiku-4-5` + `ANTHROPIC_API_KEY=...` | [console.anthropic.com](https://console.anthropic.com) |
| **OpenAI** | `MODEL=openai:<model-id>` + `OPENAI_API_KEY=...` | [platform.openai.com](https://platform.openai.com) |
| **OpenRouter** | `MODEL=openrouter:<provider>/<model-id>` + `OPENROUTER_API_KEY=...` | [openrouter.ai](https://openrouter.ai) |

> Always copy exact model IDs from your provider's documentation. Never commit `.env` or real API keys to Git.

</details>

---

<details>
<summary><h2>🧪 Hands-On Lab Scripts (<code>learn/</code>)</h2></summary>

Run these minimal, self-contained scripts to study each concept in isolation:

- [`learn/01_chatbot.py`](learn/01_chatbot.py) — `uv run python learn/01_chatbot.py`
- [`learn/02_tool_by_hand.py`](learn/02_tool_by_hand.py) — `uv run python learn/02_tool_by_hand.py`
- [`learn/03_agent_loop.py`](learn/03_agent_loop.py) — `uv run python learn/03_agent_loop.py`
- [`learn/04_middleware.py`](learn/04_middleware.py) — `uv run python learn/04_middleware.py`
- [`learn/05_memory.py`](learn/05_memory.py) — `uv run python learn/05_memory.py`
- [`learn/06_approval.py`](learn/06_approval.py) — `uv run python learn/06_approval.py`
- [`learn/07_subagent.py`](learn/07_subagent.py) — `uv run python learn/07_subagent.py`
- [`learn/08_mcp.py`](learn/08_mcp.py) — `uv run python learn/08_mcp.py`
- [`learn/09_evals.py`](learn/09_evals.py) — `uv run python learn/09_evals.py`

</details>

---

<details>
<summary><h2>📚 Architecture & Step-by-Step Documentation</h2></summary>

- **[System Architecture Overview](docs/ARCHITECTURE.md)** *(in this branch)*
- **[High-Level Design (HLD)](docs/HLD.md)** *(in this branch)*
- **[Low-Level Design (LLD)](docs/LLD.md)** *(in this branch)*
- **[AWS Cloud Deployment Blueprint](https://github.com/YODHAA/agents-playbook-for-scale/blob/10-aws-ready/docs/AWS.md)** *(on `10-aws-ready`)*

**Step-by-step guides in this branch:**
- [`docs/steps/01-mini-chatgpt.md`](docs/steps/01-mini-chatgpt.md)
- [`docs/steps/02-agent-and-tools.md`](docs/steps/02-agent-and-tools.md)
- [`docs/steps/03-mcp-connections.md`](docs/steps/03-mcp-connections.md)
- [`docs/steps/04-harness-middleware.md`](docs/steps/04-harness-middleware.md)
- [`docs/steps/05-memory.md`](docs/steps/05-memory.md)
- [`docs/steps/06-guardrails-and-approval.md`](docs/steps/06-guardrails-and-approval.md)
- [`docs/steps/07-multi-agent.md`](docs/steps/07-multi-agent.md)
- [`docs/steps/08-tracing-and-evals.md`](docs/steps/08-tracing-and-evals.md)
- [`docs/steps/09-advanced-harness.md`](docs/steps/09-advanced-harness.md)

</details>

---

<details>
<summary><h2>✅ Self-Guided Playbook Checklist</h2></summary>

Track your progress as you work through the playbook:

- [ ] **Stage 01:** Run `01-mini-chatgpt` with `MODEL=fake` and swap in a live provider
- [ ] **Stage 02:** Inspect the agent tool-calling loop in `02-agent-and-tools`
- [ ] **Stage 03:** Connect external MCP servers in `03-mcp-connections`
- [ ] **Stage 04:** Trigger retries, PII redaction, and policy hooks in `04-harness-middleware`
- [ ] **Stage 05:** Verify SQLite persistence and cross-session memory in `05-memory`
- [ ] **Stage 06:** Test input/output guardrails and human email approval in `06-guardrails-and-approval`
- [ ] **Stage 07:** Watch the supervisor delegate to specialists in `07-multi-agent`
- [ ] **Stage 08:** Inspect traces and run the LLM-judge eval suite in `08-tracing-and-evals`
- [ ] **Stage 09:** Study the production service API, ports & adapters, and Postgres design in `09-advanced-harness`
- [ ] **Stage 10:** Review the AWS CDK stack (`Bedrock`, `Aurora`, `ECS Fargate`) in `10-aws-ready`

</details>

---

<div align="center">

[⬅️ Prev: `08-tracing-and-evals`](https://github.com/YODHAA/agents-playbook-for-scale/tree/08-tracing-and-evals) · [🔍 Diff vs Prev](https://github.com/YODHAA/agents-playbook-for-scale/compare/08-tracing-and-evals...09-advanced-harness) · [🏠 `main`](https://github.com/YODHAA/agents-playbook-for-scale/tree/main) · [Next: `10-aws-ready` ➡️](https://github.com/YODHAA/agents-playbook-for-scale/tree/10-aws-ready)

MIT License · Built for learning and scaling multi-agent systems.

</div>
