# AdGuard iframe and background checks

Public test pages for checking AdGuard cosmetic filtering in iframes and related background behavior in Firefox MV2.
No data is stored; all checks run in your browser.

## Pages

| Page | Purpose |
| --- | --- |
| `iframe.html` | Core iframe checks: static, dynamic, nested, late-added content, reload/navigation, removed-frame churn, request burst from the main frame, extended CSS decoy (`:has()`), child→parent `postMessage` report. |
| `iframe-advanced.html` | Cross-origin iframe (CDN copy with `postMessage`), `about:blank`, `srcdoc` and sandboxed iframes, SPA `history.pushState` in iframe, request burst from inside iframe, frames removed while loading/navigating. |
| `rules.html` | User-rule checks: JavaScript injection / scriptlets in main frame and iframe (apply once, no duplication), `$generichide` / `$specifichide` / `$elemhide` exceptions, URL-dependent `$path` rule across iframe A→B, SPA `pushState` persistence. |
| `bfcache-a.html`, `bfcache-b.html` | Back/Forward cache pair with decoys and visible `pageshow.persisted`; checks hiding after Back, including a decoy added on `pageshow`. |
| `quiet.html` | Minimal page with no scripts, timers or network requests for manual idle-loop, keep-alive reconnect and background reload checks. |

## Prerequisites

- Serve the pages over `http://` or `https://` (the public GitHub Pages site or `python -m http.server 8000`). Filtering may be inactive on `file://`; pages show a warning instead of false Passes.
- Use the Firefox MV2 build with AdGuard Base (or another filter list with generic cosmetic rules) enabled and this site not excluded.
- Every check compares frame decoys to decoys actually hidden in the main frame. If the main frame hides nothing, checks report **Warning / Cannot verify**, never Pass.
- `window` error and `unhandledrejection` are intercepted; recorded page errors are shown in the raw report and fail the run.

## User-rule checks (`rules.html`)

Open the page, copy the rules shown on the page (they are generated for the current host) into AdGuard → Settings → Filter lists → Custom filters / User rules, save, reload the page, then click **Run checks**.

- **JavaScript injection + scriptlet**: the JS rule increments `window.__agAdvJsHits` and sets `window.__agAdvJsMarker`; the scriptlet sets `window.__agAdvScriptlet`. Expected in main frame and iframe: `hits === 1` (more than 1 means duplicated `applyJs`), marker and scriptlet values present.
- **Cosmetic exceptions**: add `host##.specific-decoy` and exactly one exception line at a time:
  - `@@||host^$generichide` → generic decoys visible, specific decoy hidden.
  - `@@||host^$specifichide` → generic decoys hidden, specific decoy visible.
  - `@@||host^$elemhide` → generic and specific decoys visible.
  Keep the section 1 JS rules active as filtering evidence when testing `$elemhide`.
- **URL-dependent `$path` rule**: `[$path=/frame=path-a/]host##.url-path-decoy` must hide the decoy in `?frame=path-a`, not in `?frame=path-b`, and hide it again when returning to path-a.
- **SPA pushState**: existing and new generic decoys must stay hidden after `history.pushState` in the iframe. Optional `[$path=/spa=on/]host##.spa-path-decoy` checks whether a URL-dependent rule applies after pushState.

Remove temporary user rules after testing.

## Manual checks (cannot be measured from page JavaScript)

### 1. CPU and background retry behavior during removed frames / bursts

1. Open `iframe.html` and `iframe-advanced.html` with `about:processes` visible.
2. Watch the **Extensions** process CPU during:
   - **Removed frames (churn)** and **Removed frames while loading/navigating**;
   - **Request burst** (main frame) and **Burst from inside iframe** (52 completed non-subdocument requests from the iframe).
3. Expected: CPU stays low; no repeated full CSS injection / frame-retry errors in the extension background console
   (watch for repeated `applyCss` / `applyJs` errors or a flood of retries for removed frames).
   With the old behavior, removed frames could cause 100 retries every 10 ms with the full frame CSS payload, and every completed request in Firefox could re-inject cosmetics.

### 2. Background console and keep-alive

Open `about:debugging` → This Firefox → AdGuard → Inspect → Console.

- Keep-alive messages contain the string `keep-alive`; `ConnectionHandler` ignores messages from the keep-alive port by `port.name`, not because the message has an empty payload.
- Expected: no `ConnectionHandler` errors on keep-alive messages.
- `[ext.Engine.start]` should appear once per extension start and not repeat while the page is idle.

### 3. Idle loop (`quiet.html`)

1. In `about:config`, set the integer pref `extensions.background.idle.timeout` to `15000`.
2. Reload the extension in `about:debugging` if needed and open `quiet.html`.
3. Leave it idle for 60–90 seconds with the background console open and `about:processes` visible.
4. Expected: one `[ext.Engine.start]`, no repeated start every ~16 seconds, no background console errors, low Extensions CPU. The 10-second keep-alive heartbeat resets the Firefox event page idle timer.

### 4. Reload background / event page and keep-alive reconnect

1. With `quiet.html` open, press **Reload** for AdGuard in `about:debugging`.
2. Reload `quiet.html` or open it in a new tab so the content script reconnects the keep-alive port.
3. Wait 60–90 seconds.
4. Expected: one new `[ext.Engine.start]` after the manual reload, no repeated idle starts, no keep-alive / `ConnectionHandler` errors, and the keep-alive port reconnects after the background reload without CPU spikes or message floods.

### 5. BFCache (`bfcache-a.html` → `bfcache-b.html` → Back)

1. Open `bfcache-a.html`, then navigate to `bfcache-b.html`.
2. Return to page A with browser Back (or the `history.back()` button on B).
3. Page A should show `pageshow.persisted = true` and all decoys hidden, including the decoy added on `pageshow`.
4. If `pageshow.persisted = false`, BFCache did not restore the page (some DevTools/browser configurations disable it); retry without DevTools and verify the badge.
5. Manual: in the extension background console after Back, check for duplicate keep-alive heartbeat activity, repeated `[ext.Engine.start]` entries, and keep-alive / `ConnectionHandler` errors; in `about:processes`, Extensions CPU should not spike after restore.

### 6. Filtering log on a real site

Open the extension **Filtering log** and verify iframe subdocument requests are logged normally and filtering works on a real site with iframes, for example hh.ru, in addition to these test pages.

## Cross-origin note

`iframe-advanced.html` loads a copy of `iframe.html?frame=cross-origin` from a public CDN (`raw.githack.com`, with `cdn.jsdelivr.net` as a fallback; jsDelivr can serve HTML as `text/plain`, so it may not execute). If no `postMessage` report arrives from either mirror because of network or CSP blocks, the cross-origin check reports a warning.
