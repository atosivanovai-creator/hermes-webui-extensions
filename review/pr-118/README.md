# Profile Buttons 1.5.12 — review evidence

Code under review: [`d2ec2804ca45decde38c0024a6874ee65ce3b129`](https://github.com/atosivanovai-creator/hermes-webui-extensions/commit/d2ec2804ca45decde38c0024a6874ee65ce3b129).

The automated captures use the exact accepted install ZIP in disposable WebUI instances with fixture data. Owner-supplied device captures are identified separately below. These review attachments are not part of the gallery runtime package.

## Pending switch

| Layout | Dark | Light |
| --- | --- | --- |
| Desktop 1440 × 900 | [Pending](switch-desktop-dark-pending.png) | [Pending](switch-desktop-light-pending.png) |
| Mobile 390 × 844 | [Pending](switch-mobile-dark-pending.png) | [Pending](switch-mobile-light-pending.png) |

- [Failed native load and recovery](superseded-load-failed.png)
- [Tablet touch, 820 px](switch-tablet-dark-pending.png)
- [Open desktop workspace](switch-desktop-workspace-pending.png)
- [19-profile row at rest](desktop-overflow-edge-fade.png) · [Hover thumb](desktop-overflow-hover.png)
- [Firefox desktop short labels](labels-firefox-1440-dark.png) · [Firefox narrow light viewport](labels-firefox-390-light.png)

The pending destination is highlighted while the source stays pressed, and the composer is visibly dimmed. The row/composer/textarea displacement was 0 px in all six switch layouts on each browser/host. Short labels fit without clipping; genuinely long names keep their cap. The reserved active indicator does not change button widths. Keyboard focus is revealed clear of the fade on returning with Tab.

## Local verification

- Chromium 159.0.8154.6: 17 suites × 3 pinned hosts, 51 successful suite-host pairs.
- Firefox 159.0: 15 suites × 3 pinned hosts, 45 successful suite-host pairs.
- Each final host/engine run completed in full with exit 0. No partial-run union is counted.
- CDP touch gestures and forced classic scrollbars were verified in Chromium, not counted as Firefox coverage. Firefox narrow/touch viewports are not physical mobile-browser emulation.
- Node 13/13; catalog behavior 25/25; validation/safety and registry generation passed for 29 entries/artifacts.
- The 42 theme/mode contrast combinations passed, minimum 4.69:1.

Hosts: `6818961ca78c1af53eb7e6677fb3a3798350c4cb` (exp-v0.52.773), `ff60081cadd9587a6e7e48a1e9daf898b502a88a` (v0.52.732), and `df51ba7e86d9a09bb886db830d402d9bab3df4e7`.

Install ZIP SHA-256: `85f0536e2c00dc00aee72591875262353a89959ef9c480bbf8e0f90f6ca268b4`. The gallery JS, CSS and runtime manifest match this package byte for byte.

## Owner-supplied device captures

The owner provided these after installation of the accepted 1.5.12 package and approved their use for this review. The mobile image shows a real phone's on-screen keyboard, the focused empty composer and the profile row together, not a loading state. It is not a gesture test. Its metadata-only cleanup preserved the pixels and ICC profile; the original is unchanged.

![Real phone with the native on-screen keyboard open](mobile-keyboard-native.jpg)

The desktop capture is from Zen Browser at default zoom. All five short profile names are visible without ellipsis.

![Zen Browser at default zoom after the label correction](zen-default-zoom.png)

These local results do not assert GitHub CI success or maintainer approval.
