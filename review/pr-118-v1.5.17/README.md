# Profile Buttons 1.5.17 — requested review screenshots

Fresh Chromium screenshots from the exact 1.5.17 install ZIP on an isolated WebUI fixture (`96b7b5157842f974016bf95ffd3a2292174b7cb9`). ZIP SHA-256: `00438cfc5ea7fd7570a7214958d7e76a8a22caa7c7dbb536c9156c9308ea5855`.

| Requested state | Screenshots |
| --- | --- |
| Three profiles, no overflow, 1440 px | [Dark](idle-1440-dark.png), [light](idle-1440-light.png) |
| Three profiles, no overflow, 390 px | [Dark](idle-390-dark.png), [light](idle-390-light.png) |
| French wait note with a long profile name, 390 px | [Dark](wait-fr-long-mobile-dark.png), [light](wait-fr-long-mobile-light.png) |
| Rollback error toast | [Screenshot](rollback-toast.png) |
| Workspace panel at 1280 px | [Screenshot](workspace-1280.png) |

The fixture checks confirmed no overflow for the three-button row, the wait note within the 370 px composer, and exact row/composer width and left-edge alignment with the workspace open (592 px). The rollback screenshot shows the source chat restored with the normal error toast. All eight files use synthetic fixture data and have no image text/EXIF metadata.

The only runtime change from 1.5.16 is recovery punctuation. The new unit test checks both recovery messages, with and without a profile suffix, in all 15 locales (60 combinations); the previous release fails it. All 22 unit tests and 25 catalog behavior suites pass. The [1.5.16 physical-phone keyboard image](https://github.com/atosivanovai-creator/hermes-webui-extensions/tree/50d1715be5c1aeb7e6762e4c5681e86f54514f6b/review/pr-118-v1.5.16#readme) remains evidence of that version, not a new physical-device capture for 1.5.17.
