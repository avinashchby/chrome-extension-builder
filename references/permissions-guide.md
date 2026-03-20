# Chrome Extension Permissions Guide

## Permission Categories

### Low Risk — No CWS Review Flag
These permissions access only extension-scoped resources.

| Permission | What It Does | When to Use |
|---|---|---|
| `storage` | Read/write extension-scoped key-value storage | Always safe. Use for settings, cache, state. |
| `alarms` | Schedule periodic or one-shot timers | Replaces `setInterval` in service workers. Required for any recurring background task. |
| `notifications` | Show system notifications | User-facing alerts, task reminders. |
| `contextMenus` | Add items to right-click menu | Contextual actions on selected text, images, links. |
| `unlimitedStorage` | Removes 10MB cap on `chrome.storage.local` | Large datasets, offline caches. No review impact. |

### Medium Risk — May Trigger Review
These permissions access user data outside the extension sandbox.

| Permission | What It Does | When to Use | Review Impact |
|---|---|---|---|
| `activeTab` | Temporary access to the current tab when user clicks extension icon | DOM reading, page modification on click. Preferred over host permissions. | Low — scoped to user action |
| `scripting` | Programmatically inject scripts into pages | Dynamic content script injection. Required for `chrome.scripting.executeScript`. | Medium — justify in description |
| `tabs` | Access `tab.url`, `tab.title`, `tab.favIconUrl` on all tabs | Tab management extensions only. Exposes full browsing history. | High — equivalent to browsing history |
| `cookies` | Read/write cookies for specified domains | Auth extensions, session management. | High — requires host_permissions too |
| `webRequest` | Observe network requests (read-only in MV3) | Debugging, analytics. Cannot modify in MV3. | Medium |
| `declarativeNetRequest` | Block/redirect/modify network requests via rules | Ad blocking, privacy tools, request modification. | Medium — rules are declarative and reviewable |
| `identity` | OAuth via `chrome.identity.getAuthToken` or `launchWebAuthFlow` | Google sign-in, third-party OAuth. | High — requires privacy policy |

### High Risk — Will Trigger Extended Review
These permissions have significant security or privacy implications.

| Permission | What It Does | Review Impact |
|---|---|---|
| `<all_urls>` host permission | Access every website | Expect 1-2 week review. Must justify in detail. |
| `history` | Read full browsing history | Requires privacy policy. Justify why `tabs` is insufficient. |
| `bookmarks` | Read/modify bookmarks | Privacy policy required. |
| `downloads` | Manage downloads | Can write arbitrary files. Justify in description. |
| `management` | Manage other extensions | Rarely approved for public extensions. |
| `debugger` | Attach Chrome DevTools protocol | Essentially full page control. DevTools extensions only. |
| `proxy` | Configure proxy settings | VPN/proxy extensions only. |

## Optional Permissions Pattern

Request permissions at runtime instead of install time. Reduces install friction and review scrutiny.

```ts
// Declare in manifest
{
  "optional_permissions": ["bookmarks", "history"],
  "optional_host_permissions": ["https://api.example.com/*"]
}

// Request when the user triggers the feature
async function requestBookmarkAccess(): Promise<boolean> {
  return chrome.permissions.request({
    permissions: ["bookmarks"],
  });
}

// Check before using
async function hasPermission(perm: string): Promise<boolean> {
  return chrome.permissions.contains({ permissions: [perm] });
}
```

Why prefer optional permissions:
1. Users see fewer scary warnings at install.
2. CWS reviewers see a smaller static permission set.
3. Permission is granted with user intent, which aligns with Chrome's security model.
4. Removal is possible — users can revoke optional permissions from `chrome://extensions`.

## Host Permissions Best Practices

```jsonc
// BAD — triggers extended review, scares users
"host_permissions": ["<all_urls>"]

// BAD — still too broad
"host_permissions": ["https://*/*"]

// GOOD — specific domains
"host_permissions": ["https://api.github.com/*", "https://github.com/*"]

// BEST — use optional_host_permissions
"optional_host_permissions": ["https://api.github.com/*"]
```

Use `activeTab` instead of host permissions when:
- The action is triggered by a user click (toolbar icon, context menu, keyboard shortcut).
- Access is only needed for the current page.
- No background/automatic page access is required.

`activeTab` grants temporary access that expires when the user navigates away or switches tabs. It never appears in the permission warning dialog.

## Content Script Match Patterns

Content scripts have separate host access via `matches` in the manifest. Keep patterns narrow:

```jsonc
// BAD
"content_scripts": [{ "matches": ["<all_urls>"] }]

// GOOD — specific sites
"content_scripts": [{ "matches": ["https://github.com/*", "https://gitlab.com/*"] }]

// GOOD — programmatic injection with activeTab (no matches needed)
// Inject via background.ts using chrome.scripting.executeScript
```

Programmatic injection with `activeTab` + `scripting` permission is preferred over static `content_scripts` declarations when the extension only needs to run on user action. Why: no content script runs on every page load, reducing performance impact and permission scope.
