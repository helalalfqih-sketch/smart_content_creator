# Development-only UI/UX skills

This branch adds version-pinned agent skill files, not application runtime packages. No production theme, app runtime, dependencies, deployment workflow, or user data was changed.

## Available in the repository
- Designlang: extract-design skill and upstream MIT license.
- Playwright CLI: complete skill and reference Markdown plus Apache-2.0 license; the CLI executable and browser binaries are not installed.
- Original Flutter-native and separate web quality skills. Use Designlang and Playwright only on authorized browser targets; use Flutter tests for native Android.

## Optional source packs
Taste Skill, Impeccable, Transitions.dev and Transitions Polish are pinned to exact upstream commits in source-lock.json, but their full files are not committed or installed. Taste includes numerous assets and an automatic hook. The installer removes the known Taste hook, rejects unexpected hooks and symlinks, preserves notices, refuses overwrites, and does not execute any upstream scripts. Taste and Transitions are installed locally only under web_landing, not the native Flutter skill directory. Optional files remain ignored to avoid redistributing restricted assets or libraries. Review the source, bundled assets and terms before activating these local skills.

In a disposable Codespace or approved development checkout, run:
```bash
node --check docs/ui-ux/install-optional.mjs
node docs/ui-ux/install-optional.mjs --list
# After review of each pinned source and license:
node docs/ui-ux/install-optional.mjs --all --reviewed
```

## Runtime tools
The npm source versions in source-lock.json were read from the pinned upstream package manifests. Verify their availability and integrity in the package registry, then install only in an isolated developer-tooling directory (not in application/theme dependencies), using lifecycle scripts disabled and reviewed pinned versions. Browser binaries are a separate download. Verify CLI help/version and a fresh anonymous browser smoke test before claiming runtime readiness. Do not use personal sessions or upload production data. React Bits is excluded because this branch has no React frontend.

## Validation
Review the source hashes and license manifests, verify the branch diff is development-only, and run syntax and installer tests in an approved environment. Runtime install and browser/device regression tests remain NOT TESTED until executed. Existing platform quality gates are mandatory; do not publish or deploy automatically.

## Isolated GitHub Actions verification
The branch-only UI UX isolated tooling verification workflow checks pinned source copying in a disposable directory (no agent activation or upstream scripts). A separate GitHub-hosted job without an application checkout attempts registry verification, exact CLI installation with lifecycle scripts disabled, CLI help and browser installation/synthetic browser smoke tests. These runners are ephemeral; a successful run does not install local optional files in a future Codespace, persist browser binaries, authorize third-party code execution on a user device, or prove storefront/application regression coverage. Check job conclusions and logs for actual results. No automatic merge or deployment.
