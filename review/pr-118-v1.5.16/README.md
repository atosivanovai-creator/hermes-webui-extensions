# Profile Buttons 1.5.16 — review evidence

These screenshots accompany the simplified candidate requested in the maintainer's [architecture recommendation](https://github.com/hermes-webui/hermes-webui-extensions/pull/118#issuecomment-7461254561). They are not part of the installable extension.

Final ZIP SHA-256: `a2e57a5a83d9e665d1bf861f77bdc6f557e858943fde8c51fb38db032a32b751`. Browser fixture host: WebUI `96b7b5157842f974016bf95ffd3a2292174b7cb9`.

| Evidence | Description |
| --- | --- |
| [Desktop](native-wait-1440.png), [tablet](native-wait-820.png), [mobile](native-wait-390.png) | Chromium synthetic fixture: ordinary slow native switch, waiting guidance, no movement of the composer or row. |
| [Desktop German](locked-note-layout-de-1440.png), [mobile German](locked-note-layout-de-390.png) | Explicit presentation fixtures with a full synthetic transcript and a persistent warning in flow. Last message and controls remain within the scroll viewport. Separate functional recovery checks verify the real recovery and focus behavior. |
| [Firefox keyboard focus](firefox-toolbar-tab-order.png) | Real keyboard navigation in the browser fixture; visible focus on an unpressed profile pill. |
| [Physical phone keyboard](mobile-native-keyboard.jpg) | Owner-provided screenshot after installing 1.5.16; native keyboard, focused input and profile row visible together. Image metadata removed without changing pixels. Not a fault-injection or gesture test. |

Local checks: 21/21 unit tests, 25/25 catalog behaviors, 12/12 targeted browser suite/engine pairs on final package. No new full multi-host regression, exact prior race reproduction, or direct Zen/screen-reader acceptance is claimed. The maintainer's next review remains independent.
