# Gaku

A small canvas around your project's real web pages: see them side by side at phone, tablet and desktop
size, move and restyle things, and leave comments for yourself or your AI agent. For Windows 10 and 11.

## Install

1. Open the [latest release](../../releases/latest) and download `Gaku_<version>_x64-setup.exe`.
2. Run it. Windows may show **"Windows protected your PC"**, because the installer is not signed with a paid
   certificate: click **More info**, then **Run anyway**.
3. Gaku installs for your user only (no admin rights needed) and starts.

You do not need Node, git or anything else: Gaku brings its own copy of Node.js (its licence is in
`node-LICENSE.txt` in the program folder).

## Use

Choose **Add project** and pick a folder that has `.html` pages in it, or try the example. Gaku adds a
small `gaku.json` to the folder and keeps the board in its `canvas` folder. Removing a project from the
list never deletes its files.

## Updates

Gaku looks for a new version when it starts and every few hours. When there is one, the home screen shows
**Update now**: it downloads, installs and restarts by itself. Each update is signed, and Gaku refuses one
whose signature is not ours. Your projects and settings are not touched.

## Uninstall

Windows **Settings → Apps → Installed apps → Gaku**. Your project folders stay. Gaku's own list of projects
is in the `.gaku` folder in your user folder; delete it if you do not want it.
