# Profile Buttons 1.5.6 — PR #118 review evidence

## Physical phone

The profile row remains visible above the focused composer while the phone's system keyboard is open. This is a contributor-supplied screenshot of the updated extension on a physical phone, not a viewport simulation.

[Open the native keyboard screenshot](mobile-keyboard-native.jpg)

## Chromium test captures

The other captures were taken with fixture data from the unpacked 1.5.6 ZIP. Mobile device sizes are emulated.

| State | Evidence |
| --- | --- |
| Handoff on desktop | [Row visible before the hint](desktop-handoff-row-before.png) · [Hint visible without overlap](desktop-handoff.png) |
| Handoff on mobile | [Row visible before the hint](mobile-handoff-row-before.png) · [Hint visible without overlap](mobile-handoff.png) |
| Queue on mobile | [Expanded card](mobile-queue-expanded.png) · [Collapsed pill](mobile-queue.png) |
| Switch and rollback both fail | [Visible recovery message and locked composer](failed-rollback.png) |
| Light theme | [Mobile profile row](mobile-light-theme.png) |
