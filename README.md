<div align="center">

English · [繁體中文版](README_zh-TW.md)

[![CI](https://github.com/WenyuChiou/zotero-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/WenyuChiou/zotero-skills/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

![Zotero Skills Dual-API workflow: AI Assistant sends requests through ZoteroDualClient (local read on port 23119, Web API write) to search, create, tag, merge duplicates, and attach PDFs.](docs/images/zotero-skills-cover.svg)

</div>

# Zotero Skills

**Search, organize, merge duplicates, and attach PDFs in your Zotero library by asking your AI assistant.**

Part of [ai-research-skills](https://github.com/WenyuChiou/ai-research-skills).

**Coding & CLI agents**

<img src="docs/images/chips/chip-claude-code.svg" alt="Claude Code" height="28"> <img src="docs/images/chips/chip-codex.svg" alt="Codex" height="28"> <img src="docs/images/chips/chip-gemini.svg" alt="Gemini" height="28"> <img src="docs/images/chips/chip-antigravity.svg" alt="Antigravity" height="28"> <img src="docs/images/chips/chip-cursor.svg" alt="Cursor" height="28"> <img src="docs/images/chips/chip-openclaw.svg" alt="OpenClaw" height="28">

**Personal agents**

<img src="docs/images/chips/chip-claude-duet.svg" alt="Claude Duet" height="28"> <img src="docs/images/chips/chip-muse.svg" alt="Muse" height="28"> <img src="docs/images/chips/chip-grok-bot.svg" alt="Grok Bot" height="28"> <img src="docs/images/chips/chip-dots.svg" alt="dots" height="28">

**Library**

<img src="docs/images/chips/chip-zotero.svg" alt="Zotero" height="28">

## Quick start

**1. Install plugin & dependency (`Python 3.10+`):**

```bash
pip install pyzotero
claude plugin marketplace add WenyuChiou/ai-research-skills
claude plugin install zotero-skills@ai-research-skills --scope user
```

**2. Save credentials in `~/.claude/.env`** (keys from [zotero.org/settings/keys](https://www.zotero.org/settings/keys)):

```bash
ZOTERO_API_KEY=your_key_here
ZOTERO_LIBRARY_ID=your_library_id
ZOTERO_LIBRARY_TYPE=user
```

**3. Verify configuration safely** (run from the repo or installed plugin root):

```bash
python -c "from scripts.zotero_client import credentials_status; print(credentials_status())"
```

<sub>Key not detected? `credentials_status()` prints which source is active (`env` → `~/.claude/.env` → deprecated `config.json`) without revealing your key. Back up `zotero.sqlite` before bulk edits.</sub>

## What it adds beyond read-only Zotero MCP

| Capability | What it does |
|---|---|
| **Full read/write CRUD** | Reads locally on port `23119` when Zotero Desktop is open and writes via the Zotero Web API (`~100 req / 10 sec`, auto-backoff). |
| **Safe duplicate merge** | `merge_duplicates()` moves child notes/PDFs, unions collections/tags/relations, adds `dc:replaces`, and trashes duplicates reversibly (`restore_item()`). |
| **Windows-safe PDF attach** | `attach_pdf()` stages files via a short `zot_`-prefixed name so long/spaced paths don't fail silently. |
| **Missing-PDF recovery** | Checks Downloads and Zotero storage first, then asks before opening a logged-in browser MCP session. |

## Use with any AI CLI

| Client | How to load |
|---|---|
| **Claude Code** | Install via the `ai-research-skills` marketplace command above. |
| **Codex CLI** | Copy `skills/zotero-skills/` and repo-root `scripts/` into `.agents/skills/zotero-skills/` (or `~/.codex/skills/zotero-skills/`); `-C` / `--cd` selects the working directory, not a context file. |
| **Antigravity / Gemini CLI / Cursor** | Copy `skills/zotero-skills/` together with repo-root `scripts/` into `~/.agents/skills/zotero-skills/` (or workspace `.agents/skills/zotero-skills/`) and run Python from that root. |

## Usage example

Run from the repository or plugin root:

```python
from scripts.zotero_client import ZoteroDualClient

dual = ZoteroDualClient()
results = dual.search("flood risk perception")
dual.create_note("ITEM_KEY", "Reading note", "<p>Summarizes core framework.</p>")
```

<details>
<summary>Dual-API routing, helper functions & create-item example</summary>

| | Local API (`localhost:23119`) | Web API (`api.zotero.org`) |
|---|---|---|
| Read | Fast full-text search (auto-fallback if closed) | Standard queries |
| Write | Not supported (`501`) | Full CRUD (`~100 req / 10 sec`) |

Helpers in `scripts/zotero_client.py`: `ZoteroDualClient`, `get_client()`, `get_collection(name)`, `add_note()`, `check_duplicate()`, `check_local_api()`, `safe_api_call()`.

```python
from scripts.zotero_client import get_client

zot = get_client()  # reads env / ~/.claude/.env automatically
item = zot.item_template("journalArticle")
item["title"] = "Example Study Title"
item["DOI"] = "10.0000/example-placeholder"
zot.create_items([item])
```

</details>

## License

[MIT](LICENSE) · [Changelog](CHANGELOG.md) · [Skill rules](skills/zotero-skills/SKILL.md)
