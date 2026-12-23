<div align="center">

# 陳澔恩 · Hao-En (Hank) Chen

**AI 與軟體工程師 · VLM 系統落地 · 雲端後端與平台工程 · AI Agent 開發**<br>
臺科大碩士畢 (GPA 4.15/4.3) · **IEEE SMC '26** · **UC Berkeley / USC** 交換 · 役畢可立即到職 (台北)

[![IEEE Xplore](https://img.shields.io/badge/IEEE_Xplore-SMC_'26-00629B?style=flat-square&logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11788488) [![LinkedIn](https://img.shields.io/badge/LinkedIn-hank1224-0A66C2?style=flat-square)](https://www.linkedin.com/in/hank1224) [![Email](https://img.shields.io/badge/Email-b99837722%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:b99837722@gmail.com) [![ORCID](https://img.shields.io/badge/ORCID-Profile-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-8748-2744) [![Credly](https://img.shields.io/badge/Credly-AWS_Badges-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/hao-en-chen.678e96ac)

[← English (GitHub Profile 主頁)](https://github.com/hank1224) · **繁體中文**

</div>

## 核心代表作一覽

| 系統 / 專案 | 核心架構與技術棧 | 量化落地成效 | 公開產出 |
| :--- | :--- | :--- | :--- |
| **規格書 VLM 解析系統**<br><sub>研華產學合作 · 8 個月</sub> | `ColQwen2.5` → `GPT-5` 放大<br>→ `Pydantic` (`Cloud Run`) | 全欄 **94.5%** · 尺寸 **97.1%**<br>**95.4%** Recall@2 (**9** 欄位) | <sub>*企業私有專案*</sub> |
| **TVGHV 圖面高度驗證**<br><sub>臺科大碩論 · **IEEE SMC '26**</sub> | 俯視圖 PCB 基準面幾何錨定<br>+ 900 筆受控視圖診斷集 | 攔截 **23/25** 筆錯誤高度<br>**115/120** 筆正確篩選決策 | [論文](https://ieeexplore.ieee.org/document/11788488) · [碩論](https://etheses.lib.ntust.edu.tw/detail/cac9a0a85e07b4be59f195fe895ba8ea/)<br>[Code](https://github.com/hank1224/top-view-grounded-height-verification) · [基準](https://github.com/hank1224/height-axis-grounding-diagnostics) |
| **雲端後端與平台驗證**<br><sub>國泰金控實習 · 1 年 1 個月</sub> | `Spring Boot` · `OpenFeature`<br>(`AOP` / `Redis` / `TS`) · `Copilot` | 驗證部署與上線解耦架構<br>向 **~300 位**工程師主講選型 | [Code](https://github.com/hank1224/OpenFeatureDemo)<br>[Radar 簡報](https://hank20011224.notion.site/Technology-Radar-vol-30-1babf83c84fd4c089610a01601ab1b63) |
| **AI 協作論文自動模板**<br><sub>開源工程工具鏈 · **22 ★**</sub> | `AGENT.md` + `make check` 閉環<br>+ `Docker` 跨系統鎖定環境 | 累積 **22 ★** · 助 **9 位**同儕<br>**4 個月**內免學 LaTeX 完稿 | [Repo](https://github.com/hank1224/NTUST-Thesis-Template) · [PDF](https://github.com/hank1224/NTUST-Thesis-Template/releases/latest/download/ntust-thesis-template-preview.pdf)<br>[Threads](https://www.threads.com/share/H_Mlush4z) |
| **閉迴路世界模型規劃**<br><sub>UC Berkeley / USC · '26/08</sub> | 凍結動態模型閉迴路 MPC<br>(觀測 → 預演 → 重定位規劃) | 標準成功率 **0/8 → 4/8**<br>**1.5×** 慣量偏移維持 **15/20** | [Repo](https://github.com/hank1224/imagine-act-correct) · [影片](https://github.com/hank1224/imagine-act-correct/releases/tag/v0.2.0-reanchoring-demo)<br>[簡報 PDF](https://github.com/hank1224/imagine-act-correct/blob/main/robot_world_models_physical_ai.pdf) |

## 工程實踐與技術深潛

### 1. 半導體規格書 VLM 解析管線 — *研華電子產學合作（8 個月）*
- **瓶頸診斷與路線評測**：面對上百家供應商、動輒 30 頁以上的零組件規格書，整份 PDF 直送雲端 VLM 雖能擷取文字欄位（**>90%**），但工程視圖受整頁視覺壓縮影響，尺寸準確率驟降至 **~80%**（早期多料號基線僅 **35%–86%**）。先系統性評測地端 VLM（`≤30B`）、`MinerU` + `PGvector` + `LangGraph` 與微調 1,000 張圖的 `YOLO`，釐清檢索與解析度的精度成本取捨。
- **雲地混合架構**：設計並部署於 `GCP Cloud Run` 的「前置過濾 → 動態放大 → 格式把關」管線：先由地端 `ColQwen2.5` 定位目標尺寸頁（**95.36% Recall@2**），再交由 `GPT-5` + `Code Interpreter` 局部裁切放大檢視公差細節，最後以 `Pydantic` 嚴格驗證 `Structured Outputs` 確保穩定入庫。
- **實際落地成效**：全欄位準確率達 **94.5%**，跨 5 類優化元件將關鍵尺寸準確率由 **~80% 提升至 97.1%**（ESD 與 Audio 達 **100%**），並將入庫細粒度由 3 個最大值擴增為 **9 個含基準值與正負公差的結構化欄位**。

### 2. VLM 封裝圖面幾何高度驗證 — *臺科大碩士論文 · IEEE SMC 2026*
[IEEE Xplore 論文](https://ieeexplore.ieee.org/document/11788488) · [臺科大碩論全文](https://etheses.lib.ntust.edu.tw/detail/cac9a0a85e07b4be59f195fe895ba8ea/) · [程式碼：TVGHV](https://github.com/hank1224/top-view-grounded-height-verification) · [診斷基準：Diagnostics](https://github.com/hank1224/height-axis-grounding-diagnostics)

- **隱性誤判根因拆解**：延伸產學實務觀察，建立涵蓋 15 種封裝、共 **900 筆觀測**的受控診斷資料集，證實 VLM 高度依賴「傳統視圖排版」捷徑而非真正理解三維正投影幾何——當視圖偏離主流配置時，高度準確率由 **93.3% 驟降至 62.2%**（僅保留識別碼條件更由 **85.0% 降至 38.9%**）。
- **可解釋防呆篩選層**：提出以俯視圖為基準的高度驗證框架 **TVGHV**，先由俯視圖定義 PCB 安裝基準面，再跨相鄰正投影視圖推導垂直高度軸向，將黑箱預測轉化為可稽核的接受/拒絕決策；於 **120 筆**部署篩選測試中做出 **115 筆**正確決策，成功攔截 **23/25 筆**錯誤答案（將殘留錯誤由 25 筆壓低至僅 **2 筆**）。

### 3. 企業雲端後端與平台技術評估 — *國泰金控實習（1 年 1 個月）*
[程式碼：OpenFeatureDemo](https://github.com/hank1224/OpenFeatureDemo) · [Tech Radar vol.30 技術選型簡報（Notion）](https://hank20011224.notion.site/Technology-Radar-vol-30-1babf83c84fd4c089610a01601ab1b63)

- **微服務後端與發版解耦實作**：於公有雲開發並部署 `Spring Boot` 後端服務、實作企業內部 `GitHub Copilot Extensions` 原型；獨立完成 `OpenFeature` 雲原生功能開關標準 PoC（整合 `Spring AOP` 動態切換、多 Provider 抽換、`Redis` 狀態管理與 `TypeScript` 雙端驗證），驗證大型金融系統將「程式碼部署」與「功能上線」安全解耦的落地模式。
- **企業級平台治理選型**：負責 **Thoughtworks Technology Radar** 前瞻技術評估並撰寫書面手冊，聚焦 LLM 治理與安全（`Langfuse`、`LiteLLM`、`NeMo Guardrails`、自託管 `Continue` + `Ollama`）、雲原生 IaC（`Pulumi`、`Terragrunt`、`CloudEvents`）與持續合規（`Merge Queue`、`SBOM / SLSA`），向公司內部約 **300 位工程師與主管**主講並獲高階主管肯定。

### 4. AI Agent 協作論文自動化模板 — *開源工程工具鏈（22 ★）*
[Repo：NTUST-Thesis-Template](https://github.com/hank1224/NTUST-Thesis-Template) · [自動發布預覽 PDF](https://github.com/hank1224/NTUST-Thesis-Template/releases/latest/download/ntust-thesis-template-preview.pdf) · [Threads 公開分享](https://www.threads.com/share/H_Mlush4z)

- **Agent 自主驗證閉環**：針對 Word 與 AI 來回貼上跑版及跨電腦編譯頁數不一致痛點，以 `AGENT.md` 封裝學校排版規範驅動 `Claude Code`、`Antigravity` 與 `Codex`，結合 `make check` 自動化編譯邊界與 Log QA 檢查讓 AI 自行查錯修正；底層以 digest-pinned `Docker`（`TeX Live 2025`）鎖定 Win / macOS / Linux 頁數一致並相容 `Overleaf` 線上批改。
- **團隊提效實績**：開源累積 **22 GitHub Stars**，實際導入實驗室協助同屆 **9 位碩士生於 4 個月內完稿**，大幅省去後期格式排錯與環境衝突成本。

### 5. Physical AI 閉迴路世界模型規劃 — *UC Berkeley / USC（2026/08）*
[Repo：imagine-act-correct](https://github.com/hank1224/imagine-act-correct) · [示範影片](https://github.com/hank1224/imagine-act-correct/releases/tag/v0.2.0-reanchoring-demo) · [英文簡報 PDF](https://github.com/hank1224/imagine-act-correct/blob/main/robot_world_models_physical_ai.pdf)

- **免微調跨物理偏移適應**：於 1 個月全英文訪問研究期間快速跨足機器人世界模型，以凍結動作條件動態模型建構 PushT 閉迴路規劃器（`OBSERVE → IMAGINE → ACT → RE-ANCHOR → REPLAN`）；前瞻規劃將標準成功率由 **0/8（純反應式）提升至 4/8**，且在方塊轉動慣量突增為訓練時 **1.5 倍**下仍維持 **15/20** 高成功率。

## 核心技術棧與其他經歷

- **AI 與多模態系統**：`Python`, `PyTorch`, VLMs (`OpenAI` / `Gemini` / `Anthropic` / `Ollama`), 視覺文件檢索 (`ColQwen2.5`), `LangGraph`, `PGvector`, Schema-Guided `Structured Outputs` (`Pydantic`), World Models & MPC
- **後端與雲原生平台**：`Java`, `Spring Boot` (`Spring AOP`), `FastAPI`, `Redis`, `TypeScript`, `OpenFeature`, `Docker`, `GCP Cloud Run`, `AWS` *（AWS Academy Cloud & ML Foundations）*, `GitHub Actions`
- **AI Agent 開發與平台治理**：`AGENT.md` 協作工作流 (`Claude Code` / `Codex` / `Antigravity`), `uv`, `pytest`, LLM 觀測與護欄 (`Langfuse`, `LiteLLM`, `NeMo Guardrails`), IaC 與供應鏈合規 (`Pulumi`, `Terragrunt`, `SBOM / SLSA`)
- **其他產學與跨團隊技術領導**：參與**中華郵政**、**中鼎工程（CTCI）**、**華泰電子（OSE）** AI 產學專案並完成 **TSMC 智慧製造學程**；大學系統分析主動開發部署「資料不落地」安全中介平台與 API 串接教學（[`SA_ClientCenter`](https://github.com/hank1224/SA_ClientCenter)），促成全班 **50 人跨組協作**達標並奪得年級**第一名**。
