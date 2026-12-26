# Curius Highlight (macOS Quick Action)

Select text in Chrome, press ⌘D, and it's saved to Curius as a highlight via
the `curius` CLI. Only works in Google Chrome. For when browser extensions
are blocked.

## Install

```bash
cp -R "macos/Curius Highlight.workflow" ~/Library/Services/
```

1. System Settings → Keyboard → Keyboard Shortcuts → **Services** → Text →
   **Curius Highlight** → set ⌘D.
2. ⌘D is Chrome's "Bookmark This Tab" by default. Move that first under
   **App Shortcuts** (menu title must match Chrome's menu bar exactly), then
   restart Chrome.
3. On first use, allow access to Google Chrome when macOS asks (needed to read
   the tab's URL and title).

You get a notification on save or error. Edits to the script inside the
workflow need a re-copy to `~/Library/Services`.
