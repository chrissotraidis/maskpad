# MaskPad

<p align="center">
  <img src="ios/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="MaskPad app icon: a crescent controller">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Metal renderer" src="https://img.shields.io/badge/renderer-Metal-5E5CE6">
  <img alt="2 Ship 2 Harkinian source port" src="https://img.shields.io/badge/game%20code-2%20Ship%202%20Harkinian%20source%20port-FF9F0A">
  <img alt="Physical iPad tested" src="https://img.shields.io/badge/physical%20iPad-tested-30D158">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build MaskPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the MaskPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**The Legend of Zelda: Majora's Mask on iPhone and iPad, through the 2 Ship 2 Harkinian source port with native Metal rendering.**
MaskPad brings customizable touch controls, Files-based setup and support for
keyboards, pointing devices and iOS game controllers to Majora's Mask. Supply
your own supported copy of the game.

MaskPad packages the full
[2 Ship 2 Harkinian](https://github.com/HarbourMasters/2ship2harkinian) source
port by Harbour Masters as a native landscape iOS and iPadOS app. It renders
through Metal, imports your ROM through Files, and adds a phone and tablet touch
controller with movable, resizable and hideable controls, ported from
[HarkinianPad](https://github.com/chrissotraidis/harkinianpad). This repository
holds the mobile integration and reproducible build scripts. It contains no
Majora's Mask, ROM or playable ROM-derived archive.

> [!NOTE]
> **AI disclosure:** MaskPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns MaskPad's workflow, not the authorship of its upstream projects.

<a id="get-started"></a>
## Get MaskPad

Releases publish no app. MaskPad is compiled from the 2 Ship 2 Harkinian
decompilation, so each release holds only a PadMint recipe and checksums, and
[PadMint](https://github.com/chrissotraidis/padmint) makes your own copy.

You need an Apple Silicon Mac with Xcode, [Homebrew](https://brew.sh), your own
supported Majora's Mask ROM, and AltStore Classic, SideStore or Sideloadly.
Install the build libraries once, in Terminal:

```sh
brew install cmake ninja pkgconf sdl2 glew nlohmann-json libpng libzip \
  tinyxml2 libogg libvorbis opus opusfile sdl2_net
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose MaskPad. PadMint builds the app from this repository's
   [latest release](https://github.com/chrissotraidis/maskpad/releases/latest)
   and saves an unsigned IPA in your Downloads folder.
3. Install the IPA with your sideloading tool ([install guide](docs/install-ipa.md)),
   then add your ROM as described under [First launch](#first-launch).

The IPA contains code compiled from the decompilation. Keep it for yourself and
never share it.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's GitHub Cloud Build steps](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed).

**Updating:** run PadMint again for the newer release and install the new copy
over the old one with the same tool and Apple ID, and your saves stay. Back up
the MaskPad folder in Files first, and don't delete the existing app.

### First launch

MaskPad never downloads or bundles game data.

1. Launch MaskPad once so iOS creates its Files-visible folder.
2. Open **Files → On My iPhone/iPad → MaskPad**. This Files-visible MaskPad
   location is the app's **Documents** folder.
3. Copy one supported `.z64`, `.n64`, or `.v64` Majora's Mask ROM into
   **Documents**.
4. Return to MaskPad and select **Rescan**. Leave it open while local extraction
   runs.
5. Later launches load the generated `mm.o2r` directly.

When using LiveContainer, open MaskPad's application container and put the ROM
in its **Documents** folder. Do not put it in **SystemData**. Return to MaskPad
and select **Rescan**. This describes the expected file location and does not
claim complete LiveContainer compatibility.

The ROM and generated archive stay inside the app's Documents container. They
are ignored by Git and rejected by the repository and package audits.

## Current status

MaskPad 0.2.4 (build 8) is the current release. On a TV or monitor connected to
an iPad, the game now comes up the right way up and fills the screen. In
November 2026 it was installed over the previous build on an iPad Pro, with
saves kept, and played on a 1280×720 TV with a controller.

The app has been signed, installed, updated in place and played on a 12.9-inch
iPad Pro (6th generation) running iPadOS 26.5.2, with its ROM and saves
preserved, and in iPhone and iPad Simulators.

| Area | Current result |
|---|---|
| Native app | Full 2S2H app builds for arm64 iOS/iPadOS 15+ (Xcode 27's minimum) |
| Rendering | Metal gameplay renders in Simulator and on physical iPad |
| Game setup | Files-visible ROM discovery and local `mm.o2r` generation work |
| Touch | Stick, D-pad, A/B/Z, C buttons, shoulders, Start, persistent menu, and adjustable opacity |
| Layout editor | Move, resize, hide/show, reset, safe-area clamp, and device-class persistence |
| Lifecycle | Input, game simulation, audio, rendering, and configuration pause while iOS is inactive and restore on return |
| Input options | Touch plus existing keyboard, pointer, and SDL controller paths |
| Packaging | ROM, generated game data, signing material, and dependency-license audits |

Still open:

- Frame losses when an area loads, and occasional music skips.
- Physical Bluetooth, wired and natural-sleep controller acceptance, rumble,
  motion and two-controller checks.
- Headphone, Bluetooth, interruption and route-change audio.
- Signed installation on a physical iPhone, and longer thermal tests.

There is no App Store or TestFlight build. See
[remaining work](docs/remaining-work.md) and [test evidence](docs/testing.md).

## Frequently asked questions

<details>
<summary><strong>Where is the IPA?</strong></summary>

There is no public IPA. MaskPad is compiled from the 2 Ship 2 Harkinian
decompilation, so PadMint builds your own on an Apple Silicon Mac or on GitHub's
free Mac. See [Get MaskPad](#get-started).

</details>

<details>
<summary><strong>Does this repository include Majora's Mask?</strong></summary>

No. You must provide your own legally acquired supported ROM. Do not open
issues requesting game data or download links.

</details>

<details>
<summary><strong>Can it play Ocarina of Time or other N64 games?</strong></summary>

No. MaskPad is a native source-port integration of Majora's Mask and can't run
other Nintendo 64 games. Ocarina of Time runs on Ship of Harkinian in
[HarkinianPad](https://github.com/chrissotraidis/harkinianpad).

</details>

<details>
<summary><strong>How do the touch controls work?</strong></summary>

The left side has a separate D-pad, the control stick and Z. The right side has
Start, L, R and A/B/C targets aligned to the game's own HUD. Hold Z to latch it.
`•••` stays available when gameplay controls are hidden. **Settings →
Controls → Customize Touch Layout** moves, resizes (70% to 150%) and hides
controls, with separate phone and tablet layouts. **Touch Control
Transparency** adds an opacity slider. See the [controls guide](docs/controls.md).

</details>

<details>
<summary><strong>Can I hide touch controls and get them back?</strong></summary>

Yes. Open **Settings → Controls** and toggle **Touch Controls**. A controller
assigned to player 1 hides them automatically while **Auto-hide Touch Controls
with Controller** is on. While the controls are hidden, **Show Touch Controls**
brings them back at once, even with a controller connected, and turns auto-hide
off until you turn it on again.

</details>

<details>
<summary><strong>Does it support controllers and gyro aiming?</strong></summary>

2S2H's SDL2 controller path is built in, and automated reconnect and slot tests
pass. For gyro aiming, add the controller's motion sensor under **Settings →
Controls → Gyro** and turn on **Enhancements → Camera → First Person → Gyro
Aiming**. Physical Bluetooth, wired, natural-sleep, full-mapping, rumble,
motion and two-controller checks remain open.

</details>

<details>
<summary><strong>Does audio work?</strong></summary>

Speaker audio works on the tested physical iPad, although occasional music
skips remain under investigation. Headphone, Bluetooth, interruption, and
route-change acceptance still need physical-device coverage.

</details>

<details>
<summary><strong>Is this an App Store or TestFlight release?</strong></summary>

No. PadMint makes an unsigned IPA for personal re-signing. App Store,
TestFlight, AltStore PAL and other distribution channels have different
signing, review, account and regional requirements. See
[install options](docs/install-ipa.md#install-options).

</details>

## Report a problem

Use the [bug report form](https://github.com/chrissotraidis/maskpad/issues/new/choose)
for reproducible platform defects. Include your device and OS version, the
MaskPad version and build, your sideloading tool, and the steps that led to the
problem. Report sensitive vulnerabilities as described in [Security](SECURITY.md).

Never attach or request game data. That includes ROMs, `mm.o2r` archives,
saves, certificates and provisioning profiles.

## Build and contribute

Development uses an Apple Silicon Mac with Xcode, CMake, Ninja, Git and Python
3. The compile never reads your ROM. In a clean checkout:

```sh
scripts/check-repo-safety.sh
scripts/build-personal-ipa.sh --output artifacts/MaskPad-personal-unsigned.ipa
```

These commands document the maintained build process and are not a license
grant. Read [RIGHTS_AND_LICENSES.md](RIGHTS_AND_LICENSES.md) before copying,
modifying, or distributing MaskPad-owned work.

[Build instructions](docs/building.md) · [Contribution guide](CONTRIBUTING.md) ·
[Release checklist](docs/release-checklist.md) · [Testing](docs/testing.md) ·
[Implementation plan](docs/implementation-plan.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for MaskPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/maskpad/issues)
with your device, its OS version and the steps that led to it.

## License

Each upstream component retains its own license and copyright. MaskPad-owned
integration code, scripts, documentation, artwork, and original patch content
are publicly readable but currently carry no license grant. MaskPad is
therefore source-available, not broadly redistributable open source. See
[RIGHTS_AND_LICENSES.md](RIGHTS_AND_LICENSES.md).

This project builds on 2 Ship 2 Harkinian, libultraship, ZAPDTR, OTRExporter,
the Majora's Mask decompilation project, SDL, and their contributors. All
projects, copyrights, and trademarks belong to their respective owners.

## Legal

MaskPad is an unofficial, fan-made project. It is not affiliated with, endorsed
by, or sponsored by Nintendo or Harbour Masters. The Legend of Zelda: Majora's
Mask and related names and marks are trademarks of Nintendo (and their
respective owners). This repository contains no game data, ROMs, or extracted
assets. To use it, you need your own legally obtained copy of the game, and you
build it yourself on your own machine. Please don't share game files or builds
made from them.
