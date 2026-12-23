<div align="center">

# Hao-En (Hank) Chen · 陳澔恩

**AI & Software Engineer · VLM Systems · Cloud Backend & Platform · Agentic Dev**<br>
M.S., **NTUST** (GPA 4.15/4.3) · **IEEE SMC '26** · **UC Berkeley / USC** Exchange · Open to Work (Taipei)

[![IEEE Xplore](https://img.shields.io/badge/IEEE_Xplore-SMC_'26-00629B?style=flat-square&logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11788488) [![LinkedIn](https://img.shields.io/badge/LinkedIn-hank1224-0A66C2?style=flat-square)](https://www.linkedin.com/in/hank1224) [![Email](https://img.shields.io/badge/Email-b99837722%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:b99837722@gmail.com) [![ORCID](https://img.shields.io/badge/ORCID-Profile-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-8748-2744) [![Credly](https://img.shields.io/badge/Credly-AWS_Badges-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/hao-en-chen.678e96ac)

**English** · [繁體中文](README_ZH.md)

</div>

## Featured Work

| System / Project | Core Architecture & Stack | Key Impact | Artifacts |
| :--- | :--- | :--- | :--- |
| **Datasheet VLM System**<br><sub>Advantech · 8 mos</sub> | `ColQwen2.5` → `GPT-5` ROI Zoom<br>→ `Pydantic` (`GCP Cloud Run`) | **94.5%** full · **97.1%** dim<br>**95.4%** Recall@2 · **9** fields | <sub>*Private (NDA)*</sub> |
| **TVGHV Verification**<br><sub>M.S. Thesis · **IEEE SMC '26**</sub> | Top-view PCB plane grounding<br>+ 900-obs OOD view benchmark | Caught **23/25** VLM errors<br>**115/120** valid decisions | [IEEE](https://ieeexplore.ieee.org/document/11788488) · [Thesis](https://etheses.lib.ntust.edu.tw/detail/cac9a0a85e07b4be59f195fe895ba8ea/)<br>[Code](https://github.com/hank1224/top-view-grounded-height-verification) · [Bench](https://github.com/hank1224/height-axis-grounding-diagnostics) |
| **Cloud & Platform PoCs**<br><sub>Cathay Financial · 1 yr 1 mo</sub> | `Spring Boot` · `OpenFeature`<br>(`AOP`, `Redis`, `TS`) · `Copilot` | Deploy/release decoupled<br>Briefed **~300** engineers | [Code](https://github.com/hank1224/OpenFeatureDemo)<br>[Tech Radar](https://hank20011224.notion.site/Technology-Radar-vol-30-1babf83c84fd4c089610a01601ab1b63) |
| **Agentic LaTeX System**<br><sub>Open Source · **22 ★**</sub> | `AGENT.md` + `make check` loop<br>+ digest-pinned `Docker` | **22 ★** · **9** theses done<br>in **4 mos** (no LaTeX) | [Repo](https://github.com/hank1224/NTUST-Thesis-Template) · [PDF](https://github.com/hank1224/NTUST-Thesis-Template/releases/latest/download/ntust-thesis-template-preview.pdf)<br>[Threads](https://www.threads.com/share/H_Mlush4z) |
| **World-Model Planner**<br><sub>UC Berkeley / USC · Aug '26</sub> | Frozen-dynamics PushT MPC<br>(`observe → imagine → replan`) | **0/8 → 4/8** nominal rate<br>**15/20** at **1.5×** inertia | [Repo](https://github.com/hank1224/imagine-act-correct) · [Videos](https://github.com/hank1224/imagine-act-correct/releases/tag/v0.2.0-reanchoring-demo)<br>[Slides PDF](https://github.com/hank1224/imagine-act-correct/blob/main/robot_world_models_physical_ai.pdf) |

## Engineering Highlights

### 1. Semiconductor Datasheet VLM Pipeline — *Advantech (2025/06–2026/01)*
- **Bottleneck & Benchmarking**: Whole-PDF VLM calls reliably extracted text specs (**>90%**) across 30+ page datasheets from 100+ vendors, but PDF compression blurred fine mechanical tolerances (**~80%**, early multi-SKU baseline **35%–86%**). Systematically evaluated local VLMs (`≤30B`), OCR+RAG (`MinerU` + `PGvector` + `LangGraph`), and a 1,000-drawing fine-tuned `YOLO` to isolate retrieval vs. resolution bottlenecks.
- **Hybrid Architecture**: Built and deployed a cloud–edge pipeline on `GCP Cloud Run` — on-prem `ColQwen2.5` locates target drawing pages (**95.36% Recall@2**) → `GPT-5` + `Code Interpreter` dynamically crops and zooms ROIs → `Pydantic` validates schema-guided `Structured Outputs` for direct database ingestion.
- **Production Outcome**: Reached **94.5%** full-field accuracy and lifted key dimension accuracy from **~80% to 97.1%** across 5 component families (**100%** on ESD & Audio), expanding extracted granularity from 3 max values to **9 nominal + ±tolerance fields**.

### 2. Geometric VLM Drawing Verification — *M.S. Thesis · IEEE SMC 2026*
[Paper (IEEE Xplore)](https://ieeexplore.ieee.org/document/11788488) · [Full Thesis (NTUST)](https://etheses.lib.ntust.edu.tw/detail/cac9a0a85e07b4be59f195fe895ba8ea/) · [Code: TVGHV](https://github.com/hank1224/top-view-grounded-height-verification) · [Benchmark: Diagnostics](https://github.com/hank1224/height-axis-grounding-diagnostics)

- **Root-Cause Diagnosis**: Built a controlled 15-package, **900-observation** diagnostic dataset revealing that VLMs rely on canonical layout shortcuts rather than 3D orthographic geometry: rotating views off-standard drops height accuracy from **93.3% to 62.2%** (and from **85.0% to 38.9%** under ID-only labels).
- **Auditable Screening Layer**: Designed **TVGHV** to anchor the PCB mounting plane in the top view and cross-verify vertical height axes across adjacent views, turning black-box VLM guesses into explainable accept/reject decisions — intercepting **23 of 25** erroneous answers (**115/120** correct decisions, cutting unflagged errors from 25 down to **2**).

### 3. Cloud Backend & Platform Advisory — *Cathay Financial (2024/02–2025/02)*
[Code: OpenFeatureDemo](https://github.com/hank1224/OpenFeatureDemo) · [Tech Radar vol.30 Playbook (Notion)](https://hank20011224.notion.site/Technology-Radar-vol-30-1babf83c84fd4c089610a01601ab1b63)

- **Backend & Release Decoupling**: Developed and deployed `Spring Boot` services on public cloud, prototyped internal `GitHub Copilot Extensions`, and engineered an end-to-end `OpenFeature` PoC (`Spring AOP` dynamic switching, multi-provider abstraction, `Redis` state management, `TypeScript` dual-end verification) to decouple code deployment from feature release.
- **Enterprise Technology Governance**: Authored technical playbooks and led **Thoughtworks Technology Radar** briefings for **~300 internal engineers and managers** covering LLM governance (`Langfuse`, `LiteLLM`, `NeMo Guardrails`, self-hosted `Continue` + `Ollama`), cloud-native IaC (`Pulumi`, `Terragrunt`, `CloudEvents`), and CI supply-chain compliance (`Merge Queue`, `SBOM / SLSA`).

### 4. Agentic Thesis Workflow & LaTeX Template — *Open Source (22 ★)*
[Repo: NTUST-Thesis-Template](https://github.com/hank1224/NTUST-Thesis-Template) · [Auto-Published Preview PDF](https://github.com/hank1224/NTUST-Thesis-Template/releases/latest/download/ntust-thesis-template-preview.pdf) · [Community Share (Threads)](https://www.threads.com/share/H_Mlush4z)

- **Agent-Native Verification Loop**: Solved Word/AI formatting breakage and cross-OS page-count drift by encapsulating university layout rules in `AGENT.md` (for `Claude Code`, `Antigravity`, and `Codex`) alongside `make check` automated compile-boundary and log QA gates inside a digest-pinned `Docker` (`TeX Live 2025`) environment compatible with `Overleaf`.
- **Team Enablement**: Earned **22 GitHub Stars** and enabled **9 cohort labmates** to deliver formatting-compliant theses within **4 months** without manual LaTeX debugging.

### 5. Closed-Loop Robot World Models — *UC Berkeley / USC (2026/08)*
[Repo: imagine-act-correct](https://github.com/hank1224/imagine-act-correct) · [Demo Videos](https://github.com/hank1224/imagine-act-correct/releases/tag/v0.2.0-reanchoring-demo) · [Presentation PDF](https://github.com/hank1224/imagine-act-correct/blob/main/robot_world_models_physical_ai.pdf)

- **Zero-Finetuning Physical Adaptation**: Built a closed-loop PushT planner (`OBSERVE → IMAGINE → ACT → RE-ANCHOR → REPLAN`) around a frozen action-conditioned dynamics model — lifting nominal completion from **0/8 (reactive) to 4/8** and sustaining **15/20** success when block rotational inertia suddenly shifted to **1.5×** training physics.

## Core Stack & Additional Experience

- **AI & Multimodal Systems**: `Python`, `PyTorch`, VLMs (`OpenAI` / `Gemini` / `Anthropic` / `Ollama`), Visual Document Retrieval (`ColQwen2.5`), `LangGraph`, `PGvector`, Schema-Guided `Structured Outputs` (`Pydantic`), World Models & MPC
- **Backend & Cloud-Native Platform**: `Java`, `Spring Boot` (`Spring AOP`), `FastAPI`, `Redis`, `TypeScript`, `OpenFeature`, `Docker`, `GCP Cloud Run`, `AWS` *(AWS Academy Cloud & ML Foundations)*, `GitHub Actions`
- **Agentic Dev & Platform Governance**: `AGENT.md` Workflows (`Claude Code` / `Codex` / `Antigravity`), `uv`, `pytest`, LLM Observability & Guardrails (`Langfuse`, `LiteLLM`, `NeMo Guardrails`), IaC & Supply-Chain Security (`Pulumi`, `Terragrunt`, `SBOM / SLSA`)
- **Additional Industry & Team Leadership**: AI collaborations with **Chunghwa Post**, **CTCI Corporation**, and **Orient Semiconductor Electronics (OSE)**; completed the **TSMC Intelligent Manufacturing Curriculum**; built a zero-data-retention API broker & onboarding docs ([`SA_ClientCenter`](https://github.com/hank1224/SA_ClientCenter)) coordinating **50 students** across teams to win **1st place** in systems integration.
