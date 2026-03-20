# Chrome Web Store Submission Checklist

## Pre-Submission Requirements

### Required Assets

| Asset | Dimensions | Format | Notes |
|-------|-----------|--------|-------|
| Extension icons | 16x16, 32x32, 48x48, 128x128 | PNG | Transparent background. 128x128 used in CWS listing. |
| Store icon | 128x128 | PNG | Same as extension icon, displayed in Chrome Web Store. |
| Screenshots | 1280x800 or 640x400 | PNG or JPG | Minimum 1, maximum 5. Show the extension in action. |
| Small promo tile | 440x280 | PNG | Optional. Used in CWS featured sections. |
| Large promo tile | 920x680 | PNG | Optional. Used in CWS marquee. |
| Marquee promo tile | 1400x560 | PNG | Optional. Required for front-page featuring. |

### Icon Generation Script

```bash
#!/bin/bash
# Generate all icon sizes from a 512x512 source using ImageMagick
SOURCE="icon-source-512.png"

for SIZE in 16 32 48 128; do
  magick "$SOURCE" -resize ${SIZE}x${SIZE} "assets/icon-${SIZE}.png"
done

echo "Generated icons: 16, 32, 48, 128"
```

Or use a build-time plugin:

```ts
// wxt.config.ts — WXT auto-generates icons from a single source
export default defineConfig({
  manifest: {
    icons: {
      16: "assets/icon-16.png",
      32: "assets/icon-32.png",
      48: "assets/icon-48.png",
      128: "assets/icon-128.png",
    },
  },
});
```

### Store Listing Content

| Field | Limit | Tips |
|-------|-------|------|
| Name | 75 chars | Include primary function. No keyword stuffing. |
| Short description | 132 chars | Shown in search results. Clear value proposition. |
| Detailed description | 16,000 chars | First 2 lines appear in preview — make them count. |
| Category | 1 required | Choose the most specific category. |
| Language | 1+ | Set primary language. Add translations for reach. |

### Required Policies

A privacy policy URL is **required** if the extension:
- Uses `identity`, `history`, `bookmarks`, `topSites`, or `browsingData` permissions
- Collects any user data (even analytics)
- Communicates with external servers
- Uses `host_permissions` for non-extension domains

A privacy policy is **recommended** for all public extensions regardless of permissions.

## Manifest Validation Checklist

```jsonc
{
  // REQUIRED fields
  "manifest_version": 3,              // must be 3
  "name": "Extension Name",           // ≤ 75 characters
  "version": "1.0.0",                 // semver format
  "description": "Clear description", // ≤ 132 characters

  // RECOMMENDED fields
  "icons": {
    "16": "assets/icon-16.png",
    "32": "assets/icon-32.png",
    "48": "assets/icon-48.png",
    "128": "assets/icon-128.png"
  },
  "action": {                         // required if you have a popup
    "default_popup": "popup/index.html",
    "default_icon": {
      "16": "assets/icon-16.png",
      "32": "assets/icon-32.png"
    }
  }
}
```

## Code Review Checklist (What Reviewers Check)

### Instant Rejection Triggers

1. **Remote code execution**
   - No `fetch()` + `eval()` or `new Function(remoteCode)`
   - No `<script src="https://...">` in extension HTML
   - No `chrome.scripting.executeScript` with code from network
   - All JavaScript must be bundled in the extension package

2. **Obfuscated code**
   - Submit readable, unminified source alongside production build
   - Webpack/Vite bundles are acceptable (they are minified, not obfuscated)
   - Do not use code obfuscation tools (e.g., javascript-obfuscator)

3. **Excessive permissions**
   - Every declared permission must have corresponding code that uses it
   - Unused permissions trigger manual review and potential rejection
   - `<all_urls>` requires detailed justification in the description

4. **Single-purpose violation**
   - Each extension must serve a single, clear purpose
   - "Swiss army knife" extensions that do many unrelated things get rejected
   - If the extension has multiple features, they must all relate to one purpose

5. **Deceptive behavior**
   - Extension must do what the description says — nothing more
   - No hidden functionality or undisclosed data collection
   - No affiliate link injection or search result modification without disclosure

### Common Review Feedback

| Issue | Resolution |
|-------|-----------|
| "Permission X is not used in your code" | Remove unused permission from manifest |
| "Justify host_permissions for domain Y" | Add explanation in CWS description and single-purpose field |
| "Privacy policy required" | Host a privacy policy and add URL in CWS settings |
| "Code appears obfuscated" | Submit source code ZIP alongside the built extension |
| "Extension performs actions not described" | Update CWS description to cover all features |

## Submission Process

### First-Time Setup

1. Register as a Chrome Web Store developer at https://chrome.google.com/webstore/devconsole
2. Pay one-time $5 registration fee
3. Verify email and (optionally) set up a group publisher account

### Build and Package

```bash
# WXT
npx wxt build
# Creates .output/chrome-mv3/ directory

# Plasmo
npx plasmo build
# Creates build/chrome-mv3-prod/ directory

# Vite + CRXJS
npm run build
# Creates dist/ directory

# Package as ZIP for upload
cd .output/chrome-mv3 && zip -r ../../extension.zip . && cd ../..
```

### Upload Steps

1. Go to https://chrome.google.com/webstore/devconsole
2. Click "New item" → upload ZIP
3. Fill in store listing fields (name, description, screenshots)
4. Set distribution: Public, Unlisted, or Private
5. Set category and language
6. Add privacy policy URL if required
7. Declare permissions justification in the "Single purpose" field
8. Click "Submit for review"

### Post-Submission

- Monitor the developer console for review status
- Respond to reviewer feedback within 7 days
- After approval, the extension appears in CWS within 30 minutes
- Set up staged rollout for updates (CWS supports percentage-based rollout)

## Version Update Process

1. Bump `version` in manifest (CWS rejects same version number)
2. Build and package new ZIP
3. Upload to existing listing in developer console
4. Submit for review (updates are typically faster — same day to 1 day)

Use semantic versioning:
- Patch (1.0.1): bug fixes
- Minor (1.1.0): new features
- Major (2.0.0): breaking changes or major redesign

## Testing Before Submission

### Manual Testing Checklist

- [ ] Load as unpacked extension in Chrome — verify no console errors
- [ ] Test on Chrome stable, beta, and canary
- [ ] Test fresh install (no previous data)
- [ ] Test update from previous version (data migration)
- [ ] Test with permissions revoked (graceful degradation)
- [ ] Test on pages with strict CSP (e.g., GitHub, Google)
- [ ] Test in incognito mode (if allowed in extension settings)
- [ ] Verify all icons render correctly at all sizes
- [ ] Check popup/options page in both light and dark OS themes
- [ ] Verify the extension uninstalls cleanly

### Automated Testing

```bash
# Run unit tests
npx vitest run

# Run E2E tests with Playwright
npx playwright test --project=chromium

# Validate manifest
npx web-ext lint --source-dir .output/chrome-mv3
```

`web-ext lint` catches manifest errors and common issues before submission. Install via `npm install -D web-ext`.
