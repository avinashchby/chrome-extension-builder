---
name: chrome-extension-builder
description: "Scaffolds production Chrome extensions with Manifest V3. Covers all extension types: popup, sidebar panel, content script, background service worker, devtools panel, new tab override. Includes TypeScript + Chrome types, build system (WXT/Plasmo/Vite+CRXJS), storage API patterns, message passing, CSP config, hot reload, permissions guidance, Chrome Web Store submission, and anti-patterns. Triggers: chrome extension, browser extension, manifest v3, content script, popup extension, sidebar panel, devtools extension, new tab override, chrome storage, message passing, chrome web store, extension permissions, CRXJS, WXT, Plasmo, service worker extension, chrome API, extension scaffold, build chrome extension, mv3 extension"
---

# Chrome Extension Builder — Manifest V3

Read this entire file before generating any code. Follow every instruction precisely.

For detailed reference on specific topics, read files in `references/` as needed during generation.

---

## Decision: Choose a Build Framework

Ask the user which framework to use. Present these three options with tradeoffs:

| Framework | Best For | Tradeoff |
|-----------|----------|----------|
| **WXT** | Multi-browser, file-based routing, auto-imports | Opinionated structure, newer ecosystem |
| **Plasmo** | React-first, declarative content scripts, CSUI | Heavier bundle, React-coupled |
| **Vite + CRXJS** | Maximum control, minimal abstraction | Manual config, no content script HMR |

Default to **WXT** when the user has no preference. Why: it supports all browsers, has the best DX for MV3, handles service worker quirks automatically, and stays framework-agnostic.

---

## Scaffold Structure

Generate the following structure adapted to the chosen framework. This example uses WXT:

```
project-name/
├── wxt.config.ts
├── package.json
├── tsconfig.json
├── .env.example
├── assets/
│   ├── icon-16.png
│   ├── icon-32.png
│   ├── icon-48.png
│   └── icon-128.png
├── entrypoints/
│   ├── popup/
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── style.css
│   ├── background.ts
│   ├── content.ts
│   └── options/
│       ├── index.html
│       └── main.ts
├── lib/
│   ├── storage.ts
│   ├── messaging.ts
│   └── constants.ts
├── tests/
│   └── storage.test.ts
└── .output/            # build artifacts, gitignored
```

### Extension Type Entrypoints

Generate only the entrypoints the user requests. Map user intent to entrypoints:

| User Wants | Entrypoints to Generate |
|------------|------------------------|
| Popup extension | `entrypoints/popup/`, `entrypoints/background.ts` |
| Sidebar panel | `entrypoints/sidepanel/`, `entrypoints/background.ts` |
| Content script only | `entrypoints/content.ts`, `entrypoints/background.ts` |
| DevTools panel | `entrypoints/devtools/`, `entrypoints/devtools-panel/`, `entrypoints/background.ts` |
| New tab override | `entrypoints/newtab/`, `entrypoints/background.ts` |
| Full extension | All of the above |

Always generate `background.ts`. Why: MV3 requires a service worker for alarms, message routing, and lifecycle management. Even "simple" extensions need it for reliable operation.

---

## TypeScript Configuration

```jsonc
// tsconfig.json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "esModuleInterop": true,
    "jsx": "react-jsx",           // only if using React
    "types": ["chrome-types"]     // NOT @types/chrome — chrome-types is more current
  },
  "include": ["entrypoints/**/*", "lib/**/*"]
}
```

Use `chrome-types` over `@types/chrome`. Why: `chrome-types` is auto-generated from Chromium source, always current with the latest APIs. `@types/chrome` is community-maintained and lags behind.

---

## Manifest V3 Configuration

For WXT, the manifest is generated from `wxt.config.ts`:

```ts
// wxt.config.ts
import { defineConfig } from "wxt";

export default defineConfig({
  manifest: {
    name: "Extension Name",
    description: "Clear description under 132 characters for Chrome Web Store",
    permissions: [],       // start empty, add only what's needed
    host_permissions: [],  // prefer optional_permissions when possible
  },
  runner: {
    startUrls: ["https://example.com"], // opens on dev start
  },
});
```

### Permissions — Minimal by Default

Start with zero permissions. Add only when the code requires them. For each permission added, include a code comment explaining why.

Refer to `references/permissions-guide.md` for the full permissions matrix, descriptions, and Chrome Web Store review impact.

Key rules:
- Prefer `optional_permissions` + `chrome.permissions.request()` over static permissions. Why: reduces install friction and avoids triggering CWS review flags.
- Never request `<all_urls>`. Use specific host patterns.
- `activeTab` replaces broad host permissions for click-triggered actions.
- `storage` is always safe — it accesses only extension-scoped storage.

---

## Storage Patterns

```ts
// lib/storage.ts

/** Typed wrapper around chrome.storage. Prevents raw string key access. */
interface StorageSchema {
  userSettings: { theme: "light" | "dark"; fontSize: number };
  cache: { data: unknown; expiresAt: number };
  onboardingComplete: boolean;
}

type StorageArea = "local" | "sync";

async function getStorage<K extends keyof StorageSchema>(
  key: K,
  area: StorageArea = "local"
): Promise<StorageSchema[K] | undefined> {
  const result = await chrome.storage[area].get(key);
  return result[key] as StorageSchema[K] | undefined;
}

async function setStorage<K extends keyof StorageSchema>(
  key: K,
  value: StorageSchema[K],
  area: StorageArea = "local"
): Promise<void> {
  await chrome.storage[area].set({ [key]: value });
}

/** Listen for storage changes with type safety. */
function onStorageChange<K extends keyof StorageSchema>(
  key: K,
  callback: (newValue: StorageSchema[K], oldValue: StorageSchema[K]) => void,
  area: StorageArea = "local"
): void {
  chrome.storage.onChanged.addListener((changes, areaName) => {
    if (areaName === area && key in changes) {
      callback(
        changes[key].newValue as StorageSchema[K],
        changes[key].oldValue as StorageSchema[K]
      );
    }
  });
}

export { getStorage, setStorage, onStorageChange };
export type { StorageSchema };
```

Use `sync` for user preferences (syncs across devices, 100KB limit). Use `local` for caches and large data (10MB limit). Never store secrets in either — they are not encrypted.

---

## Message Passing

Refer to `references/messaging-patterns.md` for the full typed messaging system.

Core pattern — type-safe message router:

```ts
// lib/messaging.ts

type MessageMap = {
  GET_PAGE_DATA: { url: string };
  SAVE_SELECTION: { text: string; source: string };
  TOGGLE_FEATURE: { enabled: boolean };
};

type ResponseMap = {
  GET_PAGE_DATA: { title: string; content: string };
  SAVE_SELECTION: { success: boolean };
  TOGGLE_FEATURE: { acknowledged: boolean };
};

type MessageType = keyof MessageMap;

interface TypedMessage<T extends MessageType> {
  type: T;
  payload: MessageMap[T];
}

/** Send message from content script or popup to background. */
async function sendMessage<T extends MessageType>(
  type: T,
  payload: MessageMap[T]
): Promise<ResponseMap[T]> {
  return chrome.runtime.sendMessage({ type, payload });
}

/** Send message from background to a specific tab's content script. */
async function sendToTab<T extends MessageType>(
  tabId: number,
  type: T,
  payload: MessageMap[T]
): Promise<ResponseMap[T]> {
  return chrome.tabs.sendMessage(tabId, { type, payload });
}

export { sendMessage, sendToTab };
export type { MessageMap, ResponseMap, TypedMessage, MessageType };
```

Background listener pattern:

```ts
// entrypoints/background.ts
import type { TypedMessage, MessageType, ResponseMap } from "@/lib/messaging";

type Handler<T extends MessageType> = (
  payload: TypedMessage<T>["payload"],
  sender: chrome.runtime.MessageSender
) => Promise<ResponseMap[T]>;

const handlers: Partial<{ [K in MessageType]: Handler<K> }> = {
  GET_PAGE_DATA: async (payload) => {
    const tab = await chrome.tabs.query({ url: payload.url });
    return { title: tab[0]?.title ?? "", content: "" };
  },
};

chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  const { type, payload } = message as TypedMessage<MessageType>;
  const handler = handlers[type];
  if (handler) {
    (handler as Handler<typeof type>)(payload, sender).then(sendResponse);
    return true; // keeps the message channel open for async response
  }
});
```

Critical: always `return true` from `onMessage` when responding asynchronously. Omitting this causes the port to close before the response sends — the most common MV3 messaging bug.

---

## Content Security Policy

```jsonc
// In manifest or wxt.config.ts
{
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'; style-src 'self' 'unsafe-inline'",
    "sandbox": "sandbox allow-scripts; script-src 'self' 'unsafe-eval'"
  }
}
```

MV3 forbids `unsafe-eval` on extension pages. If the user needs `eval` (e.g., for a code playground), use a sandboxed page and communicate via `postMessage`. Never attempt to relax CSP on extension pages — Chrome will reject the submission.

---

## Hot Reload / Development

WXT and Plasmo provide HMR out of the box. For Vite + CRXJS:

```ts
// vite.config.ts
import { crx } from "@crxjs/vite-plugin";
import { defineConfig } from "vite";
import manifest from "./manifest.json";

export default defineConfig({
  plugins: [crx({ manifest })],
  server: {
    port: 5173,
    strictPort: true,
    hmr: { port: 5173 },
  },
});
```

Run `npm run dev` to start. Load the `dist/` folder as an unpacked extension. Changes to popup/options pages hot-reload. Content script changes require page refresh. Background service worker changes require extension reload (automatic with WXT/CRXJS).

---

## Common Patterns

Refer to `references/common-patterns.md` for full implementations of:
- DOM manipulation from content scripts
- Page CSS injection and modification
- Network request interception via `chrome.declarativeNetRequest`
- OAuth 2.0 flow using `chrome.identity.launchWebAuthFlow`
- Context menu integration
- Badge and notification management
- Cross-origin fetch from background service worker

### Service Worker Lifecycle (MV3-Specific)

The background service worker terminates after ~30 seconds of inactivity. Handle this:

```ts
// entrypoints/background.ts

// Use chrome.alarms instead of setInterval — intervals die with the worker
chrome.alarms.create("periodic-sync", { periodInMinutes: 1 });
chrome.alarms.onAlarm.addListener((alarm) => {
  if (alarm.name === "periodic-sync") {
    performSync();
  }
});

// Persist state to storage, not in-memory variables
// BAD: let counter = 0;  // resets when worker restarts
// GOOD: use chrome.storage.session for ephemeral state
chrome.storage.session.setAccessLevel({
  accessLevel: "TRUSTED_AND_UNTRUSTED_CONTEXTS",
});
```

---

## Chrome Web Store Submission

Refer to `references/cws-submission.md` for the full checklist. Summary:

### Required Assets
- Icon: 128x128 PNG (store listing), plus 16/32/48 for extension bar
- Screenshots: 1280x800 or 640x400, minimum 1, maximum 5
- Promotional tile (optional): 440x280 small, 920x680 large
- Privacy policy URL if using `identity`, `history`, `bookmarks`, or remote code

### Submission Blockers (Instant Rejection)
1. Remote code execution — no fetching JS to execute
2. Overly broad permissions without justification
3. Missing or vague privacy policy when handling user data
4. Obfuscated code — submit readable source
5. Single-purpose violation — each extension must do one thing

### Review Timeline
- First submission: 1-3 business days typical, up to 2 weeks
- Updates: usually same-day to 1 day
- Automated rejection: immediate, with reason code

---

## Anti-Patterns — Rejection Triggers

| Anti-Pattern | Why It Fails | Fix |
|---|---|---|
| `fetch(url).then(eval)` | Remote code execution ban | Bundle all code at build time |
| `"permissions": ["<all_urls>"]` | Overly broad access | Use `activeTab` or specific hosts |
| `"permissions": ["tabs"]` without need | Accesses all tab URLs = browsing history | Only request if reading `tab.url` |
| Inline `<script>` in extension HTML | CSP violation in MV3 | Move to external `.js` files |
| `setInterval` in service worker | Worker terminates, timer dies | Use `chrome.alarms` API |
| Storing tokens in `chrome.storage` | Not encrypted, extractable | Use `chrome.identity` or session storage |
| Webpack `eval` devtool | CSP blocks eval in extensions | Use `devtool: 'cheap-module-source-map'` |
| Content script modifying `window` globals | Page isolation prevents it | Use `chrome.scripting.executeScript` with `world: "MAIN"` |

---

## Testing

```ts
// tests/storage.test.ts — example using vitest with chrome mock
import { describe, it, expect, vi, beforeEach } from "vitest";

// Mock chrome API before imports
const mockStorage: Record<string, unknown> = {};
vi.stubGlobal("chrome", {
  storage: {
    local: {
      get: vi.fn((key: string) =>
        Promise.resolve({ [key]: mockStorage[key] })
      ),
      set: vi.fn((items: Record<string, unknown>) => {
        Object.assign(mockStorage, items);
        return Promise.resolve();
      }),
    },
    onChanged: { addListener: vi.fn() },
  },
});

import { getStorage, setStorage } from "../lib/storage";

describe("storage", () => {
  beforeEach(() => {
    Object.keys(mockStorage).forEach((k) => delete mockStorage[k]);
  });

  it("round-trips a value", async () => {
    await setStorage("onboardingComplete", true);
    const result = await getStorage("onboardingComplete");
    expect(result).toBe(true);
  });
});
```

Use `vitest` for unit tests. Use Playwright with `--load-extension` flag for E2E tests against a real browser. Refer to `references/testing-guide.md` for the full E2E setup.

---

## Generation Checklist

Before delivering code to the user, verify:

- [ ] `manifest_version: 3` is set
- [ ] Permissions array contains only what the code actually calls
- [ ] No `eval`, `new Function`, or remote script loading
- [ ] Background script uses `chrome.alarms` instead of `setInterval`/`setTimeout` for recurring tasks
- [ ] All message handlers return `true` for async responses
- [ ] Storage access uses typed wrapper, not raw string keys
- [ ] Icons exist at all four sizes (16, 32, 48, 128)
- [ ] CSP does not include `unsafe-eval` on extension pages
- [ ] `.env.example` exists if any API keys are used
- [ ] Tests exist for storage and messaging logic
