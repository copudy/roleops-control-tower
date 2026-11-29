# RoleOps Control Tower

### 讓企業 AI 在角色權限、有效知識與主管審核的範圍內協助工作

RoleOps 是 AWS 雲端工程師培訓的實作專題，整合 **角色導向助理、RAG 知識檢索、MCP 存取申請與治理維運**。以客服、IT、CRM 申請和管理員四條路線，展示從「取得工作指引」到「受控建立申請、主管審核、原單回查」的流程。

**Python / FastAPI · AWS · E5 / FAISS · Groq · MCP · Docker Compose**

## 成果展示

**[觀看專題展示影片（Google Drive）](https://drive.google.com/file/d/1rquCmsrJ6von0V3GhVpVN7F95xZCSd9a/view?usp=sharing)**　建議按住 **Ctrl**（Mac：**⌘**）點擊，或用滑鼠中鍵，以新分頁觀看。

影片呈現 AWS 環境錄製時的操作成果；公開 repo 提供本機合成模式，供檢閱介面與流程。

## 3 分鐘快速理解

| 想先看什麼 | 入口 | 會看到什麼 |
| --- | --- | --- |
| 看實際成果 | 上方專題影片、[四條展示路線](#功能與展示) | 客服／IT 指引、CRM 申請與審核、管理員治理 |
| 在本機操作 | [安裝與啟動指令](#本機啟動)，安裝依賴後執行 `python launch_local.py` | localhost 的三服務、合成向量與回覆；不需 AWS 帳號或 Groq Key |
| 確認雲端做到了哪裡 | [部署與驗收狀態](#驗證成果與範圍)、[架構狀態表](docs/architecture.md#部署與驗收狀態) | 分開列出已部署／已展示、部分驗收，以及尚未完成的範圍 |
| 看我的實作與排查 | [個人貢獻](#個人貢獻與協作方式)、[排查案例](docs/operations.md) | CloudFront 入口驗證、Bedrock 配額與自檢 IAM 權限處理 |

「3 分鐘」是閱讀導覽；首次安裝時間依套件下載與環境而異。本機曾完成首發啟動檢查，近期 Windows 測試重跑未完成；目前可重現程度與限制見[驗證紀錄](docs/verification.md#目前能驗證到哪裡)。

> 本 repo 為可在本機執行的公開作品版，版本為 `portfolio-013.009`。本機使用合成文件、模擬向量與合成回覆；AWS 展示環境使用 E5、FAISS 與 Groq。兩種模式的驗證範圍請見[驗證與限制](docs/verification.md)。

[功能與展示](#功能與展示) · [個人貢獻與協作方式](#個人貢獻與協作方式) · [工程設計重點](#工程設計重點) · [系統架構](#系統架構) · [本機啟動](#本機啟動) · [驗證與限制](docs/verification.md)

## 為什麼做這個專題

企業員工需要查制度、整理案件、申請軟體權限，但這些事情涉及不同的知識範圍與決策責任。RoleOps 將工作協助接到既有授權與簽核流程，並保留可追查的來源和業務狀態。

| 工作問題 | RoleOps 的處理方式 |
| --- | --- |
| 不同職務能讀取的公司資料不同 | 後端依員工身分、部門、職務方案與助理派任計算有效範圍 |
| 舊版規定可能與現行制度混用 | 檢索核對來源版本與內容雜湊，封存版本另行排除 |
| AI 回答需要有具體依據 | AWS/Groq 路徑對受支援情境採用版本綁定事實、輸出契約與涵蓋檢查 |
| 聊天中的申請意圖可能被誤當成已完成作業 | 分開呈現提案、員工確認、建單結果與主管決策 |
| 連線逾時後不知道有沒有建單 | 以原識別碼重試及回查，顯示結果待確認 |
| 系統出錯後需要追查原因 | 保留治理事件、trace、服務自檢與維運展示入口 |

## 功能與展示

Mentor 與 Dispatcher 是介面中的工作角色：Mentor 提供知識與操作指引，Dispatcher 呈現任務與申請派送。實際存取與業務動作由後端執行授權檢查。

| 展示路線 | 代表情境 | 可以觀察的成果 |
| --- | --- | --- |
| **客服工作助理** | 客戶主張設備兩次停機，要求退款 | 整理案件事實、資訊缺口、政策選項及主管待決事項；可接續整理呈核摘要 |
| **IT 工作助理** | 再次告警前需要確認哪些條件？ | 依現行手冊提供檢查指引；區分歷史案例與本次尚未確認的現場事實 |
| **CRM 存取申請** | 因工作需要申請 CRM | 提案 → 員工確認 → `pending` → 主管決策 → 員工以同單號回查 |
| **管理員治理與維運** | 追查越權請求、檢視服務狀態 | 人員與助理派任、申請審核、治理事件、自檢及維運紀錄 |

**業務邊界：** 唯一 MCP 業務工具是 `create_access_request`。主管核准後的實際帳號開通由外部系統處理；客服呈核摘要沿用既有簽核管道，系統沒有退款執行工具。

完整操作、示例問題與各模式預期差異見[展示操作指南](docs/demo.md)。

## 個人貢獻與協作方式

我負責需求與展示流程、AWS 主控台建置、CloudShell／Session Manager 操作、依輸出排查問題與修復後驗收；AI 協助方案分析、程式、操作指令、文件與測試。以下案例的指令與修復方案有 AI 協助，我實際執行雲端操作、回報結果並確認恢復情況。

| 實作經驗 | 我實際執行與核對的動作 | 結果與經驗 |
| --- | --- | --- |
| **CloudFront 入口驗證失敗** | 透過 Session Manager 核對 Web 容器的設定指紋，在 CloudShell 依指引比對 CloudFront Header 指紋；確認兩端不一致後同步 Header，等待部署完成並重測 HTTPS 狀態頁。 | 狀態回應與登入頁恢復；把問題縮小到入口設定，保留原容器、資料卷與索引。未追查到 Header 何時變更。 |
| **Bedrock 配額受限後調整方案** | 提供主控台與實際呼叫結果、取得 AWS Support 回覆，與 AI 核對配額／授權的差別；依修訂手冊將既有 EC2 接續到 E5／FAISS + Groq，操作索引與服務驗收。 | 保留 S3、SQS、DynamoDB 與既有資料；部署回報為 384 維索引就緒及單一 MCP 工具可用，接續完成業務展示。 |
| **維運自檢的 IAM 讀取權限不足** | 回報自檢中的 EC2、DLQ 與告警讀取錯誤，依修正指引補上專題 EC2 Role 所需的唯讀政策，再從網站自檢快照核對結果。 | EC2 狀態、佇列與告警查詢取得結果；查詢可用與告警已完整建立分開驗收，心跳告警仍列待辦。 |

排查依據、處理順序與驗收界線見[三個雲端排查案例](docs/operations.md)。此外，我定義客服／IT／CRM 與管理員情境、確認派任及簽核責任，並操作員工提問、確認申請、主管審核與原單回查，提出 UI 與維運修正需求。

## 工程設計重點

以三個企業應用問題說明主要設計；程式與測試入口供進一步檢閱，各項驗證範圍見[驗證紀錄](docs/verification.md)。

| 問題 | 設計處理 | 程式與測試入口 |
| --- | --- | --- |
| **員工能否取得超出職務範圍的資料或操作？** | 後端依身分與助理派任限制檢索和業務範圍；MCP 驗證後端簽署身分，再檢查授權。Prompt 無法授予權限。 | [業務契約](app/domain.py)／[MCP](mcp_server/server.py)／[邊界測試](tests/test_boundaries.py) |
| **規範更新後，舊回答或未送出的提案怎麼處理？** | 綁定政策版本、來源雜湊與索引 generation；生成與保存前後核對來源和授權，條件改變時中止。Groq 路徑另檢查事實映射與必要資訊涵蓋。 | [知識檢索](app/knowledge.py)／[問答協調](app/agent.py)／[事實映射測試](tests_extension/test_wire_facts.py) |
| **申請送出逾時，如何避免重複建單？** | 分開處理提案、本人確認、建單與主管決策；以原申請鍵回查和處理重試，逾時先保留結果待確認。 | [業務契約](app/domain.py)／[MCP 測試](tests/test_mcp.py)／[可靠性測試](tests/test_reliability_unittest.py) |

Indexer 另處理文件更新事件的去重、鎖定、退避及索引完整性；失敗訊息與成功問答歷史分開保存。受控生成目前涵蓋指定合成情境，尚未驗證任意企業文件的泛化能力。

## 系統架構

下圖描述 AWS 展示環境的服務分工；公開 repo 的本機模式會替換雲端資料存取與模型呼叫。

```mermaid
flowchart TD
    User["員工／主管／管理員"] --> CF["CloudFront · HTTPS"]
    CF --> Web["EC2 · Web / FastAPI"]
    subgraph EC2["EC2 · Docker Compose"]
        Web
        MCP["MCP · 存取申請工具"]
        Indexer["Indexer · 索引維護"]
        KB["E5 / FAISS · 持久化索引"]
        Web -->|"授權檢索"| KB
        Web -->|"確認後提交"| MCP
        Indexer --> KB
    end
    Web <-->|"受控生成"| Groq["Groq"]
    S3["S3 · 知識文件"] -->|"物件事件"| SQS["SQS / DLQ"]
    SQS --> Indexer
    S3 -->|"讀取及核對來源"| Indexer
    Web --> DDB["DynamoDB · 業務與治理資料"]
    MCP --> DDB
    Web --> CW["CloudWatch · 日誌與指標"]
    CW --> SNS["SNS · 告警通知"]
```

SQS 傳遞文件更新事件；Indexer 讀取 S3 實際來源、核對版本並維護 FAISS。員工問答由 Web 後端讀取索引與檢查來源，SQS 不參與每次回答的判斷。

詳見[架構、資料流與技術決策](docs/architecture.md)。

## 技術選型與取捨

| 決策 | 選擇理由 | 承擔的限制 |
| --- | --- | --- |
| **E5 + FAISS** | Bedrock Embeddings 配額受限後，採本地多語向量模型與持久化索引；E5 為 384 維 | 自行維護模型資產、磁碟、來源一致性及索引重建 |
| **Groq 生成** | 將生成與向量模型分開，維持後端證據與工具契約；目前設定為 openai/gpt-oss-20b | 需處理速率限制、輸出格式與供應商失敗 |
| **單一 MCP 業務工具** | 聚焦 create_access_request，完成可追查的申請、核准與回查流程 | 未串接真實 CRM 開通，也未提供退款或其他業務工具 |
| **EC2 + Docker Compose 三服務** | 在專題成本與操作條件內，區分 Web、MCP、Indexer 責任 | 共用單一主機，尚無跨可用區高可用能力 |
| **公開版本機合成模式** | 讓讀者無須 AWS 帳號或模型憑證即可操作流程 | 本機體驗無法評估真實 E5／Groq 的品質、延遲與成本 |

Web 採 Python / FastAPI；S3 保存知識來源，SQS 傳遞更新事件，DynamoDB 保存業務與治理資料，CloudFront／CloudWatch／SNS 提供入口、觀測與通知。公開程式保留部分 Bedrock 相容路徑，現行 AWS 設定檢查要求 Groq + E5。

## 驗證成果與範圍

目前 main 的應用程式與首發基線相同，後續變更集中於文件及安全檢查工作流程。以下分開列出程式測試、AWS 部署與操作驗收：

| 範圍 | 已驗證／已完成 | 限制與待驗 |
| --- | --- | --- |
| **公開版本機模式** | 2026-11-13 Windows Python 3.12 乾淨副本記錄 209 個測試與 48 個子測試通過；首頁、自檢、版本查詢 HTTP 200。 | 使用合成資料／服務替身。2026-11-25 完整重跑受 E5 初始化與 Windows FAISS 載入問題阻礙；現行 main 尚未補齊全新環境安裝、啟動與全套測試的重驗。 |
| **AWS 部署與模型路徑** | 已建置 CloudFront、EC2 三容器、S3／SQS／DynamoDB，並回報真實 E5／FAISS 384 維索引與 Groq 路徑可用。 | 單機展示架構；未提供持續在線入口，錄影與歷史回報不能判定當下服務健康。 |
| **AWS 業務展示** | 作者已操作並回報客服／IT 指引、CRM 提案→確認→pending→主管決策→原單回查，以及越權與管理員展示通過。 | 為指定合成情境；不含真實 CRM 帳號開通或任意企業文件的泛化評測。 |
| **監控與復原** | 已建置監控入口，具指標、自檢與 SNS 手動通知成功紀錄；自檢曾查回 EC2／佇列／告警狀態。 | 心跳缺失告警、各告警觸發與 Email 送達、計畫停機通知規則及完整正式回復演練仍有待驗項目。 |

完整證據分級、執行方式與已知限制見[驗證紀錄](docs/verification.md)；圖中各元件的部署界線見[架構狀態表](docs/architecture.md#部署與驗收狀態)。

## 本機啟動

需要 **Python 3.12**。以下指令在 clone 後的 repo 根目錄執行；建議使用獨立虛擬環境。

```bash
git clone https://github.com/copudy/roleops-control-tower.git
cd roleops-control-tower
python -m venv .venv
```

啟用虛擬環境：

| 環境 | 指令 |
| --- | --- |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| macOS / Linux | `source .venv/bin/activate` |

```bash
python -m pip install -r requirements.lock
python launch_local.py
```

預期可開啟 **http://127.0.0.1:8000**；先確認終端沒有服務停止訊息。首次進入時自行建立管理員，接著依[展示指南](docs/demo.md)建立員工、助理與派任。沒有共用的預設帳號密碼。

啟動器建立本機設定 `.env.local`、啟動三個服務，資料與日誌寫入 `runtime/`。按 **Ctrl+C** 停止。首次需等待 Indexer 建立索引；若啟動失敗，檢查 `runtime/web.log`、`runtime/mcp.log`、`runtime/indexer.log`。

若出現 FAISS 原生載入錯誤或服務停止，先保留錯誤與套件版本，依[目前環境限制](docs/verification.md#目前能驗證到哪裡)核對；本 repo 尚未提供跨平台保證可重現的安裝結果。

本機啟動流程不需要 AWS 帳號、Groq Key 或 E5 模型下載。本機合成回覆用來展示操作流程，Groq 事實選取與涵蓋檢查另由隔離測試驗證。

## 驗證與程式導覽

測試安裝、執行方式、結果及限制見[驗證紀錄](docs/verification.md)。

| 入口 | 內容 |
| --- | --- |
| [app/web.py](app/web.py)、[app/domain.py](app/domain.py) | API、身分與業務契約 |
| [app/agent.py](app/agent.py) | 問答協調、生成後檢查、MCP 呼叫 |
| [app/knowledge.py](app/knowledge.py)、[indexer/worker.py](indexer/worker.py) | 來源檢索、索引完整性及更新事件 |
| [app/generation.py](app/generation.py)、[app/grounding.py](app/grounding.py) | 生成輸出契約與版本綁定事實 |
| [mcp_server/server.py](mcp_server/server.py) | 唯一存取申請工具 |
| [static/](static/) | 對話、簽核、助理管理與維運介面 |
| [knowledge/](knowledge/)、[prompts/](prompts/) | 合成知識文件與 A／B／C 提示版本 |
| [tests/](tests/)、[tests_extension/](tests_extension/) | 核心及擴展測試 |

## 作品範圍

這是一個學習與作品展示專題，公開內容包含應用程式、合成教材與本機啟動入口。AWS 環境參數、憑證、原始維運收據與部署套件保留於私有專案；展示影片由上方連結提供。

AWS 架構目前採單一 EC2，未建置跨可用區高可用服務。公開版的資料還原身分檢查含佔位值，AWS 部署及還原仍需環境專用設定。問答依據的合成文件與情境有界，尚未驗證任意企業文件的泛化能力。

後續優先擴充獨立評測集與可公開重現的驗證，再評估外部開通整合及高可用；各項目前限制見[驗證紀錄](docs/verification.md)。
