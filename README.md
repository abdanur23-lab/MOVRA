<p align="center">
  <img src="assets/movra-banner.svg" width="100%" alt="MOVRA" />
</p>

<p align="center">
  <strong>An unofficial, open-source Minecraft: Java Edition launcher for Android.</strong><br>
  A mobile launcher with a distinct AMOLED-inspired purple identity.
</p>

<p align="center">
  <a href="https://github.com/abdanur23-lab/MOVRA/releases">
    <img src="https://img.shields.io/github/v/release/abdanur23-lab/MOVRA?style=for-the-badge&color=9B5CFF">
  </a>
  <a href="https://github.com/abdanur23-lab/MOVRA/releases">
    <img src="https://img.shields.io/github/downloads/abdanur23-lab/MOVRA/total?style=for-the-badge&color=7C3AED">
  </a>
  <img src="https://img.shields.io/badge/license-GPL--3.0-8B5CF6?style=for-the-badge">
</p>

> **Unofficial Modified Version.** MOVRA is an independent community modification. It is not an official Minecraft, Mojang, Microsoft, or Zalith Launcher product.

## About MOVRA

MOVRA is an Android launcher project based on the open-source Zalith Launcher 2 codebase. It retains the upstream launcher foundation while introducing MOVRA branding, a dark purple theme, and Android-focused customization.

**Development status:** Early development. The current APK is a debug build, not a stable production release.

## Current build

- Version: 0.1.0
- Build: Debug
- Minimum Android: 8.0 (API 26)
- Recommended APK: ARM64-v8a
- Test device: POCO X3 NFC / Snapdragon 732G / Adreno 618

## Download

Download the APK from the **[MOVRA Releases page](https://github.com/abdanur23-lab/MOVRA/releases)**.

Choose the ARM64-v8a package for most modern Android phones. Development artifacts are also available in [GitHub Actions](https://github.com/abdanur23-lab/MOVRA/actions).

## Project roadmap

- Minecraft version and profile management
- Fabric, Forge, and NeoForge support where available in the launcher core
- Renderer selection and compatibility checks
- Game memory and display settings
- Mod and resource-pack management
- Server list and multiplayer access
- Performance profiles for frame pacing, balanced thermals, and battery life

Roadmap items are not a promise that every feature is already implemented. Renderer compatibility and game performance depend on the device, GPU driver, Minecraft version, mods, and thermal conditions. MOVRA does not guarantee an FPS increase simply by installing the launcher.

## Build from source

Clone this repository:

    git clone https://github.com/abdanur23-lab/MOVRA.git

The project uses the Android Gradle build system. GitHub Actions workflows are provided in the Actions tab.

## Credits and licenses

MOVRA is a modified distribution based on [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2) and retains upstream copyright notices. MOVRA does not claim ownership of upstream code or third-party components.

- Main project license: [GPL-3.0](LICENSE)
- Upstream project: [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)
- Third-party libraries remain subject to their respective licenses; see the source repository for notices and dependency information.

This modified build does not bundle or reproduce the upstream project's proprietary User Agreement or Privacy Policy.

## Disclaimer

MOVRA is not affiliated with or endorsed by Mojang Studios, Microsoft, or the Zalith Launcher developers. Minecraft is a trademark of Microsoft/Mojang. Use offline accounts only in single-player or on servers that explicitly allow them. Use Microsoft authentication for services that require a licensed account.
