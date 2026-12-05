# Profile Buttons — PR 118, round 5 evidence

PR head: `d38b60da3c16df6f038bb0c23794396a7672a204` (1.5.14).
Standalone release: [v1.5.14](https://github.com/atosivanovai-creator/hermes-profile-buttons/releases/tag/v1.5.14).
Install ZIP SHA-256: `5ea5d8ae9bbe21fd2dee7b81b34990835a785ae4d50b1d48229fd70e3f363d89`.

## 1.5.14 — long wait and source return

All captures use isolated fixture data. The wait note and highlighted destination are visible while the composer is locked. After cancellation the source chat is usable; the QA text in the returned shots was typed after recovery as an input check.

| Scenario | Pending | Returned |
|---|---|---|
| Chromium: held profile switch | [Screenshot](v1.5.14/chromium-profile-pending.png) | [Screenshot](v1.5.14/chromium-profile-returned.png) |
| Firefox: held New Chat request | [Screenshot](v1.5.14/firefox-newchat-pending.png) | [Screenshot](v1.5.14/firefox-newchat-returned.png) |

## 1.5.13 — earlier captures of the two required fixes and related UX changes

These were captured on the intermediate tested 1.5.13 package, not the final 1.5.14 package. The transition regression suites were subsequently repeated on 1.5.14.

- [Held replacement load with pending destination highlighted](v1.5.13/hung-sidebar-desktop-pending.png)
- Replacement chat usable: [desktop](v1.5.13/hung-sidebar-desktop-usable.png), [mobile viewport](v1.5.13/hung-sidebar-mobile-usable.png)
- Catppuccin light: [failed load](v1.5.13/hung-restore-catppuccin-light-failed.png), [recovered](v1.5.13/hung-restore-catppuccin-light-recovered.png)
- [Tablet-width New Chat usable](v1.5.13/hung-new-chat-tablet-usable.png)
- [Firefox toolbar focus](v1.5.13/firefox-toolbar-tab-order.png); the tab-order assertion is behavioral, not established by one still image.

Earlier [device captures and 1.5.12 screenshots](../pr-118/README.md) remain historical evidence. No new physical-phone or Zen acceptance is claimed for 1.5.14.

## Local verification

23/23 Node tests in each standalone and gallery suite; 72/72 completed transition suite-host pairs across Chromium and Firefox on three pinned revisions; 25/25 gallery behavior suites; gallery validation, safety scan and registry generation passed. The browser gate was resumed after readiness/navigation timeouts, not a single uninterrupted all-green matrix. No assertion changes were made during acceptance. This is targeted regression coverage, not a new full visual/touch/theme matrix. No WebUI core changes, runtime dependencies or permissions added. Cancellation does not delete an empty chat already created on the server. See PR discussion for reviewer follow-up.
