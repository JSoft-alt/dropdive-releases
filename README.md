# DropDive

A voice assistant for your computer. It floats over your screen and can listen, talk, look at your screen and use your apps for you. You can run it with local models or with cloud ones.

This page has only the downloads. The source code isn't published here.

## Download

| System | Download | Needs |
|---|---|---|
| **Mac** | [DropDive-mac.zip](https://github.com/JSoft-alt/dropdive-releases/releases/download/v0.6.22/DropDive-mac.zip) | Apple Silicon (M1 or later), macOS 14 or later |
| **Windows** | [DropDive-windows.zip](https://github.com/JSoft-alt/dropdive-releases/releases/download/v0.6.15/DropDive-windows.zip) | Windows 10/11 x64, NVIDIA GPU recommended for local models |

All versions and release notes are on the [Releases page](https://github.com/JSoft-alt/dropdive-releases/releases).

## Install on Mac

1. Download `DropDive-mac.zip` and open it.
2. Drag **DropDive** into your **Applications** folder.
3. Open it. macOS asks for permission to use the microphone, the screen and Accessibility. Allow them so DropDive can hear you and use your apps.

The Mac app is signed with a Developer ID and notarized by Apple, so it opens without a warning.

## Install on Windows

1. Download `DropDive-windows.zip`, right-click it and choose **Extract All**.
2. Put `DropDive.exe` wherever you like and open it. There's nothing to install.
3. The first time, Windows may show "Windows protected your PC", because the app isn't signed yet. Choose **More info**, then **Run anyway**.

## Updates

**Mac:** DropDive checks this page once a day. When a new version is out, it installs it while DropDive is put away. To check yourself, open **Settings → General → Updates**, or use the menu bar icon. It only installs updates signed by the same developer.

**Windows:** open **About → Check for a new version**. If there is one, DropDive opens this download page. Replace the old `DropDive.exe` with the new one; your settings stay.

## Checking a download

Each download has a matching `.sha256` file. To check the file, run:

```
shasum -a 256 DropDive-mac.zip
```

On Windows, in PowerShell:

```
Get-FileHash DropDive-windows.zip
```
