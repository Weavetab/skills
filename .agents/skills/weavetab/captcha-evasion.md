---
id: captcha-evasion
tier: general
triggers: []
tools: []
weavetab: ">=2.6.4"
---
# CAPTCHA Evasion & Handling

1. **Detection**: If `browser_navigate` stalls or `browser_map` reveals "Verify you are human" or Cloudflare interstitial pages, call `browser_captcha({ action: "detect" })` to inspect the challenge.
2. **Escalation & Solve**: If `human_needed` is `true`, pause with `browser_captcha({ action: "wait_for_user" })` or ask the user to solve the challenge manually. Otherwise call `browser_captcha({ action: "solve" })` and check progress with `action: "status"`.
3. **Slow Down**: Do not spam clicks or rapid navigations. Wait for page stabilization with `browser_wait({ for: "stable", timeout: 5000 })` when needed.
4. **Stealth Defaults**: Avoid rapid repeated actions or tight retry loops; let built-in human-paced interaction settle naturally.