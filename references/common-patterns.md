# Common Chrome Extension Patterns

## DOM Manipulation from Content Scripts

Content scripts run in an isolated world — they share the page DOM but not JavaScript globals.

### Safe DOM Reading

```ts
// entrypoints/content.ts

function extractPageData(): { title: string; headings: string[] } {
  const title = document.title;
  const headings = Array.from(document.querySelectorAll("h1, h2, h3")).map(
    (el) => el.textContent?.trim() ?? ""
  );
  return { title, headings };
}

// Observe DOM changes for SPAs that modify content dynamically
function observeDOM(
  selector: string,
  callback: (elements: Element[]) => void
): MutationObserver {
  const observer = new MutationObserver(() => {
    const elements = Array.from(document.querySelectorAll(selector));
    if (elements.length > 0) {
      callback(elements);
    }
  });

  observer.observe(document.body, {
    childList: true,
    subtree: true,
  });

  return observer;
}
```

### Injecting UI into Pages (Content Script UI)

```ts
// Create a shadow DOM container to isolate extension styles from page styles.
// Without shadow DOM, page CSS bleeds into extension UI and vice versa.

function createExtensionUI(): ShadowRoot {
  const host = document.createElement("div");
  host.id = "my-extension-root";
  const shadow = host.attachShadow({ mode: "closed" });

  const style = document.createElement("style");
  style.textContent = `
    .extension-panel {
      position: fixed;
      top: 10px;
      right: 10px;
      width: 350px;
      background: white;
      border: 1px solid #ccc;
      border-radius: 8px;
      padding: 16px;
      z-index: 2147483647;
      font-family: system-ui, sans-serif;
      box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    }
  `;
  shadow.appendChild(style);

  const panel = document.createElement("div");
  panel.className = "extension-panel";
  shadow.appendChild(panel);

  document.body.appendChild(host);
  return shadow;
}
```

## CSS Injection and Page Modification

### Static CSS via Manifest

```jsonc
// In manifest content_scripts
{
  "content_scripts": [{
    "matches": ["https://example.com/*"],
    "css": ["styles/override.css"],
    "run_at": "document_start"
  }]
}
```

Use `document_start` for CSS to prevent flash of unstyled content (FOUC).

### Programmatic CSS Injection

```ts
// From background service worker
async function injectCSS(tabId: number, css: string): Promise<void> {
  await chrome.scripting.insertCSS({
    target: { tabId },
    css,
  });
}

// Remove injected CSS
async function removeCSS(tabId: number, css: string): Promise<void> {
  await chrome.scripting.removeCSS({
    target: { tabId },
    css,
  });
}
```

## Network Request Interception (declarativeNetRequest)

MV3 replaced `webRequest` blocking with declarative rules. Rules are JSON, not code.

```ts
// rules/block-rules.json
[
  {
    "id": 1,
    "priority": 1,
    "action": { "type": "block" },
    "condition": {
      "urlFilter": "||ads.example.com",
      "resourceTypes": ["script", "image", "xmlhttprequest"]
    }
  },
  {
    "id": 2,
    "priority": 1,
    "action": {
      "type": "redirect",
      "redirect": { "url": "https://clean.example.com/api" }
    },
    "condition": {
      "urlFilter": "||tracking.example.com/collect",
      "resourceTypes": ["xmlhttprequest"]
    }
  },
  {
    "id": 3,
    "priority": 1,
    "action": {
      "type": "modifyHeaders",
      "responseHeaders": [
        { "header": "X-Frame-Options", "operation": "remove" }
      ]
    },
    "condition": {
      "urlFilter": "||embed.example.com",
      "resourceTypes": ["sub_frame"]
    }
  }
]
```

Register in manifest:

```jsonc
{
  "declarative_net_request": {
    "rule_resources": [{
      "id": "block_rules",
      "enabled": true,
      "path": "rules/block-rules.json"
    }]
  },
  "permissions": ["declarativeNetRequest"],
  "host_permissions": ["*://ads.example.com/*", "*://tracking.example.com/*"]
}
```

Dynamic rules (added at runtime):

```ts
async function addDynamicBlockRule(domain: string, ruleId: number): Promise<void> {
  await chrome.declarativeNetRequest.updateDynamicRules({
    addRules: [{
      id: ruleId,
      priority: 1,
      action: { type: "block" as const },
      condition: {
        urlFilter: `||${domain}`,
        resourceTypes: ["script" as const, "xmlhttprequest" as const],
      },
    }],
    removeRuleIds: [ruleId],
  });
}
```

## OAuth 2.0 in Extensions

### Google Account (simplest path)

```ts
// Requires "identity" permission and oauth2 config in manifest
{
  "oauth2": {
    "client_id": "YOUR_CLIENT_ID.apps.googleusercontent.com",
    "scopes": ["https://www.googleapis.com/auth/userinfo.email"]
  }
}

async function signInWithGoogle(): Promise<string> {
  return new Promise((resolve, reject) => {
    chrome.identity.getAuthToken({ interactive: true }, (token) => {
      if (chrome.runtime.lastError || !token) {
        reject(new Error(chrome.runtime.lastError?.message ?? "No token"));
        return;
      }
      resolve(token);
    });
  });
}
```

### Third-Party OAuth (GitHub, etc.)

```ts
// Use launchWebAuthFlow for non-Google providers.
// The redirect URL must use the extension's ID.

function getRedirectURL(): string {
  return chrome.identity.getRedirectURL("oauth-callback");
  // Returns: https://<extension-id>.chromiumapp.org/oauth-callback
}

async function signInWithGitHub(clientId: string): Promise<string> {
  const redirectUrl = getRedirectURL();
  const authUrl = new URL("https://github.com/login/oauth/authorize");
  authUrl.searchParams.set("client_id", clientId);
  authUrl.searchParams.set("redirect_uri", redirectUrl);
  authUrl.searchParams.set("scope", "read:user");

  const responseUrl = await chrome.identity.launchWebAuthFlow({
    url: authUrl.toString(),
    interactive: true,
  });

  if (!responseUrl) throw new Error("OAuth flow cancelled");

  const url = new URL(responseUrl);
  const code = url.searchParams.get("code");
  if (!code) throw new Error("No authorization code in response");

  // Exchange code for token via your backend — never expose client_secret in extension code.
  return code;
}
```

Never embed OAuth client secrets in extension code. Extensions are distributed as readable source. Exchange the auth code via a backend server.

## Context Menu Integration

```ts
// entrypoints/background.ts

chrome.runtime.onInstalled.addListener(() => {
  chrome.contextMenus.create({
    id: "save-selection",
    title: 'Save "%s" to collection',
    contexts: ["selection"],
  });

  chrome.contextMenus.create({
    id: "analyze-image",
    title: "Analyze this image",
    contexts: ["image"],
  });

  chrome.contextMenus.create({
    id: "open-link-sidebar",
    title: "Open in sidebar",
    contexts: ["link"],
  });
});

chrome.contextMenus.onClicked.addListener(async (info, tab) => {
  switch (info.menuItemId) {
    case "save-selection":
      if (info.selectionText) {
        await saveToCollection(info.selectionText, tab?.url ?? "");
      }
      break;
    case "analyze-image":
      if (info.srcUrl) {
        await analyzeImage(info.srcUrl);
      }
      break;
    case "open-link-sidebar":
      if (info.linkUrl && tab?.id) {
        await chrome.sidePanel.open({ tabId: tab.id });
      }
      break;
  }
});
```

Requires `contextMenus` permission. Create menus in `onInstalled`, not at top level — top-level code runs on every service worker restart and will throw duplicate ID errors.

## Badge and Notification Management

```ts
// Update toolbar icon badge
async function updateBadge(count: number): Promise<void> {
  const text = count > 0 ? String(count) : "";
  await chrome.action.setBadgeText({ text });
  await chrome.action.setBadgeBackgroundColor({
    color: count > 0 ? "#e74c3c" : "#3498db",
  });
}

// Show notification
async function showNotification(
  title: string,
  message: string
): Promise<string> {
  const notificationId = `notif-${Date.now()}`;
  await chrome.notifications.create(notificationId, {
    type: "basic",
    iconUrl: chrome.runtime.getURL("assets/icon-128.png"),
    title,
    message,
  });
  return notificationId;
}

// Handle notification click
chrome.notifications.onClicked.addListener(async (notificationId) => {
  await chrome.notifications.clear(notificationId);
  // Open relevant page or focus tab
  await chrome.tabs.create({ url: "https://example.com/dashboard" });
});
```

## Cross-Origin Fetch from Background

Content scripts are subject to the page's CORS policy. The background service worker is not — it can fetch any URL the extension has host permission for.

```ts
// lib/api.ts — runs in background context

async function fetchAPI<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(url, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      ...options?.headers,
    },
  });

  if (!response.ok) {
    throw new Error(`API error: ${response.status} ${response.statusText}`);
  }

  return response.json() as Promise<T>;
}
```

Pattern: content script sends data to background via message, background makes the API call, returns the result.

```ts
// Background handler
registerHandler("GET_PAGE_DATA", async (payload) => {
  const apiData = await fetchAPI<{ analysis: string }>(
    `https://api.example.com/analyze?url=${encodeURIComponent(payload.url)}`
  );
  return { title: "", content: apiData.analysis, wordCount: 0 };
});
```

## Sidebar Panel (Side Panel API)

```ts
// entrypoints/background.ts
chrome.sidePanel.setPanelBehavior({ openPanelOnActionClick: true });

// Per-tab sidepanel content
chrome.tabs.onActivated.addListener(async (activeInfo) => {
  const tab = await chrome.tabs.get(activeInfo.tabId);
  if (tab.url?.includes("github.com")) {
    await chrome.sidePanel.setOptions({
      tabId: activeInfo.tabId,
      path: "sidepanel/github.html",
      enabled: true,
    });
  } else {
    await chrome.sidePanel.setOptions({
      tabId: activeInfo.tabId,
      path: "sidepanel/default.html",
      enabled: true,
    });
  }
});
```

Requires `sidePanel` permission. Available since Chrome 114.

## DevTools Panel

```ts
// entrypoints/devtools/main.ts — DevTools page entry
chrome.devtools.panels.create(
  "My Extension",                        // panel title in DevTools
  "assets/icon-32.png",                  // panel icon
  "devtools-panel/index.html",           // panel HTML page
  (panel) => {
    panel.onShown.addListener((window) => {
      // Panel DOM is accessible via window.document
      initPanel(window.document);
    });
  }
);

// DevTools panel communicates with background via port
// (not chrome.runtime.sendMessage — DevTools has its own messaging)
const port = chrome.runtime.connect({ name: "devtools-panel" });
port.postMessage({ type: "DEVTOOLS_OPENED", tabId: chrome.devtools.inspectedWindow.tabId });
```

DevTools extensions require the `devtools_page` manifest entry, not a permission.
