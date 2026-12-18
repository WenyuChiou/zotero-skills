# Zotero Skills — Full Zotero CRUD for AI Coding Assistants

[![CI](https://github.com/WenyuChiou/zotero-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/WenyuChiou/zotero-skills/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> [繁體中文版](README_zh-TW.md)

Give AI coding assistants complete read/write control over your Zotero library through **dual-API routing** (fast local reads on port `23119` + Zotero Web API writes).

> Part of [ai-research-skills](https://github.com/WenyuChiou/ai-research-skills) and featured in §13 of the [agentic AI learning roadmap](https://github.com/WenyuChiou/awesome-agentic-ai-zh).

---

## Quick start

**1. Install plugin & dependency (`Python 3.10+`):**

```bash
pip install pyzotero
claude plugin marketplace add WenyuChiou/ai-research-skills
claude plugin install zotero-skills@ai-research-skills --scope user
```

**2. Configure credentials in `~/.claude/.env`** (keys from [zotero.org/settings/keys](https://www.zotero.org/settings/keys)):

```bash
ZOTERO_API_KEY=your_key_here
ZOTERO_LIBRARY_ID=your_library_id
ZOTERO_LIBRARY_TYPE=user
```

**3. Verify safely without printing secrets** (from the repo or resolved plugin root):

```bash
python -c "from scripts.zotero_client import credentials_status; print(credentials_status())"
```

> Credential resolution order: **environment variables → `~/.claude/.env` → deprecated `config.json`**. Never echo keys into chat or commit `config.json`.

---

## What it unlocks beyond read-only Zotero MCP

| Capability | Why agents need this skill |
|---|---|
| **Writes even when MCP is read-only** | Routes creates, tags, notes, and moves through `ZoteroDualClient`'s own Web API key while reading locally when Zotero Desktop is open. |
| **Safe duplicate merging** | `ZoteroDualClient.merge_duplicates()` moves children, unions collections/tags/relations, adds `dc:replaces`, and trashes duplicates reversibly (`restore_item()`). |
| **Reliable Windows PDF attachments** | `ZoteroDualClient.attach_pdf()` stages files to a short `zot_`-prefixed path first and surfaces failures instead of failing silently on long/spaced paths. |
| **Missing-PDF guided recovery** | Checks Downloads and Zotero storage before asking to use your logged-in browser MCP session. |

---

## Use with any AI CLI

| Client | How to load |
|---|---|
| **Claude Code** | Install via `ai-research-skills` marketplace above (legacy `~/.claude/skills/zotero-skills` clones scan only one level deep and should be removed). |
| **Antigravity** | Run `ai-research-skills` `deploy.*`, or copy `skills/zotero-skills/` **together with the repo-root `scripts/` directory** into `~/.agents/skills/zotero-skills/` (global) or `.agents/skills/zotero-skills/` (workspace) so `scripts/zotero_client.py` sits alongside `SKILL.md`; run `from scripts.zotero_client import ...` from that directory (needed for `credentials_status()`, search, and writes). |
| **Codex CLI** | Copy `skills/zotero-skills/` and repo-root `scripts/` into `.agents/skills/zotero-skills/` (or `~/.codex/skills/zotero-skills/`) and run Python from that directory (`-C` / `--cd` sets working directory, not a context file). |
| **Gemini CLI / Cursor / Windsurf** | Copy `skills/zotero-skills/` (`SKILL.md`, `references/`) **together with repo-root `scripts/`** into workspace `.agents/skills/zotero-skills/` or global `~/.agents/skills/zotero-skills/` (`~/.gemini/skills/zotero-skills/` for Gemini CLI global installs), then run `from scripts.zotero_client import ...` from that skill root. |

---

## Usage example

Run from the repo or resolved plugin root (which includes `scripts/`):

```python
from scripts.zotero_client import ZoteroDualClient

dual = ZoteroDualClient()
print(f"Local API available: {dual.local_available}")

results = dual.search("flood risk perception")        # local API if open, Web fallback
dual.create_note("I3P2J58S", "Section 2", "<p>Discusses PMT framework.</p>")
```

<details>
<summary>Dual-API routing details, helper functions & create/tag examples</summary>

### Dual-API routing

| | Local API (`localhost:23119`) | Web API (`api.zotero.org`) |
|---|---|---|
| Read | Fast local full-text search (auto-fallback if closed) | Standard queries |
| Write | Not supported (`501`) | Full CRUD (~100 req / 10 sec; automatic backoff) |
| Auth | `Zotero-Allowed-Request: true` | `Zotero-API-Key` header |

### Helper reference (`scripts/zotero_client.py`)

| Symbol | Role |
|---|---|
| `ZoteroDualClient` | Auto-routing client (local read + Web write + `merge_duplicates` / `attach_pdf`) |
| `get_client()` | Configured `pyzotero.Zotero` Web API client |
| `get_collection(name)` | Look up collection key by display name |
| `add_note(zot, item_key, content)` | Attach child HTML note to an item |
| `check_duplicate(zot, title, doi)` | Detect existing item by title or DOI |
| `check_local_api(timeout, library_id)` | Probe local Zotero Desktop API reachability |
| `safe_api_call(func)` | Rate-limit-aware retry wrapper |

### Create journal article & search by tag (`pyzotero`)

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

## Project structure

```text
zotero-skills/
├── .claude-plugin/plugin.json    # Marketplace manifest (v0.4.0)
├── scripts/zotero_client.py      # ZoteroDualClient, rate limiting, credentials_status()
├── scripts/add_literature.py     # Batch import helper
└── skills/zotero-skills/
    ├── SKILL.md                  # Operating & safety rules
    └── references/               # CRUD, error handling, endpoint & item-type guides
```

## License

MIT
