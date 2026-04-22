---

# 作業：設計 Skill + 打造 AI 聊天機器人

> **繳交方式**：將你的 GitHub repo 網址貼到作業繳交區
> **作業性質**：個人作業

---

## 作業目標

使用 Antigravity Skill 引導 AI，完成一個具備前後端的 AI 聊天機器人。
重點不只是「讓程式跑起來」，而是透過設計 Skill，學會用結構化的方式與 AI 協作開發。

---

## 繳交項目

你的 GitHub repo 需要包含以下內容：

### 1. Skill 設計（`.agents/skills/`）

為以下五個開發階段＋提交方式各設計一個 SKILL.md：

| 資料夾名稱        | 對應指令          | 說明                                                                           |
| ----------------- | ----------------- | ------------------------------------------------------------------------------ |
| `prd/`          | `/prd`          | 產出 `docs/PRD.md`                                                           |
| `architecture/` | `/architecture` | 產出 `docs/ARCHITECTURE.md`                                                  |
| `models/`       | `/models`       | 產出 `docs/MODELS.md`                                                        |
| `implement/`    | `/implement`    | 產出程式碼（**需指定**：HTML 前端 + FastAPI + SQLite 後端）              |
| `test/`         | `/test`         | 產出手動測試清單                                                               |
| `commit/`       | `/commit`       | 自動 commit + push（**需指定**：使用者與 email 使用 Antigravity 預設值） |

### 2. 開發文件（`docs/`）

用你設計的 Skill 產出的文件，需包含：

- `docs/PRD.md`
- `docs/ARCHITECTURE.md`
- `docs/MODELS.md`

### 3. 程式碼

一個可執行的 AI 聊天機器人，需支援以下功能：

| 功能           | 說明                                       | 是否完成 |
| -------------- | ------------------------------------------ | -------- |
| 對話狀態管理   | 支援多聊天室（session），維持上下文        |          |
| 訊息系統       | 訊息結構包含 role、content、timestamp      |          |
| 對話歷史管理   | 可顯示並切換過去的對話紀錄                 |          |
| 上傳圖片或文件 | 支援使用者上傳檔案作為對話內容             |          |
| 回答控制       | 提供重新生成（regenerate）或中止回應的功能 |          |
| 記憶機制       | 儲存使用者偏好，實現跨對話持續性           |          |
| 工具整合       | 串接外部 API，使聊天機器人具備實際操作能力 |          |

### 4. 系統截圖（`screenshots/`）

在 `screenshots/` 資料夾放入以下截圖：

- `chat.png`：聊天機器人主畫面，**需包含至少一輪完整的對話**
- `history.png`：對話歷史或多 session 切換的畫面

### 5. 心得報告（本 README.md 下方）

在本 README 的**心得報告**區填寫。

---

## 專案結構範例

```
your-repo/
├── .agents/
│   └── skills/
│       ├── prd/SKILL.md
│       ├── architecture/SKILL.md
│       ├── models/SKILL.md
│       ├── implement/SKILL.md
│       ├── test/SKILL.md
│       └── commit/SKILL.md
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   └── MODELS.md
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   └── routers/
├── frontend/
│   ├── index.html
│   ├── css/
│   └── js/
├── screenshots/
│   ├── chat.png
│   ├── history.png
│   └── skill.png
├── requirements.txt
└── README.md          ← 本檔案（含心得報告）
```

---

## 啟動方式

```bash
# 1. 建立虛擬環境
python -m venv .venv

# Windows 啟動虛擬環境: 
.venv\Scripts\activate
# macOS/Linux 啟動虛擬環境:
# source .venv/bin/activate

# 2. 安裝套件
pip install -r requirements.txt

# 3. 啟動後端伺服器
cd backend
uvicorn main:app --reload
# 後端 API 預設將運行在 http://localhost:8000

# 4. 開啟前端畫面
# 直接在瀏覽器中開啟 frontend/index.html 檔案即可使用
```

---

## 心得報告

**姓名**：辛晴
**學號**：D1150271

### 問題與反思

**Q1. 你設計的哪一個 Skill 效果最好？為什麼？哪一個效果最差？你認為原因是什麼？**

> 我認為 `prd` 這個 Skill 效果最好，只要給定明確的專案目標，AI 就能極具邏輯地梳理出系統功能與需求細節。相對地`implement` 的效果較難控制，當專案涉及前後端 API 交互與資料庫邏輯時，AI 有時會丟失上下文，給出不完整的程式碼片段。這讓我意識到必須將任務拆解得更細緻，才能讓 AI 產出可用的程式碼。

---

**Q2. 在用 AI 產生程式碼的過程中，你遇到什麼問題是 AI 沒辦法自己解決、需要你介入處理的？**

> 複雜的畫面狀態管理和視覺排版很難單靠 AI 一次生成到位，涉及整體架構一致性、依賴套件衝突及細節除錯的問題，最終仍仰賴我親自閱讀原始碼並進行除錯與修正。
