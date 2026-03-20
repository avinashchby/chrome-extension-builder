# chrome-extension-builder

Scaffolds production Chrome extensions with Manifest V3 — from popup to DevTools panel — with typed storage, message passing, and Chrome Web Store submission guidance built in.

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Compatible](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini%20CLI%20%7C%20Copilot-green)

## What It Does

MV3 extensions have sharp edges: service workers that terminate after 30 seconds, a CSP that bans `eval`, a permissions model that can get your submission rejected, and three isolated execution contexts that must communicate without type safety by default. This skill encodes the right patterns for all of it — framework selection (WXT, Plasmo, or Vite + CRXJS), typed storage and message passing, declarative network rules, OAuth flows, and a pre-submission checklist that covers every known instant-rejection trigger. The agent reads the full skill before generating any code, so scaffolded output ships ready to load as an unpacked extension, not as a starting point that still needs debugging.

## When to Use This

- You say "chrome extension", "browser extension", "manifest v3", or "mv3 extension"
- You need a specific extension type: popup, sidebar panel, content script, DevTools panel, or new tab override
- You are working with Chrome APIs: `chrome.storage`, `chrome.runtime`, `chrome.tabs`, `chrome.identity`, `chrome.declarativeNetRequest`, `chrome.alarms`
- You mention a build framework by name: WXT, Plasmo, CRXJS
- You want to submit to the Chrome Web Store and need the asset checklist, permission justification guidance, or review timeline
- You are hitting MV3-specific bugs: service worker termination, `return true` missing from async message handlers, `setInterval` dying in the background, or CSP rejecting inline scripts

## Key Features

- Framework decision guide with tradeoffs: WXT (default), Plasmo, and Vite + CRXJS
- Complete typed messaging system across all three extension contexts (popup, background, content script)
- Type-safe storage wrapper using a schema interface — no raw string key access
- Service worker lifecycle patterns: `chrome.alarms` instead of `setInterval`, `chrome.storage.session` for ephemeral state
- Permissions matrix covering low/medium/high CWS review risk, with optional permissions pattern to reduce install friction
- CSP configuration and the sandboxed page workaround for `eval` use cases
- Anti-pattern table mapping eight common MV3 mistakes to their fixes
- Chrome Web Store submission checklist with asset dimensions, store listing limits, and instant-rejection triggers
- Testing setup: Vitest unit tests with a full Chrome API mock, Playwright E2E tests loading the real extension in Chromium

## Quick Start

### Install (copy to your agent's skills directory)

```bash
# Claude Code
cp -r ~/Claude\ Code\ Skills/chrome-extension-builder ~/.claude/skills/

# Or symlink for auto-updates
ln -s ~/Claude\ Code\ Skills/chrome-extension-builder ~/.claude/skills/chrome-extension-builder
```

### For other agents

```bash
# Cursor
cp -r ~/Claude\ Code\ Skills/chrome-extension-builder .cursor/skills/

# Codex CLI
cp -r ~/Claude\ Code\ Skills/chrome-extension-builder .codex/skills/

# Gemini CLI
cp -r ~/Claude\ Code\ Skills/chrome-extension-builder .gemini/skills/
```

## Usage Examples

- "Build a Chrome extension that highlights text on any page and saves selections to a sidebar panel. Use WXT."
- "Scaffold a new tab override extension in TypeScript with sync storage for user settings."
- "Create a DevTools panel extension that reads network requests from the inspected tab."
- "I need a content script extension that blocks tracking requests using declarativeNetRequest. Show me the rules JSON and manifest config."
- "My Chrome extension message handler isn't getting a response — the port closes before the async function returns. What's wrong?"
- "Walk me through packaging and submitting my MV3 extension to the Chrome Web Store."

## Skill Structure

```
chrome-extension-builder/
├── SKILL.md                   (442 lines — core instructions: framework selection, scaffold structure, TypeScript config, storage patterns, message passing, CSP, hot reload, anti-patterns, testing, CWS submission summary)
└── references/
    ├── common-patterns.md     (426 lines — DOM manipulation, shadow DOM UI injection, CSS injection, declarativeNetRequest rules, OAuth 2.0 with Google and GitHub, context menus, badge/notifications, cross-origin fetch, sidebar panel, DevTools panel)
    ├── cws-submission.md      (218 lines — full asset checklist with dimensions, store listing field limits, code review criteria, packaging commands, upload steps, version update process, manual and automated testing checklists)
    ├── messaging-patterns.md  (297 lines — full typed messaging system, send functions for all contexts, background message router with Map-based dispatch, port-based long-lived connections, pitfalls: popup lifecycle, content script injection, service worker restarts, error handling)
    ├── permissions-guide.md   (110 lines — permissions matrix by risk level, optional permissions pattern with runtime request/check, host permission best practices, content script match pattern guidance)
    └── testing-guide.md       (458 lines — Vitest setup with full Chrome API mock, unit tests for storage and messaging, Playwright E2E fixtures for loading extension in real Chromium, popup/options/content script/context menu E2E tests, CI config with xvfb-run for headed mode)
```

Total: 1,951 lines across 6 files.

## Part of Forge Skills

This skill is part of the [Forge Skills](../README.md) collection — 23 production-grade agent skills for modern development.

## License

MIT
