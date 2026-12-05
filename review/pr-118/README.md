# Profile Buttons 1.5.9 — PR #118 review evidence

Code under review: [`d0cf66c`](https://github.com/atosivanovai-creator/hermes-webui-extensions/commit/d0cf66cc98458bf67fbc4d2f9c7064f4b38d2901). These screenshots are review attachments, not part of the gallery package.

## Normal profile switch

| Viewport | Before | Loading | Complete |
| --- | --- | --- | --- |
| Desktop (1440×900) | [Before](switch-desktop-before.png) | [Pending](switch-desktop-pending.png) | [Complete](switch-desktop-complete.png) |
| Mobile (390×844) | [Before](switch-mobile-before.png) | [Pending](switch-mobile-pending.png) | [Complete](switch-mobile-complete.png) |

The destination transcript request was held for the pending capture. The row and composer did not move (0 px change in both viewports). Send and input were blocked during loading, and there was no recovery note or additional composer dimming. The dashed pending pill indicates the transition. The green profile-switch notification belongs to WebUI.

## Classic scrollbars

[Dark theme](classic-scrollbars-dark.png) · [Light theme](classic-scrollbars-light.png) · [Overflowing row with edge fade](desktop-overflow-edge-fade.png)

Chromium reserved 10 px for the control element's classic scrollbar. The profile row measured 34 px for both 2 and 19 buttons, with a 0 px scrollbar strip and the gear aligned to the pills. The overflowing row had 998 px of scrollable overflow and 9 px edge fades. The mouse thumb appears on hover; dragging it scrolled the row by 428 px in the narrowed viewport.

## Physical phone

[Open system keyboard](mobile-keyboard-native.jpg)

The native keyboard screenshot was taken on a physical phone after installing Profile Buttons 1.5.9. It shows the active profile pill, composer and system keyboard together, with the chat ready. The other screenshots use fixture data in Chromium; they do not simulate or claim to show a real system keyboard.

## Local checks

Both WebUI `v0.52.732` (`ff60081cadd9587a6e7e48a1e9daf898b502a88a`) and `df51ba7e86d9a09bb886db830d402d9bab3df4e7` passed 14/14 Chromium suites from the unpacked 1.5.9 install ZIP. The JS and CSS served by WebUI matched the ZIP. Local gallery validation and safety scan passed, along with 10/10 extension Node tests, all 25 gallery behavior suites and registry generation.

Install ZIP SHA-256: `9411c307f316914ed46da9c90f3bee7dfd5bd181bc439ab23e6a846f0a2135d5`. Gallery runtime JS, CSS and manifest match that ZIP byte for byte. These are local results, not the GitHub Actions status of the PR.
