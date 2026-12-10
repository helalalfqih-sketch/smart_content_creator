---
name: smart-content-flutter-ui-quality
description: Audit and improve the native Smart Content Creator Flutter application UI, accessibility, RTL, responsive layouts, motion and regressions while preserving the existing architecture.
---
# Flutter UI quality workflow
Read the current pubspec, theme, widget structure, localization, GetX controllers and tests. Preserve public interfaces, Firebase, SQLite/offline behavior and business logic. Use Flutter-native theme extensions, semantic widgets and platform animation primitives. Never import React Bits, CSS animation libraries or GSAP into native Flutter.

1. Audit existing screens and shared semantic tokens; capture baseline evidence at narrow and wide devices, Arabic RTL and English, dark/light, large text, keyboard and reduced motion where supported.
2. Plan a focused change with file-level scope, regression risks, measurable acceptance and rollback.
3. Reuse existing components, motion and state management. Do not add dependencies without compatibility and license review. Never execute unreviewed third-party scripts or hooks; never read or transmit secrets.
4. Run flutter analyze, flutter test and applicable integration tests. Validate in emulator and representative physical devices where available. Report PASS/FAIL/NOT TESTED; no unsupported performance claims.
5. Use Designlang and Playwright only for authorized browser targets, not as native Android validation. Follow the separate web skill for web_landing. Never use personal browser sessions or real production data; do not deploy or release.
