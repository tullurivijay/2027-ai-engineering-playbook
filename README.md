# The 2027 AI Engineering Playbook

A practitioner-grade guide, role map, learning roadmap, and production system design reference for engineers building real AI systems—from Python async foundations and agent harnesses to quantized inference, KV-cache offloading, and heterogeneous hardware enablement.

> **Read the full 6,000+ word flagship guide:** [article.md](./article.md)  
> **Companion LinkedIn post:** [linkedin_post.md](./linkedin_post.md)

## Repository Structure

```text
2027-ai-engineering-playbook/
├── README.md              # Overview, prerequisites, setup, checklists & reading list
├── article.md             # Full 6,000+ word 2027 AI Engineering Playbook
├── linkedin_post.md       # Companion LinkedIn post + first-comment template
├── pyproject.toml         # Track-based optional dependencies (uv / pip)
├── CONTRIBUTING.md        # Contribution guidelines
├── LICENSE                # MIT License
└── assets/                # High-res architecture & roadmap diagrams
    ├── role-map-2027.jpg
    ├── roadmap-6-stages.jpg
    ├── system-design-15-concepts.jpg
    └── inference-vs-harness.jpg
```

---

## Visual Architecture Overview

### 1. The 2027 AI Engineering Role Map
![The 2027 AI Engineering Role Map](./assets/role-map-2027.jpg)

### 2. The 6-Stage Roadmap (Inference + Harness Engineering)
![The 6-Stage AI Engineering Roadmap](./assets/roadmap-6-stages.jpg)

### 3. Production AI System Design: 15 Concepts Across 4 Layers
![Production AI System Design](./assets/system-design-15-concepts.jpg)

```mermaid
flowchart TB
    subgraph L3["Layer 3: Control Plane & Elastic Scale"]
        GW["Streaming Gateway & Backpressure (SSE/WS)"]
        LB["KV-Aware Load Balancer & Semantic Cache"]
        AS["Autoscaling & Snapshot Cold-Start Mitigation"]
        SB["Agentic Sandboxing (MicroVMs) & Budget Breakers"]
    end

    subgraph L2["Layer 2: Distributed & Disaggregated Serving"]
        CB["Continuous Batching & OpenAI-Compatible APIs"]
        DS["Disaggregated Prefill & Decode Pools"]
        PAR["GPU / Accelerator Parallelism (TP / PP / DP / EP)"]
    end

    subgraph L1["Layer 1: Compute & Execution Engine"]
        PD["Prefill (Compute-Bound) vs Decode (Memory-BW-Bound)"]
        KV["KV Cache, PagedAttention & Offloading"]
        QT["Quantization (FP8 / INT8 / W4A16 / INT4)"]
        SD["Speculative Decoding"]
        CD["Constrained Decoding (FSM / xgrammar)"]
    end

    subgraph L4["Layer 4: Day-2 Ops & Self-Improvement"]
        OBS["Goodput Observability (TTFT, TPOT, OTel, PMU)"]
        FT["Fault Tolerance, Fallbacks & Shadow Evals"]
        RL["Fine-Tuning & RL Loops (LoRA, DPO, GRPO / verl)"]
    end

    GW --> LB --> SB --> CB
    AS -.-> DS
    CB --> DS --> PAR
    PAR --> PD --> KV --> QT --> SD --> CD
    L1 --> OBS --> FT --> RL
    RL -.-> L1
```

### 4. The Twin Pillars: Harness Engineering vs. Inference Engineering
![Inference Engineering vs Harness Engineering](./assets/inference-vs-harness.jpg)

---

## Prerequisites & Local Setup

Whether you are running on a laptop CPU, an Arm Neoverse cloud VM (AWS Graviton / Azure Cobalt / GCP Axion), or an NVIDIA GPU node, set up a clean, reproducible environment first.

### System Prerequisites
- **OS:** Linux (Ubuntu 22.04/24.04 recommended for inference/kernel tooling), macOS (Apple Silicon), or Windows 11 with **WSL2**.
- **Python:** `3.11` or `3.12`
- **Package Manager:** [`uv`](https://docs.astral.sh/uv/) (fast, deterministic dependency resolution)
- **Containers:** Docker / Docker Compose (for vector DBs, sandboxing, and serving)
- **Git:** `2.40+`

### Step 1: Clone & Bootstrap the Environment

```bash
git clone https://github.com/<your-username>/2027-ai-engineering-playbook.git
cd 2027-ai-engineering-playbook

# Install uv if you don't have it yet (Linux/macOS)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create an isolated Python 3.12 environment
uv venv --python 3.12
source .venv/bin/activate  # On Windows PowerShell: .venv\Scripts\Activate.ps1
```

### Step 2: Install Track-Specific Tooling

Pick the dependency group matching your current stage or target role:

```bash
# Stage 1–4: App, RAG, Agents & Harness Engineering
uv pip install fastapi uvicorn pydantic httpx langgraph mcp qdrant-client chromadb outlines

# Stage 5 (CPU / Edge / Arm / Cross-Platform Inference)
uv pip install onnxruntime-genai llama-cpp-python transformers torch

# Stage 5 (NVIDIA GPU Serving & Quantization) — requires CUDA 12.x
uv pip install vllm sglang torchao

# Stage 6: Evals & Observability
uv pip install opentelemetry-api opentelemetry-sdk langfuse promptfoo
```

### Step 3: Verify Hardware & Runtime

```bash
# Check Python & PyTorch visibility
python -c "import torch; print('PyTorch:', torch.__version__, '| CUDA:', torch.cuda.is_available())"

# Check CPU architecture & SIMD/matrix features (Linux)
lscpu | grep -E "Architecture|Model name|Flags"
```

---

## 2027 Role Readiness Checklists

Pick **one primary track** and **one adjacent track**, then work through the milestones in [article.md](./article.md):

- [ ] **1. AI Application & Context Engineer** — Async SSE streaming, hybrid BM25+dense RAG, cross-encoder reranking, prefix-ordered prompts, constrained JSON.
- [ ] **2. Agentic Systems & Harness Engineer** — Stateful LangGraph/Temporal loop, custom MCP server, context compaction, deterministic test/lint verification.
- [ ] **3. Inference & Model Serving Engineer** — KV-cache math, vLLM/SGLang benchmarking (TTFT/TPOT/goodput), W4A16/FP8 quantization, prefix caching & LMCache offloading.
- [ ] **4. AI Infra & Hardware Enablement Engineer** — Cross-architecture benchmarking (GPU vs. Arm Neoverse vs. x86), `perf`/`nsys` profiling, ONNX Runtime / KleidiAI / oneDNN tuning, NUMA & PCIe checks.
- [ ] **5. AI Eval, Benchmarking & Reliability Engineer** — 50+ real-failure golden dataset, calibrated LLM-as-a-judge, CI/CD eval gates, OpenTelemetry trace correlation.
- [ ] **6. Post-Training, Fine-Tuning & RL Engineer** — Quantified baseline gap, clean LoRA/QLoRA run, verifiable RL (GRPO/`verl`), multi-LoRA serving.
- [ ] **7. AI Security, Safety & Governance Engineer** — Indirect prompt injection repro + architectural fix, microVM sandboxing, egress allowlists, Garak/PyRIT red-team scan.
- [ ] **8. AI Forward Deployed Engineer (FDE)** — 1-page enterprise spec, VPC/air-gapped Docker deployment, operational ROI instrumentation.
- [ ] **9. Physical AI & World Models Engineer** — MuJoCo/Isaac Lab policy loop, LeRobot fine-tuning, edge quantization under control-loop latency budgets.

---

## Core Papers & Blogs Quick Reference

| Topic | Primary Papers | Essential Blogs |
| :--- | :--- | :--- |
| **Inference & Serving** | PagedAttention ([2309.06180](https://arxiv.org/abs/2309.06180)), DistServe ([2401.09670](https://arxiv.org/abs/2401.09670)), Speculative Decoding ([2211.17192](https://arxiv.org/abs/2211.17192)), Megatron-LM ([1909.08053](https://arxiv.org/abs/1909.08053)) | vLLM Blog, LMSYS/SGLang Blog, Hugging Face LLM Speed & Memory |
| **Agents & Harnesses** | ReAct ([2210.03629](https://arxiv.org/abs/2210.03629)), SWE-agent ([2405.15793](https://arxiv.org/abs/2405.15793)), Toolformer ([2302.04761](https://arxiv.org/abs/2302.04761)) | Anthropic Engineering, LangGraph Blog |
| **Post-Training & RL** | LoRA ([2106.09685](https://arxiv.org/abs/2106.09685)), DPO ([2305.18290](https://arxiv.org/abs/2305.18290)), DeepSeek-R1 ([2501.12948](https://arxiv.org/abs/2501.12948)) | Hugging Face TRL, `verl` Docs, Interconnects |
| **Evals & Security** | MT-Bench ([2306.05685](https://arxiv.org/abs/2306.05685)), SWE-bench ([2310.06770](https://arxiv.org/abs/2310.06770)), Indirect Prompt Injection ([2302.12173](https://arxiv.org/abs/2302.12173)) | Hamel Husain, Eugene Yan, Simon Willison |
| **Hardware & Silicon** | FlashAttention-2 ([2307.08691](https://arxiv.org/abs/2307.08691)), Roofline Model | SemiAnalysis, Arm Developer AI Blog, NVIDIA Tech Blog |

---

## Contributing & License
Issues and PRs adding reproducible benchmark scripts, hardware profiles, or evaluation harnesses are welcome. Licensed under MIT.
