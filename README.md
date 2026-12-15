# MÜSSLIN X’TRIM
### Electronic synthesis for standalone MPC

![X’TRIM Orbital interface](assets/XTRIM-Orbital.png)

**412 presets · 8 voices · Stereo unison · Spectral morphing · Wavefolding**

X’TRIM combines three oscillators, rhythmic modulation and spacious effects in a touch interface built for standalone MPC. Play a chord, shape the spectrum, build a pulse, or move from a crystalline pluck to a widescreen pad.

**Free download. Optional donations.** This repository distributes the compiled MPC plugin and its presets. The source code is not distributed.

[♥ Support on PayPal](https://www.paypal.com/paypalme/YannickMusslin) · [Download the v1.2.0 MPC package](downloads/XTRIM-v1.2.0-MPC.zip?raw=1) · [Listen to the Nordwerk demo](assets/XTRIM-Nordwerk-Demo.mp3?raw=1) · [Présentation française](docs/Presentation-FR.md)

## Sound collections

| Collection | Presets | Character |
|---|---:|---|
| Nocturne | 100 | Melodic, atmospheric, electronic |
| Luxur | 100 | Chords, keys, stabs and deep house |
| Flandex | 100 | Cyber basses, spectral textures, rhythmic gates |
| Signature | 12 | Stereo unison and wavefolding |
| Nordwerk | 100 | Majestic pads, cinematic brass and hyper-electro motion |

## Instrument

- Three oscillators and eight-note polyphony.
- Table, Fold and Orbit spectra with morphing.
- Stereo unison, detune and LFO-modulated wavefolding.
- Multimode filter and two ADSR envelopes.
- Tempo-aware LFO and 16-step rhythmic gate with A/B morph, swing and repeats.
- Stereo chorus, ping-pong delay and stereo reverb.
- Six Orbital touch pages with Q-Link mappings.

## Installation

1. Back up your current X’TRIM folder and personal presets.
2. Unzip the download.
3. Copy the **inner folder** named **RubiKod - VST - X-TRIM** directly into **VST2 Plugins** at the root of your SD/USB drive.
4. Safely eject the drive, insert it into your MPC and restart.
5. Choose **X-TRIM** in the external instrument list.

Do not copy the outer ZIP extraction folder into VST2 Plugins. The plugin.json file must be directly inside RubiKod - VST - X-TRIM.

## Requirements

Standalone MPC with MPC OS 3.10.1 or later and External Plugin Support enabled. ARM32 and ARM64 libraries are included. This package does not include a macOS/Windows DAW VST3 or AU build. Resource use depends on the number of instances, voices and effects.

## Release status

The complete v1.2.0 package has passed SDK structure and preset checks. All 100 new Nordwerk sounds were rendered in simulation. Earlier builds were used on a user's MPC One G2. Full v1.2.0 hardware confirmation is pending.

v1.2.0 identifies this content and Orbital skin release, based on the Signature 1.1 sound engine. The curve in the header is decorative. Previous X’TRIM 010 projects may require reassignment because the instrument name changed in Signature.

[Release notes](docs/RELEASE-NOTES.md) · [SHA-256 checksum](downloads/SHA256SUMS.txt)

## Support

[Support MÜSSLIN / RubiKod on PayPal](https://www.paypal.com/paypalme/YannickMusslin)

Donations are optional, with no fixed amount. No payment is required to download X’TRIM and all 412 presets.

## Credits

Creative direction by **MÜSSLIN / RubiKod**. AI-assisted development based on the inMusic MPC Plugin Builder SDK and the author's X’TRIM sources. Independent project, not endorsed by inMusic.

The SDK's MIT notice is preserved in the package. The compiled X’TRIM plugin is provided as a free download. This repository does not publish the source code.
