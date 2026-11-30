# Atlas AI

### Local-First Personal Intelligence Infrastructure

Atlas AI is an experimental distributed intelligence
system designed to combine local language models,
deterministic computation, persistent memory,
knowledge retrieval and automated reasoning.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Ollama](https://img.shields.io/badge/Inference-Ollama-black)
![Status](https://img.shields.io/badge/Status-Experimental-orange)

## System Architecture

```mermaid
flowchart TD
    A[Agent Interface] --> B[Inference Bridge]
    B --> C[Local Ollama Models]
    A --> D[Intelligence Services]
    D --> E[Memory System]
    D --> F[Semantic Retrieval]
    D --> G[Knowledge Index]
    D --> H[Academic Reasoning]
    D --> I[Filesystem Intelligence]
    D --> J[Deterministic Tools]
    K[Evaluation Engine] --> B
    K --> J
```

## Engineering Components

| Subsystem | Responsibility |
|---|---|
| Inference Bridge | Centralized inference and streaming |
| Benchmark Engine | Multi-model evaluation and comparison |
| Academic Intelligence | Verified reasoning and scheduling |
| Memory System | Persistent memory services |
| Semantic Intelligence | Hybrid information retrieval |
| Knowledge System | Document ingestion and indexing |
| Filesystem Intelligence | Controlled filesystem access |
| Personal Archive | Engineering history processing |

## Engineering Highlights

- Distributed local LLM inference
- Modular Python service architecture
- Deterministic computation and verification
- Intelligent model routing
- Semantic and hybrid search
- Persistent memory infrastructure
- Constraint-based scheduling
- Automated component testing
- Linux service orchestration
- Local-first data processing

## Technology Stack

| Area | Technology |
|---|---|
| Programming | Python |
| Model inference | Ollama |
| Storage | SQLite |
| Retrieval | Embeddings and hybrid search |
| Infrastructure | Linux, WSL, macOS |
| Service management | systemd |
| Version control | Git and GitHub |
| Testing | Automated Python tests |

## Distributed Infrastructure

Atlas separates intelligence services from model inference
across a Linux server and an Apple Silicon inference host.

The architecture is designed to support local processing
without requiring paid cloud inference APIs.

## Development Status

Experimental research and engineering project.

The system investigates local model performance,
reasoning reliability, retrieval quality and
resource-efficient agent architectures.

Independent deployment and end-to-end validation
remain ongoing engineering objectives.

## Privacy

Personal records, conversation histories, credentials,
memory databases and sensitive runtime configurations
are excluded from this showcase.

## Source Code

The engineering source is maintained in a private
version-controlled repository.

This repository presents the project's architecture,
engineering objectives and technical capabilities.

## Agent Orchestration

The expanded Atlas architecture integrates Hermes Agent
with custom intelligence and execution services.

```mermaid
flowchart TD
    U[User] --> A[Hermes Agent]
    A --> R[Intelligent Router]
    R --> D[Deterministic Tools]
    R --> B[Inference Bridge]
    B --> M[Local Ollama Models]
    R --> K[Knowledge MCP]
    K --> S[Hybrid Retrieval]
    S --> I[Knowledge Index]
    S --> P[Persistent Memory]
    R --> V[Academic Intelligence]
    E[Benchmark Engine] --> B
```

### Custom Engineering

- Intelligent request routing
- Executive agent policies
- Deterministic action execution
- Knowledge and academic MCP integration
- Hybrid retrieval and document indexing
- Local model inference and streaming
- Service isolation and operational diagnostics
- Earlier OpenClaw administration tooling

## Custom Model Configurations

| Configuration | Base Model | Context Window |
|---|---|---|
| Atlas Local 8B | Qwen3 | 16K |
| Atlas Local 8B 32K | Qwen3 | 32K |

Both configurations customize existing foundation models
through Ollama. They are not independently trained models.

## Engineering Documentation

The private engineering repository includes:

- 13 system architecture diagrams
- 13 corresponding editable Graphviz files
- 4 architecture decision records
- 9 engineering evaluation documents
- Operational runbooks
- Systemd infrastructure configurations
- Automated component tests
- Model qualification and evaluation tools

## Version Milestones

| Version | Description |
|---|---|
| v0.1 | Consolidated intelligence source baseline |
| v0.2 | Agent orchestration and distributed architecture |

## Third-Party Attribution

Atlas integrates existing technologies including Hermes Agent,
OpenClaw tooling, Ollama and Qwen language models.

Custom contributions focus on orchestration, retrieval,
reasoning, evaluation and infrastructure rather than
development of the underlying foundation models.

## Operational Demonstrations

These demonstrations show Atlas interacting with a
messaging interface and its underlying infrastructure.

| Remote System Monitoring | Model Fallback |
|---|---|
| <img src="screenshots/terminal-monitoring.jpeg" width="320"> | <img src="screenshots/model-fallback.jpeg" width="320"> |

### Remote System Monitoring

Natural-language system inspection through WhatsApp,
including Linux memory utilization and structured
diagnostic responses.

### Hybrid Model Fallback

The agent detects a provider rate limit and selects
a locally configured Ollama model.

This demonstrates fallback selection and notification,
rather than guaranteed successful task completion.

## Runtime Architecture

```mermaid
flowchart TD
    U[WhatsApp] --> H[Hermes Agent Gateway]
    H --> R[Model Router]
    R --> P[Primary Model Provider]
    P -->|Rate Limited| L[Local Ollama Model]
    R --> T[Controlled System Tools]
    R --> K[Knowledge MCP]
    K --> M[Persistent Memory]
    K --> S[Semantic Retrieval]
    T --> I[System Inspection]
    L --> O[Agent Response]
    P --> O
    I --> O
    O --> U
cat >> README.md <<'EOF'

## Operational Demonstrations

These demonstrations show Atlas interacting with a
messaging interface and its underlying infrastructure.

| Remote System Monitoring | Model Fallback |
|---|---|
| <img src="screenshots/terminal-monitoring.jpeg" width="320"> | <img src="screenshots/model-fallback.jpeg" width="320"> |

### Remote System Monitoring

Natural-language system inspection through WhatsApp,
including Linux memory utilization and structured
diagnostic responses.

### Hybrid Model Fallback

The agent detects a provider rate limit and selects
a locally configured Ollama model.

This demonstrates fallback selection and notification,
rather than guaranteed successful task completion.

## Runtime Architecture

```mermaid
flowchart TD
    U[WhatsApp] --> H[Hermes Agent Gateway]
    H --> R[Model Router]
    R --> P[Primary Model Provider]
    P -->|Rate Limited| L[Local Ollama Model]
    R --> T[Controlled System Tools]
    R --> K[Knowledge MCP]
    K --> M[Persistent Memory]
    K --> S[Semantic Retrieval]
    T --> I[System Inspection]
    L --> O[Agent Response]
    P --> O
    I --> O
    O --> U
## 3. Commit and push Atlas AI

After confirming the screenshots are safe to share:

```bash
cd ~/GitHub/atlas-ai-showcase

git add README.md screenshots/terminal-monitoring.jpeg \
screenshots/model-fallback.jpeg

git diff --cached --check &&
gitleaks protect --staged --redact &&
git commit -m "docs: showcase live agent demonstrations and hybrid inference architecture" &&
git push origin main
cd ~/GitHub/etpayrent-showcase

sed -i '/^## Engineering Validation/,$d' README.md

cat >> README.md <<'EOF'
## Engineering Qualification

Validated on November 29, 2026.

| Test Suite | Passed | Failed |
|---|---:|---:|
| Java backend tests | 154 | 0 |
| Postman API assertions | 42 | 0 |
| Authenticated integration checks | 43 | 0 |
| Authenticated browser tests | 5 | 0 |
| Frontend smoke tests | 17 | 0 |
| Accessibility tests | 4 | 0 |
| **Total checks and assertions** | **265** | **0** |

## Performance Engineering

Authenticated property retrieval benchmark using
100 synthetic landlords, 500 properties and 5,000
rental units.

| Concurrent Workers | Requests | Requests/sec | p95 Latency |
|---:|---:|---:|---:|
| 1 | 200 | 62.72 | 28.09 ms |
| 5 | 500 | 134.69 | 80.44 ms |
| 10 | 1000 | 151.27 | 106.11 ms |
| 25 | 1500 | 161.51 | 285.57 ms |
| 50 | 2000 | 165.04 | 558.22 ms |
| 100 | 3000 | 178.83 | 1035.62 ms |

### Results

- 8,200 validated API responses.
- Zero unexpected responses.
- Zero detected property ownership mismatches.
- Peak observed throughput of 178.83 requests/sec.
- The 50-worker stage met the one-second p95 target.
- The 100-worker stage exceeded the latency target.

These results represent an isolated property retrieval
benchmark, not guaranteed production capacity.

## Deployment Engineering

The redesigned application was deployed on
November 29, 2026.

Live application: https://etpayrent.com

The deployment included:

- Versioned Docker release images.
- Production database restoration rehearsal.
- Coordinated database and document backups.
- Backup checksum verification.
- Legacy application preservation.
- Redis-backed authentication infrastructure.
- Production demonstration-mode safeguards.
- Post-deployment HTTP and API verification.

## Development Roadmap

- Payment provider integration.
- Production security hardening.
- Live communication delivery verification.
- Document authorization validation.
- Operational monitoring.
- Pilot customer onboarding.

Payment processing is not currently enabled.
The qualification results do not constitute a
comprehensive external security audit.
