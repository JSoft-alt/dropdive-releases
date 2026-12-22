# DropDive

A voice assistant for your computer, formerly called Parachute C. It floats over your screen and can listen, talk, look at your screen and use your apps for you. You can run it with local models or with cloud ones.

This page has only the downloads. The source code isn't published here.

## Download

| System | Download | Needs |
|---|---|---|
| **Mac** | [Parachute-C-mac.zip](https://github.com/JSoft-alt/parachute-releases/releases/latest/download/Parachute-C-mac.zip) | Apple Silicon (M1 or later), macOS 14 or later |
| **Windows** | Coming soon | Windows 10/11 x64, NVIDIA GPU recommended |

The file keeps its old name so that earlier versions can update themselves. All versions and release notes are on the [Releases page](https://github.com/JSoft-alt/parachute-releases/releases).

## Install on Mac

1. Download `Parachute-C-mac.zip` and open it.
2. Drag **DropDive** into your **Applications** folder.
3. Open it. macOS asks for permission to use the microphone, the screen and Accessibility. Allow them so DropDive can hear you and use your apps.

The Mac app is signed with a Developer ID and notarized by Apple, so it opens without a warning.

## Updates

DropDive checks this page once a day. When a new version is out, it installs it while DropDive is put away. To check yourself, open **Settings → General → Updates**, or use the menu bar icon. It only installs updates signed by the same developer.

## Checking a download

Each download has a matching `.sha256` file. To check the file, run:

```
shasum -a 256 Parachute-C-mac.zip
```
