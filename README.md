# Second Brain (Google AI Edge Gallery Edition)

> **Derivative Work Notice (Apache 2.0):** This repository is a standalone, modified adaptation of [`uussnn/second-brain`](https://github.com/uussnn/second-brain) by **uussnn**, licensed under the [Apache License 2.0](LICENSE). All original Russian author rules and historical frontmatter are preserved at the bottom of `SKILL.md`.

An offline personal knowledge manager for **Google AI Edge Gallery** on Android using the **PARA** methodology (`Projects`, `Areas`, `Resources`, `Archives`), powered by **SQLite WASM + IndexedDB** with zero external CDN dependencies.

---

## Install in Google AI Edge Gallery (One-Tap URL)

1. Open **Google AI Edge Gallery → Agent Skills**.
2. Tap **Skills → (+)** → **Load skill from URL**.
3. Paste:
   ```text
   https://craigysness.github.io/second-brain-gallery/
   ```
4. *(If you previously imported a local `second-brain` copy, remove it first to avoid a name collision.)*

Your saved notes are stored locally on your device inside Gallery's WebView **IndexedDB** — nothing is ever uploaded to this repository.

---

## Why the Original Repo Failed in Google AI Edge Gallery

After auditing both `uussnn/second-brain` and the Android source code of [`google-ai-edge/gallery`](https://github.com/google-ai-edge/gallery), these exact incompatibilities were found:

1. **`Failed to load skill`:** Gallery's `SkillManager.convertSkillMdToProto` does not strip double quotes from YAML values. `name: "second-brain"` stored literal quotes, failing `SlashSkillMatcher` lookups.
2. **`No relevant skills found`:** `trigger_phrases` is ignored by Gallery, and the Russian-only `description` failed to match English user prompts on small on-device models (E2B/E4B).
3. **Wrong JS execution contract:** `scripts/index.html` exposed `window.onToolCall(toolName, parameters)`, whereas Gallery polls for `window.ai_edge_gallery_get_result(data, secret)` and expects `{ "result": "..." }` or `{ "error": "..." }`.
4. **Missing `run_js` instructions:** `SKILL.md` told the LLM to invoke `save_to_para` / `retrieve_memory` directly instead of calling Gallery's `run_js(skillName, scriptName, data)` tool.
5. **URL import failures (`SKILL.md not found`):** Standard GitHub URLs and `raw.githubusercontent.com` serve files as `text/plain` instead of proper MIME types for WebView execution. Hosting via **GitHub Pages + `.nojekyll`** resolves this.
6. **Unrelated repository files:** The upstream repo also contained an unrelated Python/PostgreSQL/Telegram/Jinja2 server stack (`app/`, `db/`, `site/`, `docker-compose.yml`, etc.), Node.js scripts (`scripts/main.js`), and unused `assets/*.json` schemas.

---

## Complete List of Changes Made

### `SKILL.md` (marked per Apache 2.0 §4(b))
- Removed surrounding double quotes from `name: second-brain` and `description:`.
- Translated the `description` and runtime instructions from **Russian to English** while preserving the original Russian frontmatter and `Discovered Rules` inside `Original Author Notes & Discovered Rules (Preserved)`.
- Rewrote tool-calling instructions for Gallery's `run_js` contract (`skillName: second-brain`, `scriptName: index.html`, JSON `data` payloads for `save_to_para` and `retrieve_memory`).
- Added explicit token-efficiency and reliability rules:
  - Do **not** call `retrieve_memory` right after `save_to_para` (eliminates redundant read-backs and repetition glitches).
  - Include a clear 2–3 sentence summary when the user asked to look up/research something, followed by a short save confirmation (ID, category, tags).
  - Only output Markdown tables when explicitly requested, with each row on its own line.
  - Copy all dates, years, and numbers verbatim from source tool outputs.
- Documented Gallery's Android sandbox limitations for unsupported native intents and `evolve_code`.

### `scripts/index.html` (marked per Apache 2.0 §4(b))
- Added the required `window['ai_edge_gallery_get_result'] = async (data, secret) => { ... }` entrypoint delegating to `window.onToolCall`.
- Wrapped `initSqlJs` + IndexedDB restore in an awaited `dbReady` Promise to prevent initialization race conditions.
- Normalized all responses to Gallery's `{ "result": "..." }` / `{ "error": "..." }` JSON format.
- Added **`parseToolPayload()`** forgiving fallback parser to recover from malformed JSON emitted by small on-device models (unescaped quotes/newlines in code snippets or stray trailing `)`).
- Added a **tool-name alias map** so minor E4B typos don't cause retry loops (e.g., `save_para`, `save`, `save_note`, `save_memory` → `save_to_para`; `search`, `search_memory`, `get_memory`, `find_memory` → `retrieve_memory`).
- Updated **`save_to_para`** to validate inputs, query `SELECT last_insert_rowid()`, and return a compact confirmation receipt (`ok`, `id`, `category`, `tags`, `chars`, `note`) instead of echoing the full note body back into the context window.
- Updated **`retrieve_memory`** to return `id`, `category`, `content`, `tags`, `date` with parameterized SQL (`?`), `LIMIT 3`, and a `MAX_PREVIEW_CHARS = 1000` character preview cap.
- Replaced blocked `window.open('intent:...')` calls and the unexecuted `EVOLVE` stub with explicit `{ "error": "..." }` messages explaining the sandbox restriction.

### Packaging & Hosting
- Removed unrelated server/web/unused dev files from the runtime package.
- Added empty `.nojekyll` file so GitHub Pages serves raw `SKILL.md` and assets cleanly.
- Kept `scripts/vendor/sql-wasm.js` and `scripts/vendor/sql-wasm.wasm` unmodified for 100% offline execution.
- Kept the original Apache 2.0 `LICENSE` file.

---

## On-Device Benchmark (`Gemma-4-E4B-it`, Android GPU)

3-step chain: `query-wikipedia` → `second-brain` → `qr-code` (5 skills active, `MCP: 0`):

| Metric | Before compact receipts | After compact receipts |
|---|---:|---:|
| **Total Time** | `3.6 min` | **`1.6 min`** |
| **TTFT** | `176.3s` | **`87.0s`** |
| **Context Used** | `4,627 / 9,959` (46%) | **`4,197 / 9,959` (42%)** |
| **RAM** | `7.24 GB` (70%) | **`6.57 GB` (64%)** |
| **`second-brain` calls** | ×2 (save + redundant read-back) | **×1 (save only)** |

*Tip:* In Gallery's model settings, lowering **Temperature** from `1.0` to `0.2–0.4` (and keeping max tokens `≤ 9,959`) significantly improves tool-calling accuracy on E4B.

---

## What Works vs. Gallery Sandbox Limits

| Tool / Feature | Status | Notes |
|---|---|---|
| `save_to_para` | Supported | Offline SQLite WASM + IndexedDB persistence |
| `retrieve_memory` | Supported | Parameterized SQL `LIKE` search (not vector embeddings) |
| `create_calendar_event` | Not supported | WebView blocks `intent:`; `run_intent` is built-in skills only |
| `send_sms` | Not supported | Same restriction |
| `create_contact` | Not supported | Not in Gallery's `IntentHandler` |
| `set_alarm` | Not supported | Not in Gallery's `IntentHandler` |
| `device_control` | Not supported | Not in Gallery's `IntentHandler` |
| `evolve_code` | Not supported | Skill files are read-only from the WebView sandbox |

---

## Repository Contents

```text
.
├── .nojekyll
├── LICENSE
├── README.md
├── SKILL.md
└── scripts/
    ├── index.html
    └── vendor/
        ├── sql-wasm.js
        └── sql-wasm.wasm
```

## License

Apache License 2.0 — see [LICENSE](LICENSE). Original work by [`uussnn`](https://github.com/uussnn/second-brain).
