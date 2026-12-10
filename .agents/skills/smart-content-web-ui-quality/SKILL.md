---
name: smart-content-web-ui-quality
description: Audit and refine the separate static web_landing website or Flutter web rendering with browser-based visual QA and accessibility; do not replace the native Flutter application.
---
# Web-only workflow
Identify the exact web target and current stack. Keep web_landing HTML/CSS/JS separate from lib/ Flutter UI. For Flutter web, implement rendering fixes in Dart using existing Flutter architecture. No React Bits unless a separately authorized React project exists; no GSAP runtime without compatibility, license and performance review.
- Use Designlang only on authorized URLs to inspect design tokens, typography, contrast and component patterns. Do not copy third-party assets or code.
- Preserve brand, RTL/LTR, dark/light, navigation, authentication, performance and existing functionality. Plan, implement minimally and validate at 320/390/768/1440 CSS pixels.
- Use Playwright only with fresh isolated anonymous browser sessions or synthetic test accounts; never attach to a personal logged-in browser, retrieve cookies/tokens, or upload private artifacts. Check focus, keyboard, overflow, reduced motion and regressions.
- External skills are references only; do not grant tool permissions, run unreviewed scripts/hooks, send data externally, or publish changes. Report actual results and unresolved blockers.
