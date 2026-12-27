---
name: article-sweeper
description: "Summarize open article/browser tabs (Thorium, Chrome, Brave, Edge, Firefox), sweep tabs, append to dated desktop file, close summarized tabs, restart browser in dev mode."
license: MIT
allowed-tools: Bash Read Edit Write Task WebFetch WebSearch
metadata:
  version: "1.21.0"
  tags: "browser,tabs,summarize,thorium,chromium,firefox"
---

# Article Sweeper

Summarize open article tabs, append them to today's desktop file, and close only the summarized tabs.
Full details, commands, and edge cases: [references/FULL.md](references/FULL.md).

## Flow

1. Pick execution mode. Default: local scripts. Use Browser Use or Computer Use only on explicit request.
2. Scope browsers. User-named browsers only; else all detected browsers.
3. Detect browsers, then enumerate live tabs. Prefer CDP over session files.
4. Classify each tab with `sweep_lib.classify_tabs_typed()` first. Use model judgment only for `unsure`.
5. Fetch articles in parallel with `scripts/fetch_articles.py`. Summarize each unique article.
6. Append entries to today's `summary article YYYY-MM-DD.txt` on Desktop. Do not modify other files.
7. Close only summarized tabs. Verify the rest stay open.
8. Restart browser in dev mode only if asked (`references/dev-mode.md`).

## Shipped scripts — do not rewrite

| Script | Use |
|---|---|
| `rules.json` | Classification rules. Edit rules here, not in prose. |
| `scripts/sweep_lib.py` | Core: URL normalize/dedupe, classifier, validation, atomic append, redaction. |
| `scripts/list_cdp_tabs.py` | List live CDP tabs as JSON. |
| `scripts/cdp_forms.py` | CDP WebSocket client and dirty-form probe. |
| `scripts/cdp_close.py` | Close tabs with safety checks. |
| `scripts/decode_firefox_session.py` | Decode Firefox session copy. Needs `lz4`. |
| `scripts/fetch_articles.py` | Parallel fetch and text extraction. |

## Rules

- Prefer CDP to session files.
- Validate endpoint identity with `--check-endpoint` when port is not fresh.
- Only close tabs that got a summary entry. Keep never-close and blocklist tabs open.
- Keep the desktop file append-only.
- Delete scratch captures (`$SCRATCH/cdp*.json`, Firefox `*.copy.jsonlz4`, dev logs) at end of every run — they can contain tokens/session data.
- Local scripts are the default because they use fewer tokens.
- Browser-specific paths and close flow: `references/chromium.md`, `references/firefox.md`, `references/dev-mode.md`.
- Safety details: `references/FULL.md` section 8.
- If `cdp_close.py` skips every tab with `no-websocket-url` (browser doesn't publish `webSocketDebuggerUrl`), re-run with `--no-form-guard` — but only after seeing that message; Thorium and Edge publish it normally, so the guard works there and skipping it removes real protection.
