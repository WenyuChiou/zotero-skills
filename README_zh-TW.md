<div align="center">

[English](README.md) · 繁體中文版

[![CI](https://github.com/WenyuChiou/zotero-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/WenyuChiou/zotero-skills/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

![Zotero Skills 雙 API 流程：AI 助手透過 ZoteroDualClient（本機 23119 讀取、Web API 寫入）完成檢索、建檔、標籤整理、合併重複與附加 PDF。](docs/images/zotero-skills-cover.svg)

</div>

# Zotero Skills

**用一句話讓 AI 助手幫你搜尋、整理、合併重複並附加 PDF 到 Zotero 文獻庫。**

隸屬 [ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)。

**程式與命令列助手**

<img src="docs/images/chips/chip-claude-code.svg" alt="Claude Code" height="28"> <img src="docs/images/chips/chip-codex.svg" alt="Codex" height="28"> <img src="docs/images/chips/chip-gemini.svg" alt="Gemini" height="28"> <img src="docs/images/chips/chip-antigravity.svg" alt="Antigravity" height="28"> <img src="docs/images/chips/chip-cursor.svg" alt="Cursor" height="28"> <img src="docs/images/chips/chip-openclaw.svg" alt="OpenClaw" height="28">

**個人助手**

<img src="docs/images/chips/chip-claude-duet.svg" alt="Claude Duet" height="28"> <img src="docs/images/chips/chip-muse.svg" alt="Muse" height="28"> <img src="docs/images/chips/chip-grok-bot.svg" alt="Grok Bot" height="28"> <img src="docs/images/chips/chip-dots.svg" alt="dots" height="28">

**文獻庫**

<img src="docs/images/chips/chip-zotero.svg" alt="Zotero" height="28">

## 快速開始

**1. 安裝外掛與相依套件（`Python 3.10+`）：**

```bash
pip install pyzotero
claude plugin marketplace add WenyuChiou/ai-research-skills
claude plugin install zotero-skills@ai-research-skills --scope user
```

**2. 在 `~/.claude/.env` 填入憑證**（金鑰於 [zotero.org/settings/keys](https://www.zotero.org/settings/keys) 取得）：

```bash
ZOTERO_API_KEY=your_key_here
ZOTERO_LIBRARY_ID=your_library_id
ZOTERO_LIBRARY_TYPE=user
```

**3. 安全確認設定**（於專案或已安裝外掛根目錄執行）：

```bash
python -c "from scripts.zotero_client import credentials_status; print(credentials_status())"
```

<sub>找不到金鑰？`credentials_status()` 只顯示啟用來源（環境變數 → `~/.claude/.env` → 舊版 `config.json`），不會印出金鑰值。大量異動前請先備份 `zotero.sqlite`。</sub>

## 補齊唯讀 Zotero MCP 欠缺的能力

| 能力 | 實際功能 |
|---|---|
| **完整讀寫 CRUD** | 桌面版開啟時透過本機 `23119` 快速讀取，寫入則走 Web API（`~100 req / 10 sec`，自動退避）。 |
| **安全合併重複** | `merge_duplicates()` 搬移子項目與 PDF、聯集分類／標籤／關聯、加上 `dc:replaces` 並將重複項移至垃圾桶（可 `restore_item()` 還原）。 |
| **Windows 穩定附檔** | `attach_pdf()` 先以短檔名 `zot_` 暫存，避免長路徑或空格造成靜默失敗。 |
| **缺檔協作找回** | 先檢查下載與 Zotero 儲存目錄，徵得同意後再透過已登入的瀏覽器 MCP 協助下載。 |

## 支援所有 AI CLI

| 工具 | 載入方式 |
|---|---|
| **Claude Code** | 直接使用上方 `ai-research-skills` marketplace 指令安裝。 |
| **Codex CLI** | 將 `skills/zotero-skills/` 與根目錄 `scripts/` 一起複製到 `.agents/skills/zotero-skills/`（或 `~/.codex/skills/zotero-skills/`）；`-C` / `--cd` 僅指定工作目錄。 |
| **Antigravity / Gemini CLI / Cursor** | 將 `skills/zotero-skills/` 與根目錄 `scripts/` 一併複製到 `~/.agents/skills/zotero-skills/`（或專案 `.agents/skills/zotero-skills/`）並於該根目錄執行 Python。 |

## 使用範例

從專案或外掛根目錄執行：

```python
from scripts.zotero_client import ZoteroDualClient

dual = ZoteroDualClient()
results = dual.search("flood risk perception")
dual.create_note("ITEM_KEY", "閱讀筆記", "<p>整理核心架構。</p>")
```

<details>
<summary>雙 API 路由、常用函式與新增文獻範例</summary>

| | 本機 API（`localhost:23119`） | Web API（`api.zotero.org`） |
|---|---|---|
| 讀取 | 快速全文搜尋（未開啟自動切換 Web） | 一般查詢 |
| 寫入 | 不支援（`501`） | 完整 CRUD（`~100 req / 10 sec`） |

`scripts/zotero_client.py` 常用函式：`ZoteroDualClient`、`get_client()`、`get_collection(name)`、`add_note()`、`check_duplicate()`、`check_local_api()`、`safe_api_call()`。

```python
from scripts.zotero_client import get_client

zot = get_client()  # 自動讀取環境變數 / ~/.claude/.env
item = zot.item_template("journalArticle")
item["title"] = "Example Study Title"
item["DOI"] = "10.0000/example-placeholder"
zot.create_items([item])
```

</details>

## 授權

[MIT](LICENSE) · [版本紀錄](CHANGELOG.md) · [技能規範](skills/zotero-skills/SKILL.md)
