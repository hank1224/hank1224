<div align="center">

# 陳澔恩 Hao-En (Hank) Chen

**AI / 軟體工程師 · VLM 系統與 AI 輔助開發 · 平台工程 · 半導體應用**

臺科大智慧製造碩士（GPA 4.15/4.3）· **IEEE SMC 2026** 論文錄取 · **UC Berkeley / USC** 交換研究 · 求職中（台北）

[![LinkedIn](https://img.shields.io/badge/LinkedIn-hank1224-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hank1224) [![ORCID](https://img.shields.io/badge/ORCID-0009--0006--8748--2744-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-8748-2744) [![Credly](https://img.shields.io/badge/Credly-AWS%20Badges-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/hao-en-chen.678e96ac)

[English](README.md) · **繁體中文**

</div>

---

### 核心代表作

#### 1. 半導體 Datasheet VLM 尺寸擷取系統 — *研華電子產學合作（8 個月 · 私有專案）*
硬體工程師長期必須人工翻閱 30 頁以上的電子元件規格書（Datasheet）抄錄參數。將整份 PDF 直接送進雲端 VLM 雖然能穩定擷取文字欄位（`>90%`），但遇上機械尺寸圖卻只剩約 **80%**——因為整份 PDF 的視覺壓縮會讓細小的尺寸線與公差標註變得模糊。
- **我的解法**：先系統性評測地端 VLM（`≤30B`）、OCR+RAG（`MinerU + PGvector + LangGraph`）與微調 YOLO（1,000 張圖）釐清失效瓶頸，再設計部署於 **GCP Cloud Run** 的兩階段混合管線：地端 **`ColQwen2.5`** 先精準找出尺寸頁，再交給雲端 **`GPT-5` + `Code Interpreter`** 動態裁切放大檢視細節，並以 Pydantic 驗證的 **`Structured Outputs`** 產出可入庫格式。
- **實際成效**：尺寸頁檢索達 **95.36% Recall@2**，跨 5 類元件將尺寸準確率從 **~80% 提升至 97.1%**（ESD 與 Audio 達 **100%**），並將擷取細粒度從 3 個最大值升級為 **9 個基準與正負公差欄位**。

#### 2. VLM 電子封裝圖面高度驗證機制 — *臺科大碩士論文 · IEEE SMC 2026 論文錄取*
[程式碼：TVGHV](https://github.com/hank1224/top-view-grounded-height-verification) · [診斷基準：Diagnostics](https://github.com/hank1224/height-axis-grounding-diagnostics)

即使放大圖片，研華產學的真實案例仍暴露出更深層的 VLM 盲點：模型讀到的數字本身沒錯，卻把錯誤的視圖或軸向當成元件安裝高度——這類錯誤在常見排版下極容易被掩蓋。
- **我的解法**：先建立 75 張受控圖面診斷基準（[Diagnostics](https://github.com/hank1224/height-axis-grounding-diagnostics)，共 900 筆觀測），證實單純旋轉視圖就讓 VLM 高度準確率從 **93.3% 驟降至 62.2%**；接著提出 **TVGHV**（[TVGHV](https://github.com/hank1224/top-view-grounded-height-verification)），先從俯視圖鎖定 PCB 安裝基準面，再由相鄰視圖交叉驗證模型給出的高度答案。
- **實際成效**：在部署篩選評估中成功攔截 **23/25** 筆錯誤答案（**115/120** 筆正確決策），大幅降低錯誤高度寫入 PCB 元件庫的風險。

#### 3. Physical AI 與機器人世界模型規劃 — *UC Berkeley / USC 研究交換（2026/08）*
[程式碼 Repo](https://github.com/hank1224/imagine-act-correct) · [示範影片](https://github.com/hank1224/imagine-act-correct/releases/tag/v0.2.0-reanchoring-demo) · [簡報 PDF](https://github.com/hank1224/imagine-act-correct/blob/main/robot_world_models_physical_ai.pdf)

機器人世界模型能在腦中預演未來以規劃動作，但一旦真實物理環境偏離訓練分佈，純開迴路預測會迅速累積誤差而導致任務失敗。
- **我的解法**：以凍結的動作條件世界模型打造 PushT 閉迴路規劃器（`OBSERVE → IMAGINE → ACT → RE-ANCHOR → REPLAN`），在完全不做線上微調的前提下，持續對齊真實觀測並滾動重新規劃。
- **實際成效**：前瞻規劃將標準環境任務成功率從 **0/8（純反應式）提升至 4/8**；即使執行端方塊轉動慣量突增為訓練時的 **1.5 倍**，閉迴路重定位仍維持 **15/20** 的高成功率。

#### 4. 企業雲端後端與平台技術評估 — *國泰金控實習（1 年 1 個月）*
在高度合規的金融業導入公有雲與生成式 AI 時，團隊必須在「開發效率」與「資安合規、避免廠商綁定」之間做出精準的技術選型。
- **我的解法**：於公有雲開發並部署 **Spring Boot** 服務、實作 **GitHub Copilot Extensions** 企業內部原型與 **OpenFeature / OpenLineage** PoC；並主講企業級 **Thoughtworks Technology Radar** 技術評估報告，涵蓋 LLM 治理與安全（`Langfuse`、`LiteLLM`、`NeMo Guardrails`、自託管 `Continue + Ollama`）、雲原生 IaC（`Pulumi`、`Terragrunt`）、`CloudEvents` 與持續合規（`Merge Queue`、`SBOM / SLSA`）。
- **實際成效**：搭配完整書面技術手冊，向約 **300 位**內部工程師與主管簡報平台工程與 AI 導入建議，獲得高階主管肯定。

---

### 其他產學合作與開源工具

<details>
<summary><strong>產學 AI 專案與可重現工程實踐</strong></summary>

- **其他產學合作**：參與**中華郵政**、**中鼎工程（CTCI）**、**華泰電子（OSE）**等 AI 導入專案；完成 **TSMC 智慧製造學程**。
- **可重現開源工具**：維護 [NTUST-Thesis-Template](https://github.com/hank1224/NTUST-Thesis-Template)，採用 digest-pinned Docker（TeX Live 2025）、自動化編譯邊界與 Log QA 檢查，並透過 GitHub Releases 自動發布 [預覽 PDF](https://github.com/hank1224/NTUST-Thesis-Template/releases/latest/download/ntust-thesis-template-preview.pdf)。

</details>

---

### 核心技術棧

- **AI 與多模態系統**：Python, PyTorch, VLMs (OpenAI / Gemini / Anthropic / Ollama), Visual Document Retrieval (`ColQwen2.5`), Schema-Guided / Structured Outputs, World Models & MPC
- **軟體與平台工程**：Java / Spring Boot, FastAPI, Docker, GCP Cloud Run, GitHub Actions, OpenFeature, `uv` / pytest, AWS & GCP *（AWS Academy Cloud & ML Foundations）*
