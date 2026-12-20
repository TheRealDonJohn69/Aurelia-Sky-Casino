# Aurelia Sky Casino

**A twin-airship casino over Vice City** · GTA VI story mode · VODKA on Windows x64

**[Download Quick Setup for Windows x64](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/releases/download/v1.0.0-r2/Aurelia-Quick-Setup-1.0.0.zip)** · [Installation](#install) · [Night gallery](#aurelia-after-dark) · [Release notes](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/releases/latest) · [Report a bug](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/issues/new)

![The ivory and teal Aurelia twin airship with a bow helipad, pool and two decks](Airship.png)

Land on the bow, cross the pool bridge and take a seat at one of four tables. Follow the outside stairs to the rooftop club, or try the springboard and swim underneath the bridge. The pink **Vice City Casino** marker sits over the water at **2565, 390, 165**.

| Table | Game | In-game stakes |
| --- | --- | --- |
| 1 | Blackjack | $100 to $500, natural pays 3 to 2 |
| 2 | Texas Hold'em | $100 to $500 buy-in, $2/$5 blinds |
| 3 | Single-zero roulette | $100 straight up, up to $400 on outside bets |
| 4 | High-stakes Hold'em | $2,000 to $10,000 buy-in, $50/$100 blinds |

![The casino floor with Art Deco chandeliers, gaming tables and bar](Lobby.png)

## Aurelia after dark

![Night render of Aurelia. The twin airships carry two lighted decks, a pool and a bow helipad.](NightFlight.png)

| Pool deck | Casino entrance |
| :---: | :---: |
| ![The illuminated pool and diving board from above the bow](PoolDeck.png) | ![The bridge leads over the pool to the gold doors beneath the Sky Club marquee](Bridge.png) |

### Top floor · Sky Club

![The Sky Club dance floor with a compass inlay, curved timber ceiling, chandelier and DJ booth](SkyClub.png)

| Sky Bar | Open-air terrace |
| :---: | :---: |
| ![The green and gold bar beneath the Aurelia crest on the upper deck](SkyBar.png) | ![A corner banquette, table and golden rails overlooking the stern](Terrace.png) |

[Install Aurelia](#install) · [Table controls](#playing)

## Before you fly

This independent mod is for **single-player story mode**. It can change your character's cash balance. Back up your save on solid ground before testing. The **Practice** balance uses separate chips if the wallet cannot be verified. No real money is involved.

**Requirements** — Windows x64, [VODKA 0.8.1](https://github.com/skuza-oss/vodka), GTA VI build 1.0.2.1, .NET Framework 4.8, [Python 3.10 or later](https://www.python.org/downloads/windows/) and 2 GB of free space.

### Install

**Already playing Aurelia 1.0.0?** No update is needed. Quick Setup is for first-time installs.

Start with a clean VODKA runner, enable native mods, keep the default `mods` folder and exit the game.

1. **Get the installer.** [Download Quick Setup](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/releases/download/v1.0.0-r2/Aurelia-Quick-Setup-1.0.0.zip). Right-click the ZIP and choose **Extract All** outside the VODKA and game folders.
2. **Run Install Aurelia.cmd** from the extracted folder. Drag the folder containing `vodka.exe` into the prompt or paste its path. Confirm the game folder or enter the folder containing `levels.rpf`.
3. **Type `INSTALL`** after checking the paths. When setup finishes, launch **Story Mode** through VODKA.

Quick Setup verifies the Aurelia r2 and VISE 0.7.1 downloads from GitHub (up to 131 MB). It adds missing dependencies, including ViceHook 0.20.0, and rebuilds 129 files from your local game. If a file conflicts, setup stops and leaves it in place.

<details>
<summary>Manual installation with the full Windows ZIP</summary>

1. Download [Aurelia-Sky-Casino-1.0.0-r2-Windows-x64.zip](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/releases/download/v1.0.0-r2/Aurelia-Sky-Casino-1.0.0-r2-Windows-x64.zip). Extract the entire folder outside VODKA and the game directory.
2. Start with a clean [VODKA runner](https://github.com/skuza-oss/vodka). Enable native mods, keep the standard `mods` folder and exit the game.
3. Copy the five files marked **VISE** below from the [VISE 0.7.1 Windows x64 Runner Bundle](https://github.com/letilav0/VISE/releases/tag/v0.7.1). Keep the subfolders.
4. From the Aurelia ZIP, copy `prerequisites/mods/ViceHook.dll` into the runner’s `mods` folder. This is the exact ViceHook 0.20.0 build Aurelia uses. Keep just one copy under `mods`.
5. Copy `vise.ini` and `vise-vfs.ini` from `config-examples` into the clean runner folder. Keep your original custom configuration in a separate folder.
6. Double-click **Install.cmd**. Select the runner folder containing `vodka.exe` and the game folder containing `levels.rpf`. If asked, select your installed `python.exe`. Review the checks, then type `INSTALL` to confirm. Setup reconstructs 129 files locally and verifies their contents before installing. Allow at least 2 GB of free space.
7. Launch story mode through VODKA. Approach from open water and wait for the deck to load before landing. Look for both pool ladders before diving in.

```text
VODKA/
  vodka.exe
  xinput1_4.dll                    VISE
  vise_core.dll                    VISE
  plugins/vise-vfs.asi             VISE
  profiles/1.0.2.1.json            VISE
  profiles/natives.1.0.2.1.json    VISE
  mods/ViceHook.dll                Aurelia ZIP → prerequisites/mods
  vise.ini                         Aurelia ZIP → config-examples
  vise-vfs.ini                     Aurelia ZIP → config-examples
```

Setup checks the exact files above. If you already have a different loader or configuration, use a separate runner folder to preserve your existing setup.

</details>

The [full Windows ZIP](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/releases/download/v1.0.0-r2/Aurelia-Sky-Casino-1.0.0-r2-Windows-x64.zip) includes the license notices, installation guide and `Meridian-files.json` manifest.

## Playing

Fly toward the pink **Vice City Casino** marker at **2565, 390, 165**. Wait for the deck to load before landing and check for both ladders before diving in.

- **E** or **D-pad right** sits down and gets up. Confirming an exit during a live hand can forfeit your bet. Let the wheel stop before leaving.
- **Left / Right** chooses an action. **Enter** or **A** confirms. **V** switches camera. **Tab** changes the card display.
- At poker, choose your buy-in and deal. **Up / Down** adjusts a raise by $1. **Page Up / Down** adjusts by $10 or $100 depending on the table. **Home** selects the minimum legal raise and **End** selects all-in.
- At roulette, move with the arrow keys and change the wager with **Q / R**.
- Walk up the ribbed step onto the diving board, face the water and jump near the chevrons. Swim to the helipad end and face a ladder to climb out.

## Updates and removal

Aurelia uses **Meridian** internally. Aurelia’s updater checks this project’s GitHub Releases on startup and shows one notice in game. By default, close the game and run `mods\Meridian\update.bat` to install a newer signed release. Set `mods\Meridian\mode.txt` to `auto` for installation after exit, `notify` for notices only or `off` to disable startup checks. Checks contact GitHub for public release files. The helper sends no save data or inventory. It backs up changed files under `mods\Meridian\Backups`.

To remove the mod, save on solid ground, exit the game and move the three Meridian plugins, `mods\Meridian` and the 129 Aurelia stream files listed in `Meridian-files.json` out of the runner. Keep shared dependencies and any unrelated mods. Never remove the entire stream directory on a shared installation. The included guide explains the exact paths.

## Feedback

If something fails, [open an issue](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/issues/new) with your game, VODKA, VISE and ViceHook versions, the first error and how to reproduce it. Please redact local paths and keep game archives, saves and full logs private.

The package includes original music and local reconstruction data. Supply your own game and VODKA. Credits and license notices are in the full Windows ZIP. This is an independent fan project with no affiliation to Rockstar Games, Take-Two, VODKA, VISE or ViceHook.

<!-- gtavimods-TUUJ -->
