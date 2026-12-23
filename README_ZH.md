<div align="center">

# 陳澔恩 · Hao-En (Hank) Chen

**AI 與軟體工程師 · VLM 系統落地 · 雲端平台 · AI Agent 開發**<br>
臺科大碩士畢 (GPA 4.15/4.3) · **IEEE SMC '26** · **UC Berkeley / USC** 交換 · 役畢可立即到職 (台北)

[![IEEE Xplore](https://img.shields.io/badge/IEEE_Xplore-SMC_'26-00629B?style=flat-square&logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11788488) [![LinkedIn](https://img.shields.io/badge/LinkedIn-hank1224-0A66C2?style=flat-square)](https://www.linkedin.com/in/hank1224) [![ORCID](https://img.shields.io/badge/ORCID-Profile-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-8748-2744) [![Credly](https://img.shields.io/badge/Credly-AWS_Badges-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/hao-en-chen.678e96ac)

[← English (GitHub Profile 主頁)](https://github.com/hank1224) · **繁體中文**

</div>

專注於將多模態 AI 系統、雲端後端平台與 Agent 工程工作流實際落地——把複雜的文件與工程圖面轉化為可稽核、可維護的生產系統。

## 核心代表作一覽

<div align="center">

| 系統 / 專案 | 核心架構與技術棧 | 量化落地成效 | 公開產出 |
| :--- | :--- | :--- | :--- |
| **規格書 VLM 解析系統**<br><sub>研華產學合作 · 8 個月</sub> | `ColQwen2.5` → `GPT-5` 放大<br>→ `Pydantic` (`Cloud Run`) | 全欄 **94.5%** · 尺寸 **97.1%**<br>**95.4%** Recall@2 (**9** 欄位) | <sub>*企業私有專案*</sub> |
| **TVGHV 圖面高度驗證**<br><sub>臺科大碩論 · **IEEE SMC '26**</sub> | 俯視圖 PCB 基準面幾何錨定<br>+ 900 筆受控視圖診斷集 | 攔截 **23/25** 筆錯誤高度<br>**115/120** 筆正確篩選決策 | [論文](https://ieeexplore.ieee.org/document/11788488) · [碩論](https://etheses.lib.ntust.edu.tw/detail/cac9a0a85e07b4be59f195fe895ba8ea/)<br>[Code](https://github.com/hank1224/top-view-grounded-height-verification) · [基準](https://github.com/hank1224/height-axis-grounding-diagnostics) |
| **雲端後端與平台驗證**<br><sub>國泰金控實習 · 1 年 1 個月</sub> | `Spring Boot` · `OpenFeature`<br>(`AOP` / `Redis` / `TS`) · `Copilot` | 驗證部署與上線解耦架構<br>向 **~300 位**工程師主講選型 | [Code](https://github.com/hank1224/OpenFeatureDemo)<br>[Radar 簡報](https://hank20011224.notion.site/Technology-Radar-vol-30-1babf83c84fd4c089610a01601ab1b63) |
| **AI 協作論文自動模板**<br><sub>開源工程工具鏈</sub> | `AGENT.md` + `make check` 閉環<br>+ `Docker` 跨系統鎖定環境 | 助 **9 位**同儕於 **4 個月**內<br>免學 LaTeX 完成排錯完稿 | [Repo](https://github.com/hank1224/NTUST-Thesis-Template) · [PDF](https://github.com/hank1224/NTUST-Thesis-Template/releases/latest/download/ntust-thesis-template-preview.pdf)<br>[Threads](https://www.threads.com/share/H_Mlush4z) |
| **閉迴路世界模型規劃**<br><sub>UC Berkeley / USC · '26/08</sub> | 凍結動態模型閉迴路 MPC<br>(觀測 → 預演 → 重定位規劃) | 標準成功率 **0/8 → 4/8**<br>**1.5×** 慣量偏移維持 **15/20** | [Repo](https://github.com/hank1224/imagine-act-correct) · [影片](https://github.com/hank1224/imagine-act-correct/releases/tag/v0.2.0-reanchoring-demo)<br>[簡報 PDF](https://github.com/hank1224/imagine-act-correct/blob/main/robot_world_models_physical_ai.pdf) |

</div>

## 技術棧與其他經歷

- **AI 與多模態**：`Python`, `PyTorch`, VLMs (`OpenAI` / `Gemini` / `Anthropic` / `Ollama`), `ColQwen2.5`, `LangGraph`, `PGvector`, `Pydantic`, World Models & MPC
- **後端與雲端**：`Java`, `Spring Boot` (`AOP`), `FastAPI`, `Redis`, `TypeScript`, `OpenFeature`, `Docker`, `GCP Cloud Run`, `AWS`, `GitHub Actions`
- **Agent 開發與治理**：`AGENT.md` (`Claude Code` / `Codex` / `Antigravity`), `uv`, `pytest`, `Langfuse`, `LiteLLM`, `NeMo Guardrails`, `Pulumi`, `SBOM / SLSA`
- **其他經歷**：參與**中華郵政**、**中鼎工程（CTCI）**、**華泰電子（OSE）** AI 產學專案，完成 **TSMC 智慧製造學程**；建置 [`SA_ClientCenter`](https://github.com/hank1224/SA_ClientCenter) 助 50 人跨組協作奪年級**第一名**。
