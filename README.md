<p align="center">
  <img src="images/icon.png" width="128" alt="InstallDance icon">
</p>

<h1 align="center">InstallDance</h1>

<p align="center">Open a disk image, press Return, and the app inside is in Applications.</p>

<p align="center"><a href="https://github.com/embedint-installdance/InstallDance/releases/latest"><b>Download the latest version</b></a></p>

## What it does

InstallDance sits in the menu bar and watches for disk images being opened. When one holds an app, a small panel appears beside the disk's Finder window offering to copy it to Applications. When it holds an installer package instead, the panel offers to open it in Apple's Installer. Afterwards it can eject the disk and move the .dmg to the Trash.

The panel says what Install will do before you press it: a new install, an update from one version to the next, a downgrade, or a warning when a different app of the same name is already there. It also shows who signed the app, and warns about anything unidentified.

Return installs, Esc dismisses.

## Install

1. Download `InstallDance-<version>.dmg` from the [latest release](https://github.com/embedint-installdance/InstallDance/releases/latest).
2. Open it and drag InstallDance into Applications.
3. Open InstallDance from Applications. It lives in the menu bar, not in the Dock, and opens at login so it can notice disk images.

InstallDance needs macOS 26 or later. It is signed with a Developer ID and notarised by Apple.

## How it installs

The old copy goes to the Trash, never deleted, and only after the new one has been copied in beside it. If anything fails part way, the old app is left where it was. An app that was running is quit first and reopened afterwards.

## Settings

Click the InstallDance icon in the menu bar and choose Settings… to pick where apps install, what happens after installing (eject the disk, move it to the Trash, open the app, show a notification), and rules for particular disk images: ignore them, always ask, or install without asking.

To stop InstallDance for a while, choose Pause Watching from the menu.

## Updates

InstallDance checks for a new version once a day and asks before installing it. To check now, choose Check for Updates… in the menu, or click Check for Updates… in Settings › About. In Settings › General, Updates turns the daily check off, or lets updates install without asking.

---

© 2026 Embedint
