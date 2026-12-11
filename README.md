# Wallpaper Add-On (PM&CM)

Pictures behind the Photo Mode / Cinematic Mode menu windows, BPEM to move and zoom them, and Text Bolden.

> **Local games only.** Single player / your own local Left 4 Dead 2 game with `sv_cheats 1`. Not for official or VAC servers.

![The app](App%20screenshot.png)

## Features

- 36 built-in pictures (from the Steam Workshop add-on - see below)
- BPEM - Background Picture Editing Mode: move and zoom each picture
- Picture opacity and brightness so the text stays readable
- Text Bolden: bold menu text in any colour (made by the optional app)
- Your own pictures with the optional Wallpaper Add-On app

## Download

Get **Wallpaper Add-On Manager v54.zip** from [Releases](../../releases). Unzip it anywhere and keep the `payload` folder next to `Wallpaper Add-On Manager.exe`.

The add-on itself is on the Steam Workshop: [Wallpaper Add-On (PM&CM)](https://steamcommunity.com/sharedfiles/filedetails/?id=3854121158).

## About the pictures

This download does **not** include the 36 built-in wallpaper pictures - they are fan art that belongs to their artists, so they are not hosted here. If you subscribe to the Wallpaper Add-On (or All In One) on the Steam Workshop, the app finds it and keeps its built-in pictures automatically. Your own pictures always work (Add from my PC / Add from web).

## What the app does

Installs, switches on/off and removes the mod files in your Left 4 Dead 2 folder - nothing else. No admin rights, no background service, no registry writes, no telemetry. Full list: [WHAT THE APP DOES.txt](WHAT%20THE%20APP%20DOES.txt).

## Is it safe?

- Open source: the whole app is one C# file, [`Manager.cs`](source/Manager.cs)
- Built with the C# compiler that comes with Windows - no packer, no obfuscation
- Asks Windows for no admin rights (`asInvoker` manifest)
- Scanned with Windows Defender before release
- SHA-256 checksums are listed with each release - compare with `Get-FileHash`

Unsigned tools from individuals sometimes get "unknown publisher" reputation warnings even when clean. You can read the source and build it yourself with `tools/build.ps1`.

## Use

Start a map, type `sv_cheats 1` in the console, then Esc > the mod's pause-menu button, or press **F4**. See [HOW TO USE.txt](HOW%20TO%20USE.txt) for all controls.

## The family

| Mod | App | Links |
|---|---|---|
| Photo Mode (Standalone) | none needed | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854117899) · [GitHub](https://github.com/syctics/L4D2-Photo-Mode) |
| Cinematic Mode (Standalone) | Cinematic Mode Manager | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854120139) · [GitHub](https://github.com/syctics/L4D2-Cinematic-Mode-Manager) |
| Wallpaper Add-On (PM&CM) | Wallpaper Add-On Manager (optional) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854121158) · [GitHub](https://github.com/syctics/L4D2-Wallpaper-Add-On-Manager) |
| All In One Mod Menu | All In One Mod Menu Manager | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854122300) · [GitHub](https://github.com/syctics/L4D2-All-In-One-Mod-Menu-Manager) |

Fan-made and free. Left 4 Dead 2 belongs to Valve; this project is not affiliated with Valve.
