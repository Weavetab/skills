---
id: file-upload
tier: general
triggers: []
tools: []
weavetab: ">=2.6.4"
---
# File Upload Pattern

1. **Map**: Find the file input element (`<input type="file">`) using `browser_map`. It may be hidden beneath a stylized button.
2. **Upload**: Use `browser_upload` with `filePaths` (absolute local paths) and the input's `ref`, `selector`, `label`, or `nodeId`. Do NOT `browser_click` the upload button to open an OS dialog, as that will stall the agent.
3. **Verify**: Check for upload progress indicators or success messages via `browser_map({ delta: true })`.