---
id: multi-tab-management
tier: general
triggers: []
tools: []
weavetab: ">=2.6.4"
---
# Multi-Tab Management Pattern

1. **List Tabs**: Call `browser_tabs({ action: "list" })` to get a list of all open tabs and their IDs.
2. **Switch Context**: Most Weavetab MCP action tools (like `browser_map`, `browser_click`) accept a `tab_id` parameter, or you can switch the active tab with `browser_tabs({ action: "switch", tabId: "..." })`.
3. **Handle Popups**: If clicking a link opens a new tab, run `browser_tabs({ action: "list" })` to identify the new tab, then target it with `tab_id` or `switch`. Do NOT assume the new tab automatically becomes the active target.
4. **Cleanup**: Close tabs when no longer needed using `browser_tabs({ action: "close", tabId: "..." })` (or `tabIds: [...]`) to preserve memory and token context.