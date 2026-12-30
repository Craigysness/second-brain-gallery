# Second Brain (Google AI Edge Gallery Skill)

Offline personal knowledge manager for **Google AI Edge Gallery** on Android using the **PARA** methodology (`Projects`, `Areas`, `Resources`, `Archives`), powered by **SQLite WASM + IndexedDB** with zero external CDN dependencies.

## Install in Google AI Edge Gallery
1. Open **Agent Skills** → tap **Skills** → tap **(+)** → **Load skill from URL**.
2. Paste the GitHub Pages URL pointing to this skill folder (not the GitHub repo URL).

## What Was Fixed vs. Upstream
Adapted from [`uussnn/second-brain`](https://github.com/uussnn/second-brain) (Apache 2.0):
- Unquoted `SKILL.md` frontmatter (`name` / `description`) for Gallery's line-based parser
- English `description` and `run_js` instructions for reliable triggering on Gemma 4 (E2B/E4B)
- Added `window.ai_edge_gallery_get_result(data, secret)` entrypoint and `dbReady` initialization promise
- Added forgiving `parseToolPayload()` fallback parser for malformed JSON from small on-device models
- Added tool-name alias map (`save_para` → `save_to_para`, etc.)
- Compact `save_to_para` receipt JSON (`ok`, `id`, `category`, `tags`, `chars`) to reduce TTFT and prevent read-back loops
- Capped `retrieve_memory` to `LIMIT 3` with 1,000-character previews
- Explicit error messages for Android intents and `evolve_code` (unsupported in Gallery's third-party skill sandbox)
- Removed unrelated server/web files from the runtime package

## License
Apache License 2.0 — see [LICENSE](LICENSE). Original work by `uussnn`.
