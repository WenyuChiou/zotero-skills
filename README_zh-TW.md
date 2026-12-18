# Zotero Skills — AI 程式助理的完整 Zotero CRUD 技能套件

[![CI](https://github.com/WenyuChiou/zotero-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/WenyuChiou/zotero-skills/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> [English](README.md)

透過**雙 API 智慧路由**（Zotero 桌面版 Port `23119` 快速本地讀取 + Zotero Web API 寫入），讓 AI 程式助理安全、完整地搜尋、新增、整理與合併你的 Zotero 文獻庫。

> 屬於 [ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) 生態，並收錄於 [**agentic AI 學習路線圖**](https://github.com/WenyuChiou/awesome-agentic-ai-zh) §13。

---

## 快速開始

**1. 安裝套件與相依環境（需 `Python 3.10+`）：**

```bash
pip install pyzotero
claude plugin marketplace add WenyuChiou/ai-research-skills
claude plugin install zotero-skills@ai-research-skills --scope user
```

**2. 建立 `~/.claude/.env` 設定憑證**（金鑰於 [zotero.org/settings/keys](https://www.zotero.org/settings/keys) 產生）：

```bash
ZOTERO_API_KEY=你的金鑰
ZOTERO_LIBRARY_ID=你的library_id
ZOTERO_LIBRARY_TYPE=user
```

**3. 安全診斷（不印出金鑰明文，於 repo 或已安裝 plugin 根目錄執行）：**

```bash
python -c "from scripts.zotero_client import credentials_status; print(credentials_status())"
```

> 憑證讀取優先順序：**環境變數 → `~/.claude/.env` → 已棄用之 `config.json`**。切勿在對話輸出 API key 或提交 `config.json`。

---

## 解鎖 Zotero 唯讀 MCP 做不到的四件事

| 能力 | 實際解決的問題 |
|---|---|
| **唯讀 MCP 環境下仍可寫入** | Zotero 桌面版開啟時自動走本地高速讀取；新增、改標籤、寫筆記與移動集合則走 `ZoteroDualClient` 的 Web API 金鑰。 |
| **可復原的重複項目合併** | Web API 本身沒有合併端點：`ZoteroDualClient.merge_duplicates()` 會搬移子項目、聯集標籤與集合、建立 `dc:replaces` 並將重複項目丟入垃圾桶（可用 `restore_item()` 復原）。 |
| **Windows 長路徑 PDF 穩定附加** | 解決 `pyzotero` 遇空白或長路徑靜默失敗的問題：`ZoteroDualClient.attach_pdf()` 先複製為安全的 `zot_` 短檔名並明確回報上傳錯誤。 |
| **引導找回遺失 PDF** | 先搜尋 Downloads 與 Zotero storage，必要時經使用者同意再透過已登入的瀏覽器 MCP 協助定位。 |

---

## 跨 CLI 相容用法

| 客戶端 | 載入方式 |
|---|---|
| **Claude Code** | 建議直接使用上方 `ai-research-skills` marketplace 安裝（舊版整包複製到 `~/.claude/skills/zotero-skills` 的目錄結構已不再被掃描）。 |
| **Antigravity** | 執行 `ai-research-skills` 的 `deploy.*`，或將 `skills/zotero-skills/` **連同 repo 根目錄的 `scripts/`** 複製到 `~/.agents/skills/zotero-skills/`（全域）或 `.agents/skills/zotero-skills/`（工作區），讓 `scripts/zotero_client.py` 與 `SKILL.md` 位於同一 skill 根目錄並於該目錄執行 `from scripts.zotero_client import ...`（`credentials_status()`、搜尋與寫入皆須用到）。 |
| **Codex CLI** | 將 `skills/zotero-skills/` 連同 repo 根目錄 `scripts/` 複製到 `.agents/skills/zotero-skills/`（或 `~/.codex/skills/zotero-skills/`）並於該目錄執行（`-C` / `--cd` 僅指定工作目錄，並非載入 context 檔案）。 |
| **Gemini CLI / Cursor / Windsurf** | 將 `skills/zotero-skills/`（`SKILL.md`、`references/`）**連同外層 repo 根目錄 `scripts/`** 一併複製到工作區 `.agents/skills/zotero-skills/` 或全域 `~/.agents/skills/zotero-skills/`（Gemini CLI 全域路徑為 `~/.gemini/skills/zotero-skills/`），再從該 skill 根目錄執行 `from scripts.zotero_client import ...`。 |

---

## 程式庫使用範例

請在包含 `scripts/` 的 repo 或 plugin 根目錄執行：

```python
from scripts.zotero_client import ZoteroDualClient

dual = ZoteroDualClient()
print(f"本地 API 可用: {dual.local_available}")

results = dual.search("flood risk perception")        # 桌面版有開優先本地搜尋
dual.create_note("I3P2J58S", "Section 2", "<p>討論 PMT 框架。</p>")
```

<details>
<summary>雙 API 路由細節、可用函式與新增／標籤搜尋範例</summary>

### 雙 API 路由

| | 本地 API (`localhost:23119`) | Web API (`api.zotero.org`) |
|---|---|---|
| 讀取 | 快速全文搜尋（未開啟時自動降級） | 標準查詢 |
| 寫入 | 不支援（`501`） | 完整 CRUD（每 10 秒約 100 次請求，內建退避重試） |
| 驗證 | `Zotero-Allowed-Request: true` | `Zotero-API-Key` header |

### 常用函式（`scripts/zotero_client.py`）

| 名稱 | 說明 |
|---|---|
| `ZoteroDualClient` | 自動路由雙 API 客戶端（含 `merge_duplicates` / `attach_pdf`） |
| `get_client()` | 已驗證的 `pyzotero.Zotero` Web API 實例 |
| `get_collection(name)` | 依名稱查詢集合 key |
| `add_note(zot, item_key, content)` | 附加 HTML 子筆記 |
| `check_duplicate(zot, title, doi)` | 依標題或 DOI 檢查重複文獻 |
| `check_local_api(timeout, library_id)` | 測試桌面版本地 API 是否可用 |
| `safe_api_call(func)` | 自動處理 API 速率限制的重試包裝器 |

### 新增期刊論文與依標籤搜尋（`pyzotero`）

```python
from pyzotero import zotero
zot = zotero.Zotero("YOUR_LIBRARY_ID", "user", "YOUR_API_KEY")

template = zot.item_template("journalArticle")
template["title"] = "Deep Learning for NLP: A Survey"
template["creators"] = [{"creatorType": "author", "firstName": "Jane", "lastName": "Doe"}]
template["publicationTitle"] = "Nature Machine Intelligence"
template["date"] = "2025"
template["DOI"] = "10.1038/s42256-025-00001-1"
zot.create_items([template])

for item in zot.items(tag="machine-learning", limit=25):
    print(f"{item['data']['title']} — {item['data'].get('date', 'n.d.')}")
```

</details>

---

## 目錄結構

```text
zotero-skills/
├── .claude-plugin/plugin.json    # Marketplace 清單（v0.4.0）
├── scripts/zotero_client.py      # ZoteroDualClient、速率控制與 credentials_status()
├── scripts/add_literature.py     # 批次匯入範本
└── skills/zotero-skills/
    ├── SKILL.md                  # Agent 操作與安全守則
    └── references/               # CRUD、錯誤處理、端點與項目類型參考
```

## 授權

MIT
