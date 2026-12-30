# Creator Kings

A Windows app for modding Crusader Kings III, without writing script or searching through folders.

This page holds the installer. Its versions are under [Releases](https://github.com/ManxomeFoe/creator-kings-downloads/releases).

## What it does

- Shows the world map of the game, or of any mod, on every start date, in thirteen map modes.
- Click a country for its ruler, coat of arms, vassals and land.
- Make a mod of your own, and change who rules a county, its culture, faith and prosperity, or a country's overlord.
- Search everything in the game by the name it has there.

This is an early version. More kinds of editing are on the way.

## What you need

- 64-bit Windows 10 or 11
- Crusader Kings III on Steam

## Installing

1. Download `Creator-Kings-Setup.exe` from the [newest release](https://github.com/ManxomeFoe/creator-kings-downloads/releases/latest).
2. Open it. It installs for you only, so it does not need an administrator.
3. Windows may say **Windows protected your PC**. The app is not signed by a publisher Windows knows, so it shows this for a new download. Press **More info**, then **Run anyway**.

Download it only from this page. To check that your file is the real one, open PowerShell in the folder it is in and run this. The result should match the SHA-256 written in the release:

```powershell
Get-FileHash .\Creator-Kings-Setup.exe
```

The app finds the game through Steam. If your game is somewhere else, choose its folder with **File > Find the Game**.

## Updates

The app looks here for a newer version when it starts, and shows an **Update** button if there is one. Nothing is downloaded or installed until you press it. You can also look yourself with **Help > Check for Updates**.

## Your mods

Nothing is written to a mod until you have seen the list of changes and saved it, and a backup is made first. The game's own files and Workshop mods are never changed. This is a new app, so keep a copy of your mod somewhere else too.

Removing the app keeps your mods and backups. Mods are in the game's own `mod` folder in Documents, and backups in `%APPDATA%\Creator Kings`.

## Something wrong?

Open an [issue](https://github.com/ManxomeFoe/creator-kings-downloads/issues) and say what you did and what happened.

---

This is a fan-made tool. It is not made or endorsed by Paradox Interactive.
