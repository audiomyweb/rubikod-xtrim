# MÜSSLIN X’TRIM 1.6.0
### Electronic synthesis for standalone Akai MPC

![X’TRIM 1.6.0 — six native SDK interface previews](https://www.musslin.com/assets/XTRIM_v1.6.0_6_Pages.png)

**612 presets · 145 parameter IDs retained · six redesigned pages · MPC Plugin Builder SDK 1.2**

X’TRIM is an independent synthesizer for standalone MPC, built for melodic electronic music. The 1.6.0 release introduces a redesigned static cyan/violet interface while retaining the existing synthesis engine and sound library.

**Current release — successfully tested on the creator’s MPC (MPC OS 3.11).** Free download via MÜSSLIN, with email registration and optional donations.

[Download X’TRIM 1.6.0](https://www.musslin.com/members?product=xtrim-1-6-0) · [Product page / six pages](https://www.musslin.com/product-xtrim-1-6-0.html) · [French installation guide](https://www.musslin.com/downloads/XTRIM_v1.6.0_Guide_FR.md) · [Technical tests (FR)](https://www.musslin.com/downloads/XTRIM_v1.6.0_Resultats_FR.md) · [SHA-256](https://www.musslin.com/downloads/XTRIM_v1.6.0_SHA256.txt)

## What's new in 1.6.0

- Six native pages: MAIN, FX, OSC, ENV, LFO and GATE.
- New cyan/violet static skin and redistributed MAIN controls.
- Removed touchscreen keyboard, global octave buttons, internal pitch/modulation wheels and associated note-generation/monitoring paths.
- Preserved physical pads, external MIDI notes, pitch bend, CC1, sustain, expression and oscillator octave controls.
- 612 presets and the order of 145 parameter IDs retained. Historical keyboard controls remain reserved but inactive; old project transpositions using those controls must be applied directly in MPC.

## Installation

1. Back up projects and personal presets. Power off the MPC before changing its SD card.
2. Back up the existing **RubiKod - VST - X-TRIM** folder outside **VST2 Plugins**.
3. Extract the MPC ZIP and copy the complete inner folder **RubiKod - VST - X-TRIM** to **VST2 Plugins** at the root of your SD/USB drive.
4. Safely eject, reconnect and restart the MPC completely. Select X-TRIM in the external instrument list.

Requires standalone MPC OS 3.10.1 or later with External Plugin Support enabled (Preferences → Enhancements (Beta) → Enable Enhancements). ARM32 and ARM64 libraries included. Not compatible with MPC Sample; no desktop VST3 or AU build.

## Technical validation

| Test | Result |
|---|---|
| SDK 1.2 | Unmodified framework and tools; native, ARM32, ARM64 builds |
| Official SDK host at 44.1 kHz and 96 kHz | 19 PASS, 0 WARN, 0 FAIL at each configuration |
| Full bank comparison vs. 1.5.0 | 612 presets, same compiler, bit-identical in the tested scenarios |
| Q-Links | Mapping unchanged; 67 mapped slots target their own parameters in VST tests |
| Physical MPC | Creator reports successful use on MPC OS 3.11; broader validation remains ongoing |

MPC hardware behavior cannot be guaranteed from computer tests alone.

## Release history and known issue

- **1.6.0** — current release, creator-tested.
- **1.5.0** — withdrawn. A host-level incident was reported: audio continued, but track management and Q-Links became unresponsive, including effects on Hype. The touchscreen keyboard was suspected; removing it coincides with improved behavior, but the root cause has not been established. [Technical issue #1](https://github.com/audiomyweb/rubikod-xtrim/issues/1).
- **1.3** — earlier stable reference on [MÜSSLIN](https://www.musslin.com/laboratoire?lang=en#xtrim-13).

Historical Orbital v1.2 assets and release notes remain in this repository for reference. The current compiled download is distributed through MÜSSLIN; this repository does not publish the source code.

## Support

[Optional PayPal contribution](https://www.paypal.com/paypalme/YannickMusslin) · [MÜSSLIN](https://www.musslin.com)

Creative direction: **MÜSSLIN / RubiKod Records**. Independent AI-assisted development based on the inMusic MPC Plugin Builder SDK. Not endorsed by inMusic. The SDK's MIT notice and third-party notices are preserved in the package.
