# MoonOS Launcher Remix

An independent remix of the MoonOS launcher, inspired by the original MoonOS project.

## About

MoonOS Launcher Remix is a community-driven remix of the launcher associated with the MoonOS project. It aims to build upon the original work by introducing new features, improvements, and bug fixes.

This repository is maintained independently and is not an official release of the original MoonOS project.

## Current Features

- **Icon pack support:** customize application icons using compatible icon packs.
- **Ad-free experience:** no advertisements.
- **Lightweight design:** designed to provide a lightweight launcher experience.
- **App management:** review installed applications and uninstall apps directly from the launcher.
- **Quick wallpaper selector:** choose from nine preloaded wallpapers or use an image from your gallery. More wallpaper options are planned for future updates.
- **Dynamic Island-style interface:** displays dynamic information, including music playback controls and a countdown.

## Known Issues

The following four issues have been reported and remain **pending resolution**. Fixes are expected to be addressed in **version 1.1.1**. This is a planned target, not a confirmation that the fixes have already been implemented.

| ID | Area | Description | Status | Target |
|---|---|---|---|---|
| MOON-BUG-001 | App Drawer / UI | Text from the next app-drawer page (for example, a partial label) may appear at the right edge of the current page. Page content should remain within its own bounds. | Pending | v1.1.1 |
| MOON-BUG-002 | App Drawer / Wallpaper | In some cases, the wallpaper remains blurred after exiting the app drawer. The wallpaper should return to its normal sharp appearance on the home screen. | Pending | v1.1.1 |
| MOON-BUG-003 | Notifications / Permission | Notification access permission does not persist. The permission or its enabled state may not remain saved as expected. | Pending | v1.1.1 |
| MOON-BUG-004 | Notifications / Notification bar | The notification bar disappears unexpectedly. The cause still needs investigation, including whether Android is stopping a related background service. | Pending | v1.1.1 |

All four issues are currently unresolved. Their status will be updated only after the corresponding changes are implemented and tested.

## Installation Notice — Google Play Protect

Google Play Protect may display a warning or block the installation of MoonOS Launcher Remix because the application includes notification access permission, which is intended for features planned in future updates.

**Important:** Do not disable Google Play Protect entirely just to install this application. Review any security warning and the requested permissions carefully before proceeding. Only install the APK if you trust its source.

## Original Project and Credits

The original project is **[MoonOS](https://github.com/Himplacencio/mi-p-gina)**, created and maintained by **[Himplacencio](https://github.com/Himplacencio)**.

We acknowledge and appreciate Himplacencio's work on MoonOS and the original launcher, which serve as the inspiration and starting point for this remix.

For the original Android launcher, visit the official MoonOS website:

- **Official Android launcher download:** https://moonoslinux.com/#android
- **Original MoonOS repository:** https://github.com/Himplacencio/mi-p-gina
- **Original project owner:** https://github.com/Himplacencio

**MoonOS Launcher Remix is an independent community project.** It is not affiliated with, endorsed by, or officially maintained by Himplacencio or the MoonOS project. The name MoonOS is used to identify the project that inspired this remix. The official download link above refers to the original launcher, not this Remix.

## What This Remix Aims to Provide

- A gradual migration of the original Java codebase toward **Kotlin**.
- New features and functionality.
- Bug fixes and stability improvements.
- Further enhancements while acknowledging the original project.

The original launcher was written in Java. The Remix is undergoing a progressive transition toward Kotlin; Java source files may remain in use alongside Kotlin during this process. The migration is ongoing and should not be considered complete.

Specific changes and additions will be documented as development progresses.

## Build Configuration and Android Compatibility

The project's build setup and Android compatibility are part of the ongoing technical review. This includes reviewing:

- Gradle and Android Gradle Plugin configuration.
- Kotlin plugin configuration and Java/Kotlin interoperability.
- Compile SDK, target SDK, and minimum supported Android version.
- Declared dependencies, plugin versions, and build requirements.
- Compatibility considerations across supported Android versions and devices.

Exact version requirements and compatibility claims will be documented after they have been verified against the project configuration and tested builds. They should not be inferred from the original launcher or from an unverified development environment.

## License

This project is licensed under the **GNU General Public License v3.0 only (GPL-3.0-only)**. See the [LICENSE](LICENSE) file for the complete license text.
