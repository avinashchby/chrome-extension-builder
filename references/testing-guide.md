# Chrome Extension Testing Guide

## Unit Testing with Vitest

### Setup

```bash
npm install -D vitest @vitest/coverage-v8
```

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";
import { resolve } from "path";

export default defineConfig({
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: ["./tests/setup.ts"],
    coverage: {
      include: ["lib/**/*.ts"],
      exclude: ["lib/**/*.d.ts"],
    },
  },
  resolve: {
    alias: {
      "@": resolve(__dirname, "."),
    },
  },
});
```

### Chrome API Mock Setup

```ts
// tests/setup.ts

import { vi } from "vitest";

// Base chrome mock — extend per test as needed
const chromeMock = {
  storage: {
    local: {
      get: vi.fn(() => Promise.resolve({})),
      set: vi.fn(() => Promise.resolve()),
      remove: vi.fn(() => Promise.resolve()),
      clear: vi.fn(() => Promise.resolve()),
    },
    sync: {
      get: vi.fn(() => Promise.resolve({})),
      set: vi.fn(() => Promise.resolve()),
      remove: vi.fn(() => Promise.resolve()),
    },
    session: {
      get: vi.fn(() => Promise.resolve({})),
      set: vi.fn(() => Promise.resolve()),
      setAccessLevel: vi.fn(() => Promise.resolve()),
    },
    onChanged: {
      addListener: vi.fn(),
      removeListener: vi.fn(),
    },
  },
  runtime: {
    sendMessage: vi.fn(() => Promise.resolve()),
    onMessage: {
      addListener: vi.fn(),
      removeListener: vi.fn(),
    },
    onInstalled: {
      addListener: vi.fn(),
    },
    getURL: vi.fn((path: string) => `chrome-extension://fake-id/${path}`),
    lastError: null as chrome.runtime.LastError | null,
  },
  tabs: {
    query: vi.fn(() => Promise.resolve([])),
    sendMessage: vi.fn(() => Promise.resolve()),
    create: vi.fn(() => Promise.resolve({ id: 1 })),
    update: vi.fn(() => Promise.resolve()),
  },
  alarms: {
    create: vi.fn(),
    clear: vi.fn(() => Promise.resolve(true)),
    onAlarm: {
      addListener: vi.fn(),
    },
  },
  action: {
    setBadgeText: vi.fn(() => Promise.resolve()),
    setBadgeBackgroundColor: vi.fn(() => Promise.resolve()),
  },
  notifications: {
    create: vi.fn(
      (_id: string, _opts: unknown, cb?: () => void) => cb?.()
    ),
    clear: vi.fn(() => Promise.resolve(true)),
    onClicked: {
      addListener: vi.fn(),
    },
  },
  scripting: {
    executeScript: vi.fn(() => Promise.resolve([{ result: undefined }])),
    insertCSS: vi.fn(() => Promise.resolve()),
    removeCSS: vi.fn(() => Promise.resolve()),
  },
  contextMenus: {
    create: vi.fn(),
    onClicked: {
      addListener: vi.fn(),
    },
  },
};

vi.stubGlobal("chrome", chromeMock);

// Reset all mocks between tests
beforeEach(() => {
  vi.clearAllMocks();
  chromeMock.runtime.lastError = null;
});

export { chromeMock };
```

### Example Unit Tests

```ts
// tests/storage.test.ts
import { describe, it, expect, vi } from "vitest";
import { chromeMock } from "./setup";
import { getStorage, setStorage, onStorageChange } from "@/lib/storage";

describe("storage", () => {
  it("reads a typed value from local storage", async () => {
    chromeMock.storage.local.get.mockResolvedValueOnce({
      onboardingComplete: true,
    });

    const result = await getStorage("onboardingComplete", "local");
    expect(result).toBe(true);
    expect(chromeMock.storage.local.get).toHaveBeenCalledWith(
      "onboardingComplete"
    );
  });

  it("writes a typed value to sync storage", async () => {
    await setStorage(
      "userSettings",
      { theme: "dark", fontSize: 14 },
      "sync"
    );

    expect(chromeMock.storage.sync.set).toHaveBeenCalledWith({
      userSettings: { theme: "dark", fontSize: 14 },
    });
  });

  it("returns undefined for missing keys", async () => {
    chromeMock.storage.local.get.mockResolvedValueOnce({});

    const result = await getStorage("onboardingComplete");
    expect(result).toBeUndefined();
  });

  it("registers a change listener for a specific key", () => {
    const callback = vi.fn();
    onStorageChange("userSettings", callback, "local");

    expect(chromeMock.storage.onChanged.addListener).toHaveBeenCalledTimes(1);

    // Simulate a storage change
    const listener =
      chromeMock.storage.onChanged.addListener.mock.calls[0][0];
    listener(
      {
        userSettings: {
          oldValue: { theme: "light", fontSize: 12 },
          newValue: { theme: "dark", fontSize: 14 },
        },
      },
      "local"
    );

    expect(callback).toHaveBeenCalledWith(
      { theme: "dark", fontSize: 14 },
      { theme: "light", fontSize: 12 }
    );
  });
});
```

```ts
// tests/messaging.test.ts
import { describe, it, expect, vi } from "vitest";
import { chromeMock } from "./setup";
import { sendMessage } from "@/lib/messaging";

describe("sendMessage", () => {
  it("sends a typed message to background", async () => {
    chromeMock.runtime.sendMessage.mockResolvedValueOnce({
      title: "Test Page",
      content: "Hello",
      wordCount: 1,
    });

    const result = await sendMessage("GET_PAGE_DATA", {
      url: "https://example.com",
    });

    expect(result).toEqual({
      title: "Test Page",
      content: "Hello",
      wordCount: 1,
    });
    expect(chromeMock.runtime.sendMessage).toHaveBeenCalledWith({
      type: "GET_PAGE_DATA",
      payload: { url: "https://example.com" },
    });
  });
});
```

## E2E Testing with Playwright

### Setup

```bash
npm install -D @playwright/test
npx playwright install chromium
```

```ts
// playwright.config.ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./tests/e2e",
  timeout: 30_000,
  use: {
    browserName: "chromium",
  },
  projects: [
    {
      name: "chromium",
      use: {
        browserName: "chromium",
      },
    },
  ],
});
```

### Loading Extension in Playwright

```ts
// tests/e2e/fixtures.ts
import { test as base, chromium, type BrowserContext } from "@playwright/test";
import path from "path";

// Extend Playwright's test with extension-aware fixtures
export const test = base.extend<{
  context: BrowserContext;
  extensionId: string;
}>({
  // Launch browser with extension loaded
  context: async ({}, use) => {
    const extensionPath = path.resolve(__dirname, "../../.output/chrome-mv3");

    const context = await chromium.launchPersistentContext("", {
      headless: false, // Extensions require headed mode
      args: [
        `--disable-extensions-except=${extensionPath}`,
        `--load-extension=${extensionPath}`,
        "--no-first-run",
        "--disable-default-apps",
      ],
    });

    await use(context);
    await context.close();
  },

  // Extract the extension ID
  extensionId: async ({ context }, use) => {
    let background: ReturnType<BrowserContext["serviceWorkers"]>[0];

    // Wait for service worker to register
    if (context.serviceWorkers().length === 0) {
      background = await context.waitForEvent("serviceworker");
    } else {
      background = context.serviceWorkers()[0];
    }

    const extensionId = background.url().split("/")[2];
    await use(extensionId);
  },
});

export const expect = test.expect;
```

### E2E Test Examples

```ts
// tests/e2e/popup.spec.ts
import { test, expect } from "./fixtures";

test("popup opens and displays extension name", async ({
  context,
  extensionId,
}) => {
  const popupPage = await context.newPage();
  await popupPage.goto(`chrome-extension://${extensionId}/popup/index.html`);

  const title = popupPage.locator("h1");
  await expect(title).toBeVisible();
  await expect(title).toHaveText("My Extension");
});

test("popup saves settings to storage", async ({ context, extensionId }) => {
  const popupPage = await context.newPage();
  await popupPage.goto(`chrome-extension://${extensionId}/popup/index.html`);

  // Toggle dark mode
  await popupPage.click('[data-testid="theme-toggle"]');

  // Verify storage was updated by reading it from the service worker
  const background = context.serviceWorkers()[0];
  const result = await background.evaluate(() =>
    chrome.storage.sync.get("userSettings")
  );

  expect(result.userSettings.theme).toBe("dark");
});

test("content script injects UI on target page", async ({
  context,
  extensionId,
}) => {
  const page = await context.newPage();
  await page.goto("https://example.com");

  // Wait for content script to inject its shadow DOM host
  const extensionRoot = page.locator("#my-extension-root");
  await expect(extensionRoot).toBeAttached({ timeout: 5000 });
});

test("context menu action processes selected text", async ({
  context,
  extensionId,
}) => {
  const page = await context.newPage();
  await page.goto("https://example.com");

  // Select text on the page
  await page.evaluate(() => {
    const range = document.createRange();
    const p = document.querySelector("p");
    if (p) {
      range.selectNodeContents(p);
      window.getSelection()?.removeAllRanges();
      window.getSelection()?.addRange(range);
    }
  });

  // Context menu clicks cannot be simulated directly in Playwright.
  // Instead, test the handler function directly via the service worker.
  const background = context.serviceWorkers()[0];
  const result = await background.evaluate(async () => {
    // Trigger the same logic the context menu handler would call
    const response = await chrome.runtime.sendMessage({
      type: "SAVE_SELECTION",
      payload: { text: "test selection", source: "https://example.com" },
    });
    return response;
  });

  expect(result.success).toBe(true);
});
```

### Options Page Test

```ts
// tests/e2e/options.spec.ts
import { test, expect } from "./fixtures";

test("options page loads saved settings", async ({
  context,
  extensionId,
}) => {
  // Pre-seed storage
  const background = context.serviceWorkers()[0];
  await background.evaluate(() =>
    chrome.storage.sync.set({
      userSettings: { theme: "dark", fontSize: 16 },
    })
  );

  const optionsPage = await context.newPage();
  await optionsPage.goto(
    `chrome-extension://${extensionId}/options/index.html`
  );

  const themeSelect = optionsPage.locator('[data-testid="theme-select"]');
  await expect(themeSelect).toHaveValue("dark");

  const fontSizeInput = optionsPage.locator('[data-testid="font-size"]');
  await expect(fontSizeInput).toHaveValue("16");
});
```

## CI Configuration

```yaml
# .github/workflows/test.yml
name: Test Extension
on: [push, pull_request]

jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx vitest run --coverage

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx wxt build
      - run: npx playwright install chromium --with-deps
      - run: xvfb-run npx playwright test
      # xvfb-run is needed because extensions require headed mode

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx wxt build
      - run: npx web-ext lint --source-dir .output/chrome-mv3
```

`xvfb-run` provides a virtual display on CI. Extensions cannot run in headless Chromium — they require a display server. This is a Chromium limitation, not a Playwright limitation.
