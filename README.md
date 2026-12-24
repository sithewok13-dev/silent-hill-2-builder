# Silent Hill 2 for iPhone: build your own

**Silent Hill 2 on iPhone**, made from your own PC copy of the game. It runs natively (no emulator), with the
[Enhanced Edition](https://enhanced.townofsilenthill.com/SH2/)'s fixes and HD packs, touch controls and 60 fps.
GitHub builds it for you, for free, and you can do it all from your phone.

<p align="center"><img src="docs/screenshots/restroom-mirror-james.jpg" alt="James, seen from behind, stands at a grimy mirror in a filthy, tiled public restroom, his tired face reflected." width="100%"></p>

<p align="center">
<img src="docs/screenshots/cutscene-lake-overlook.jpg" alt="James steps out of the shabby restroom building onto the overlook, a grey lake and misty wooded hills behind him." width="49%">
<img src="docs/screenshots/parking-lot-trail-sign.jpg" alt="James walks along a low stone wall at the end of the parking lot, past a purple road sign, tall pines and the lake beyond." width="49%">
<img src="docs/screenshots/restroom-wide-view.jpg" alt="A low view down the dirty restroom past a row of stained urinals, James walking toward the doorway at the far end." width="49%">
<img src="docs/screenshots/forest-trail-fog-trees.jpg" alt="James walks up a dirt trail between tall pines that fade into thick grey fog." width="49%">
</p>

<sub>Real screenshots: this port running the PC game's files on a computer, so they show the game without the touch buttons. All are from the opening of the game.</sub>

<p align="center"><img src="docs/screenshots/touch-controls.jpg" alt="The touch controls: a move stick under the left thumb, FIRE, AIM and ACTION at the bottom right, MAP, ITEMS and the flashlight at the top left, and the settings tray open under MENU" width="100%"></p>

<sub>The touch controls with the settings tray open, drawn by the port's own code and laid over a real frame of the game, as they look while you play.</sub>

**[Make it now](#make-it)** · [What you need](#what-you-need) · [Installing](#installing) · [Playing](#playing)

## Cool features

- **Native, not emulated:** the PC game's own code turned into iPhone code, so it runs smoothly.
- **The Enhanced Edition built in:** its fixes, HD textures, restored sounds and music, and the HD movies if you
  want them.
- **60 frames a second**, with the Enhanced Edition's 60 fps fixes. Or 30, for a cooler phone.
- **Full-screen widescreen** that fills your phone's screen.
- **Touch controls made for the game:** a stick appears under your left thumb (push past its ring to run), drag
  to look, and big FIRE, AIM and ACTION buttons. A quick tap does ACTION.
- **Modern or classic controls:** the stick points where James goes, or the original tank controls.
- **Free camera:** swap the fixed camera angles for a camera behind James that you turn with your thumb.
- **Photo camera:** take photos, bursts and selfies (the game freezes and the camera swings round to face
  James), or freeze a moment and walk the camera round it. Photos go to your Photos app.
- **A cheat:** hold the Pyramid Head helmet button. James can't die, his guns never run dry, and he gets the
  weapons, ammo, healing items and flashlight.
- **Controllers:** Xbox, PlayStation and MFi controllers work; the touch buttons hide while one is connected.

## Thanks

This only exists thanks to other people's hard work:

- **[cutarev](https://github.com/cutarev)**, who made [sh2-nx](https://github.com/cutarev/sh2-nx): Silent Hill 2's
  PC code turned into native code. The iPhone version is built on it. Thank you!
- **[r4lix](https://github.com/r4lix/sh2-nx)** and **Le Z**, for the port's Enhanced Edition support, widescreen
  and many fixes.
- **Elisha Riedlinger and the
  [Silent Hill 2: Enhanced Edition](https://github.com/elishacloud/Silent-Hill-2-Enhancements) team**, for years
  of fixes and the HD packs. The build downloads the packs from their own servers.
- **[ThirteenAG](https://github.com/ThirteenAG/WidescreenFixesPack)** for the widescreen fix,
  **[sp00nznet](https://github.com/sp00nznet/xboxrecomp)** for the code translator, and the SDL, FFmpeg and
  [ANGLE](https://chromium.googlesource.com/angle/angle) projects.
- **Konami and Team Silent**, for making Silent Hill 2.

## Sorry about the bugs

This is an unofficial fan project and the iPhone version is new, so please expect bugs. It plays on an iPhone,
but nobody has played it all the way through yet: it may crash or draw something wrong in places we haven't
reached. There's no multiplayer to worry about (it's a single-player game). The free camera can sometimes
peek through a wall, and the photo camera's frozen views can have gaps where the game never drew anything.
Sorry about that. If something goes wrong, please
[open an issue](https://github.com/sithewok13-dev/silent-hill-2-builder/issues) and attach `sh2.log` (and `sh2-crash.log`, if
there is one).

## What you need

- A free [GitHub account](https://github.com/signup).
- **Silent Hill 2 for PC** as **one file**: the game's ISO, or the installed game's folder zipped (.iso, .zip, .7z
  or .rar). A folder that already has the Enhanced Edition is fine too.
- A way to install apps from outside the App Store (see [Installing](#installing)).
- About **10 GB** free on your iPhone.

## Make it

1. **Share your game.** Put the file in Google Drive (or Dropbox). In Drive: tap **⋮ > Share**, set
   **General access** to **Anyone with the link**, then **Copy link**.
2. **Make your copy of this page.** Tap the green **Use this template** button at the top, then **Create a new
   repository**. Any name, choose **Private** (your game goes in it), **Create repository**.
   *Don't see the button? In Safari, tap **aA > Request Desktop Website**.*
3. **Build.** In your copy: **Actions** > **Build Silent Hill 2 for iPhone** > **Run workflow**. Paste your link
   in the first box and tap the green **Run workflow**. It takes about 30–40 minutes; you can close the page.
   A green tick means done. A red cross: tap it to see what went wrong, in plain words.
4. **Get the app and game files.** On your copy's front page, scroll to **Releases**:
   - **Silent Hill 2 app**: tap **SH2.ipa** and install it (see below).
   - **Game files**: download every **SH2-game-N.zip**, then in the **Files** app move them from *Downloads* to
     **On My iPhone > Silent Hill 2**.
5. **Play.** Open the app. The first time, it unpacks the zips (a few minutes) and deletes them.

## Installing

| | Cost | Computer? |
|---|---|---|
| **[SideStore](https://sidestore.io)** | Free (your Apple ID) | Once, to set it up. After that, open SideStore and tap **Refresh All** at least once a week: if you go past 7 days, SideStore and your apps expire and you'll need the computer again. |
| **[Signulous](https://www.signulous.com)** or **[UDID Registrations](https://www.udidregistrations.com)** | About $20 a year | No. Upload the IPA to their site and install from there. |
| **[Feather](https://github.com/khcrysalis/Feather)** | Your own [Apple Developer account](https://developer.apple.com/programs/) ($99 a year), or a signing service's certificate | No |

<details>
<summary>More options and details</summary>

- **[AltStore](https://altstore.io)** and **Sideloadly** are free too, but need a computer every week or every
  install.
- **[AppDB PLUS](https://appdb.to)** (about €12 a year) works like Feather: it needs a developer account or
  certificate.
- UDID Registrations also gives you certificate files you can use in Feather.
- Signing services are third parties, not part of this project. Apple sometimes revokes their certificates; the
  app then won't open until the service re-signs it.
- With a free Apple ID, iOS gives apps less memory space than the game normally reserves, so it runs with a
  smaller amount (`guest arena` in its log). A paid developer account removes that limit.

</details>

## Updating

In your copy: **Actions** > **Build Silent Hill 2 for iPhone** > **Run workflow**, with the link box **empty**.
Only the app is rebuilt (about 15 minutes). Install the new SH2.ipa the same way; your game files and saves stay.

## Playing

- **Move:** a stick appears under your left thumb. Push past its ring to run.
- **Look:** drag on the right side.
- **FIRE**, **AIM**, **ACTION** at the bottom right (a quick tap on the right is ACTION too); **MAP**, **ITEMS**
  and the flashlight at the top left.
- **MENU** (top right): tap to pause or skip; hold for settings (look speed, opacity, 60/30 fps, resolution,
  photo camera, cheat, classic controls, free camera).
- Controllers (Xbox, PlayStation, MFi) work; the touch buttons hide while one is connected.
- Phone warm? Set **RATE** to 30 or **RES** to BAL in the settings.

## Good to know

- **Keep your copy private** and don't share the app or game files: they're made from your game.
- A free GitHub account has 2,000 build minutes a month, but in a private copy every Mac minute counts as 10:
  a build uses about 150–200 of them (an update about 150), so about ten builds a month. If the ready-made parts
  don't download, the build makes them itself (it warns you): an hour more on the Mac, some 600 minutes more.
- Saves are in *Files > On My iPhone > Silent Hill 2 > data > save*.
- Problems? The app writes `sh2.log` (and `sh2-crash.log` after a crash) in the same Files folder.

The iPhone version, its touch controls and this template are by
[sithewok13-dev](https://github.com/sithewok13-dev/sh2-nx/tree/ios).

Silent Hill is a trademark of Konami. Not affiliated with or endorsed by Konami. This project contains nothing of
the game: you build from your own copy.
