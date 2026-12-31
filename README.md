# GH Roadie

**Songs, fixes and instrument setup for Definitive Edition**

Formerly GH Song Library.

Manage the songs in **Guitar Hero World Tour: Definitive Edition** on your PC: see what is installed, sort it into
playlists, find and fix songs that cause trouble, and get new ones.

Unofficial, and not connected with the makers of the game, the mod or the sites it searches. It comes with no songs.

## [⬇ Download GH Roadie](https://github.com/pmcmillan317/gh-roadie/releases/latest/download/GHRoadie.zip)

For Windows 10 or 11 (64-bit), with the game already installed. About 35 MB. No account or login is needed.

1. Right-click the downloaded `GHRoadie.zip` and choose **Extract All**. Don't run it from inside the zip.
   Keep the folder somewhere of your own, such as Documents. In Program Files it can't update itself.
2. Open the new folder and double-click **GH Roadie**. If Windows says "Windows protected your PC", click
   **More info**, then **Run anyway**. The app isn't signed, so Windows doesn't know it. If it is blocked with no
   **Run anyway**, that is Windows' Smart App Control, and the app can't run while it is on. Turning it off affects
   your whole PC, so that is your call.
3. Click **Choose game folder** and pick the folder that has `GHWT_Definitive.exe` in it.

Already have the app? Press **Update app** inside it instead of downloading it again. If that fails on an old copy
kept in a folder whose name has letters from another alphabet, download GH Roadie again. Your settings are kept.

## Before you start

- **Copy the game's `DATA\MODS` folder somewhere safe first.** The app repairs songs as soon as it reads them, and
  adds small mods of its own that stop three crashes and a freeze in the game, show the character pictures the game
  leaves out, and keep Random off Quebec City, which can freeze it. Original note files are kept,
  so a repair to the notes can be undone; a folder name, title or artist it changed stays changed. You can turn the repairing off under
  **Settings**.
- While the game is running, the app changes no songs.
- It has been tried on one PC, with Definitive Edition 1.4.3.5. Yours may behave differently.

## What it does

- Lists your songs, says what is wrong with them, and fixes many of those problems.
- Sorts songs into the game's playlists, and suggests some.
- Gets songs from Chorus Encore (nothing to set up) and from the GHWT:DE community Google Drive. To search the Drive
  in the app you need a free Google key. Without one, download a song from the Drive in your browser, one song's
  folder at a time, and the app offers to install it.
- Installs song files (.zip, .7z, .rar, .sng) that you drop on it.
- Switches characters and venues off and on, both the ones you added and the ones that come with
  the game. The game needs at least four characters and one venue, any you like as long as each instrument is covered. Sorts and filters the list, makes added characters smaller or bigger, and deletes the ones
  you added (to the Recycle Bin).
- Searches GameBanana, and the community Drive with a free Google key, for characters and venues that players have
  made, and adds the one you pick. It adds other mods you drop on it, too.
- Checks your game folder for missing files and other things that can stop the game or a controller working.
- If you like, puts a star after the songs you can sing, in the game's own song list.
- Has an optional helper for Xbox One guitars and electronic drum kits (so far only the PDP RiffMaster for Xbox has been tried). The app downloads it when you check what's plugged in or install it.
- Starts the game, and runs the game's own updater.

The **Help** button in the app, and `README.txt` in the download, answer common questions.

## Problems

Press **Help**, then **Copy details for help**, and paste that into a
[new issue](https://github.com/pmcmillan317/gh-roadie/issues). Anyone can read issues, so look it over first.

On the releases page, `GHSongLibrary-update.zip` is what **Update app** downloads. It doesn't run on its own.
`GHSongLibrary.zip` is the same file as `GHRoadie.zip`, kept for links made before the app's name changed.
`GHRoadie-helper.zip` is the optional helper. The app downloads it by itself, so you don't need to.
