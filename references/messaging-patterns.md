# Chrome Extension Messaging Patterns

## Architecture Overview

MV3 extensions have three isolated execution contexts that communicate via message passing:

```
┌─────────────┐     chrome.runtime      ┌──────────────────┐
│   Popup /    │ ◄──────────────────────►│   Background     │
│   Options    │     .sendMessage()      │   Service Worker │
└─────────────┘                          └────────┬─────────┘
                                                  │
                                    chrome.tabs   │
                                   .sendMessage() │
                                                  ▼
                                         ┌────────────────┐
                                         │ Content Script  │
                                         │ (per tab)       │
                                         └────────────────┘
```

## Full Typed Messaging System

### Define the Message Contract

```ts
// lib/messaging.ts

/** All message types, payloads, and response types in one place. */
export type MessageMap = {
  // Content script → Background
  GET_PAGE_DATA: { url: string };
  REPORT_ERROR: { message: string; stack: string };

  // Background → Content script
  INJECT_STYLES: { css: string };
  EXTRACT_CONTENT: { selector: string };

  // Popup → Background
  GET_STATUS: Record<string, never>;
  UPDATE_SETTINGS: { theme: "light" | "dark"; enabled: boolean };

  // Background → Popup (via storage change, not direct message)
  // Popups can close at any time — never rely on messaging TO a popup.
};

export type ResponseMap = {
  GET_PAGE_DATA: { title: string; content: string; wordCount: number };
  REPORT_ERROR: { logged: boolean };
  INJECT_STYLES: { applied: boolean };
  EXTRACT_CONTENT: { html: string };
  GET_STATUS: { active: boolean; tabCount: number };
  UPDATE_SETTINGS: { saved: boolean };
};

export type MessageType = keyof MessageMap;

export interface TypedMessage<T extends MessageType> {
  type: T;
  payload: MessageMap[T];
}
```

### Send Functions

```ts
// lib/messaging.ts (continued)

/** Content script or popup → background. */
export async function sendMessage<T extends MessageType>(
  type: T,
  payload: MessageMap[T]
): Promise<ResponseMap[T]> {
  const response = await chrome.runtime.sendMessage({ type, payload });
  if (chrome.runtime.lastError) {
    throw new Error(chrome.runtime.lastError.message);
  }
  return response as ResponseMap[T];
}

/** Background → specific tab's content script. */
export async function sendToTab<T extends MessageType>(
  tabId: number,
  type: T,
  payload: MessageMap[T]
): Promise<ResponseMap[T]> {
  const response = await chrome.tabs.sendMessage(tabId, { type, payload });
  if (chrome.runtime.lastError) {
    throw new Error(chrome.runtime.lastError.message);
  }
  return response as ResponseMap[T];
}

/** Background → all tabs matching a URL pattern. */
export async function broadcastToTabs<T extends MessageType>(
  type: T,
  payload: MessageMap[T],
  urlPattern: string
): Promise<void> {
  const tabs = await chrome.tabs.query({ url: urlPattern });
  await Promise.allSettled(
    tabs.map((tab) =>
      tab.id !== undefined
        ? chrome.tabs.sendMessage(tab.id, { type, payload })
        : Promise.resolve()
    )
  );
}
```

### Background Message Router

```ts
// entrypoints/background.ts
import type { TypedMessage, MessageType, ResponseMap } from "@/lib/messaging";

type Handler<T extends MessageType> = (
  payload: TypedMessage<T>["payload"],
  sender: chrome.runtime.MessageSender
) => Promise<ResponseMap[T]>;

/** Register handlers for each message type. */
const handlers = new Map<MessageType, Handler<MessageType>>();

function registerHandler<T extends MessageType>(
  type: T,
  handler: Handler<T>
): void {
  handlers.set(type, handler as Handler<MessageType>);
}

// Register all handlers
registerHandler("GET_PAGE_DATA", async (payload) => {
  const tabs = await chrome.tabs.query({ url: payload.url });
  const tab = tabs[0];
  return {
    title: tab?.title ?? "Unknown",
    content: "",
    wordCount: 0,
  };
});

registerHandler("GET_STATUS", async () => {
  const tabs = await chrome.tabs.query({});
  return { active: true, tabCount: tabs.length };
});

registerHandler("UPDATE_SETTINGS", async (payload) => {
  await chrome.storage.sync.set({ settings: payload });
  return { saved: true };
});

// Single listener dispatches to registered handlers
chrome.runtime.onMessage.addListener(
  (
    message: TypedMessage<MessageType>,
    sender: chrome.runtime.MessageSender,
    sendResponse: (response: unknown) => void
  ) => {
    const handler = handlers.get(message.type);
    if (!handler) {
      console.warn(`No handler for message type: ${message.type}`);
      return false;
    }

    handler(message.payload, sender)
      .then(sendResponse)
      .catch((error) => {
        console.error(`Handler error for ${message.type}:`, error);
        sendResponse({ error: error.message });
      });

    // CRITICAL: return true to keep the message channel open for async response.
    // Without this, Chrome closes the port immediately and sendResponse silently fails.
    return true;
  }
);
```

### Content Script Listener

```ts
// entrypoints/content.ts
import type { TypedMessage, MessageType, ResponseMap } from "@/lib/messaging";

// Content scripts handle messages FROM background
chrome.runtime.onMessage.addListener(
  (
    message: TypedMessage<MessageType>,
    _sender: chrome.runtime.MessageSender,
    sendResponse: (response: unknown) => void
  ) => {
    if (message.type === "EXTRACT_CONTENT") {
      const el = document.querySelector(message.payload.selector);
      sendResponse({ html: el?.innerHTML ?? "" });
      return false; // synchronous response, no need for true
    }

    if (message.type === "INJECT_STYLES") {
      const style = document.createElement("style");
      style.textContent = message.payload.css;
      document.head.appendChild(style);
      sendResponse({ applied: true });
      return false;
    }

    return false;
  }
);
```

## Long-Lived Connections (Ports)

Use ports for ongoing communication (e.g., streaming data, live updates):

```ts
// Content script opens a port
const port = chrome.runtime.connect({ name: "live-updates" });

port.onMessage.addListener((msg: { count: number }) => {
  updateBadge(msg.count);
});

port.onDisconnect.addListener(() => {
  console.log("Background disconnected");
});

// Background accepts port connections
chrome.runtime.onConnect.addListener((port) => {
  if (port.name !== "live-updates") return;

  const interval = setInterval(() => {
    port.postMessage({ count: getLatestCount() });
  }, 1000);

  port.onDisconnect.addListener(() => {
    clearInterval(interval);
  });
});
```

Ports are preferred over repeated `sendMessage` calls when:
- Sending more than ~5 messages per second.
- The background needs to push data to the content script.
- A bidirectional stream is needed (e.g., DevTools panel ↔ background).

## Cross-Context Communication Pitfalls

### Popup Can Close at Any Time
Never send messages TO a popup. The popup DOM is destroyed when the user clicks away. Instead:
- Background writes to `chrome.storage`.
- Popup reads storage on open and listens for `storage.onChanged`.

### Content Script May Not Be Injected
Before sending to a tab, verify the content script is loaded:

```ts
async function ensureContentScript(tabId: number): Promise<void> {
  try {
    await chrome.tabs.sendMessage(tabId, { type: "PING", payload: {} });
  } catch {
    // Content script not loaded — inject it
    await chrome.scripting.executeScript({
      target: { tabId },
      files: ["content-scripts/content.js"],
    });
  }
}
```

### Service Worker Restarts
The background service worker can restart between messages. Never store message state in module-scope variables. Use `chrome.storage.session` for ephemeral state that survives restarts within a browser session.

### Error Handling
Always wrap `sendMessage` in try/catch. Common errors:
- `"Could not establish connection"` — content script not injected or tab closed.
- `"The message port closed before a response was received"` — handler did not return `true` for async response.
- `"Extension context invalidated"` — extension was updated or reloaded while content script was running.

```ts
async function safeSendToTab<T extends MessageType>(
  tabId: number,
  type: T,
  payload: MessageMap[T]
): Promise<ResponseMap[T] | null> {
  try {
    return await sendToTab(tabId, type, payload);
  } catch (error) {
    if ((error as Error).message.includes("Could not establish connection")) {
      await ensureContentScript(tabId);
      return sendToTab(tabId, type, payload);
    }
    console.error(`Failed to send ${type} to tab ${tabId}:`, error);
    return null;
  }
}
```
