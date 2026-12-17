<div align="center">

# Hao-En (Hank) Chen

**AI / Software Engineer · VLM Systems & AI-Assisted Development · Platform Engineering · Semiconductor Applications**

M.S. @ **NTUST** (GPA 4.15/4.3) · **IEEE SMC 2026** Accepted · **UC Berkeley / USC** Exchange · Open to Work (Taipei)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-hank1224-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hank1224) [![ORCID](https://img.shields.io/badge/ORCID-0009--0006--8748--2744-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-8748-2744) [![Credly](https://img.shields.io/badge/Credly-AWS%20Badges-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/hao-en-chen.678e96ac)

**English** · [繁體中文](README_ZH.md)

</div>

---

### Selected Work

#### 1. Semiconductor Datasheet VLM System — *Advantech Industry–Academia Project (8 mos · Private)*
Hardware engineers spend hours manually copying specs from 30+ page electronic component datasheets. Sending entire PDFs to cloud VLMs worked on text (`>90%`), but broke down on mechanical dimension drawings (`~80%`) because whole-PDF compression blurs tiny dimension lines and tolerances.
- **What I built**: Benchmarked local VLMs (`≤30B`), OCR+RAG (`MinerU + PGvector + LangGraph`), and fine-tuned YOLO (`1,000` drawings) to isolate failure modes, then built a two-stage hybrid pipeline deployed on **GCP Cloud Run**: on-prem **`ColQwen2.5`** locates the exact drawing pages first, and cloud **`GPT-5` + `Code Interpreter`** crops/zooms into fine details before outputting Pydantic-validated **`Structured Outputs`**.
- **Outcome**: Located target drawing pages with **95.36% Recall@2** and raised dimension accuracy from **~80% to 97.1%** across 5 component families (reaching **100%** on ESD & Audio), while upgrading extraction from 3 max values to **9 nominal + ±tolerance fields**.

#### 2. VLM Engineering Drawing Verification — *NTUST Master's Thesis · IEEE SMC 2026 Accepted*
[Code: TVGHV](https://github.com/hank1224/top-view-grounded-height-verification) · [Benchmark: Diagnostics](https://github.com/hank1224/height-axis-grounding-diagnostics)

Even after zooming in, real datasheets from the Advantech project exposed a deeper VLM failure: models read a real number off a drawing, yet assign the wrong view or axis as PCB package height—an error hidden by standard layouts.
- **What I built**: First, a controlled 75-drawing diagnostic benchmark ([Diagnostics](https://github.com/hank1224/height-axis-grounding-diagnostics), 900 observations) showing that simply rotating views drops VLM height accuracy from **93.3% to 62.2%**. Second, **TVGHV** ([TVGHV](https://github.com/hank1224/top-view-grounded-height-verification)), a verification layer that anchors the PCB mounting plane from the top view before accepting a predicted height.
- **Outcome**: Caught **23 of 25** wrong VLM answers (**115/120** correct screening decisions), preventing erroneous heights from corrupting PCB component libraries.

#### 3. Physical AI & Robot World Models — *UC Berkeley / USC Research Exchange (Aug 2026)*
[Repo](https://github.com/hank1224/imagine-act-correct) · [Demo Videos](https://github.com/hank1224/imagine-act-correct/releases/tag/v0.2.0-reanchoring-demo) · [Presentation PDF](https://github.com/hank1224/imagine-act-correct/blob/main/robot_world_models_physical_ai.pdf)

A robot world model can imagine future states to choose better actions, but when real-world physics shifts away from its training data, open-loop predictions quickly drift and fail.
- **What I built**: A closed-loop PushT planner (`OBSERVE → IMAGINE → ACT → RE-ANCHOR → REPLAN`) around a frozen action-conditioned dynamics model—continuously re-anchoring to real observations and replanning without any online fine-tuning.
- **Outcome**: Looking ahead lifted nominal task completion from **0/8 (reactive) to 4/8**, and closed-loop re-anchoring kept success at **15/20** even when block rotational inertia was suddenly **1.5× heavier** than trained.

#### 4. Cloud Backend & Enterprise Platform Advisory — *Cathay Financial Holdings Intern (1 yr 1 mo)*
In a heavily regulated financial institution adopting public cloud and generative AI, engineering teams need to evaluate fast-moving tools rigorously—balancing developer velocity against compliance, security, and vendor lock-in.
- **What I built**: Developed and deployed **Spring Boot** services on public cloud, prototyped **GitHub Copilot Extensions** for internal workflows, built hands-on PoCs for **OpenFeature** & **OpenLineage**, and led enterprise **Thoughtworks Technology Radar** briefings covering LLM governance (`Langfuse`, `LiteLLM`, `NeMo Guardrails`, self-hosted `Continue + Ollama`), cloud-native IaC (`Pulumi`, `Terragrunt`), `CloudEvents`, and CI/compliance (`Merge Queue`, `SBOM/SLSA`).
- **Outcome**: Presented actionable platform and AI-adoption recommendations (with written technical playbooks) to **~300 internal engineers and leaders**, earning recognition from senior management.

---

### Additional Collaborations & Open-Source Tooling

<details>
<summary><strong>Industry–Academia Projects & Reproducible Tooling</strong></summary>

- **Other Industry–Academia AI Projects**: Collaborations with **Chunghwa Post**, **CTCI Corporation**, and **Orient Semiconductor Electronics (OSE)**; completed **TSMC Intelligent Manufacturing Curriculum**.
- **Reproducible Open-Source Tooling**: Maintained [NTUST-Thesis-Template](https://github.com/hank1224/NTUST-Thesis-Template) with digest-pinned Docker (TeX Live 2025), automated compile-boundary & log QA checks, and auto-published [Preview PDF](https://github.com/hank1224/NTUST-Thesis-Template/releases/latest/download/ntust-thesis-template-preview.pdf).

</details>

---

### Core Stack

- **AI & Multimodal Systems**: Python, PyTorch, VLMs (OpenAI / Gemini / Anthropic / Ollama), Visual Document Retrieval (`ColQwen2.5`), Schema-Guided / Structured Outputs, World Models & MPC
- **Software & Platform Engineering**: Java / Spring Boot, FastAPI, Docker, GCP Cloud Run, GitHub Actions, OpenFeature, `uv` / pytest, AWS & GCP *(AWS Academy Cloud & ML Foundations)*
