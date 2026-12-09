# HANDOVER — Havoc Party website (GitHub Pages)

**Canonical project handover lives in the GAME repo:**
`E:\Sausage Game\sausage battle game\project-files (1)\AI_HANDOVER.md`
(read its top "⭐⭐ COMPLETE TAKEOVER BRIEF — 2026-12-09" first — this file
only covers the website slice).

## What this repo is
Static marketing/legal site for "Havoc Party: Knockout Arena" (SheGoz
Technologies). Pure HTML/CSS/JS — no build step, no framework, no secrets.

- Repo: `E:\Sausage Game\havoc-party-site` → remote
  `https://github.com/gia747/havoc-party` → live at
  `https://gia747.github.io/havoc-party/` (GitHub Pages auto-deploys `main`).

## Files & what they do
| File | Purpose |
|---|---|
| `index.html` | Landing — download links (Play/itch/GJ/TestFlight), features, embedded YouTube gameplay video (youtube-nocookie iframe below the buttons) |
| `privacy.html` | Privacy policy — **REFERENCED BY THE LIVE AdMob GDPR CONSENT MESSAGE** — never move/rename/break this URL |
| `terms.html` | Terms of service |
| `disclaimer.html` | Legal disclaimer |
| `verify.html` | Domain verification page(s) |
| `ts-bridge.html` | Cloudflare Turnstile hosted-bridge page — the iOS/Electron path posts widget events to the app via postMessage (`bh-ts` messages, TS_BRIDGE_ORIGIN in the game repo BootGate.tsx). Keep CORS/origin handling intact. |
| `lang.js` | Site i18n strings (all languages) |
| `style.css` | Site styles |
| `icon.png` | Game icon |

## Deploy = git push
`git add -A && git commit -m "…" && git push` — Pages rebuilds in ~1 min.
Verify the LIVE url afterwards, not just the file.

## Hard rules
- `privacy.html` URL is load-bearing (AdMob GDPR message points at it).
- Keep the youtube-nocookie embed domain (privacy-friendly, GDPR-aligned).
- No secrets in this repo — it's a PUBLIC site.
- Owner rules: read code before editing; verify live after pushing.

## Linked accounts
GitHub `gia747` owns the repo/Pages. Play listing links here; AdMob GDPR
message links `privacy.html`; the game's ts-bridge posts to
`ts-bridge.html` on iOS/Electron.
