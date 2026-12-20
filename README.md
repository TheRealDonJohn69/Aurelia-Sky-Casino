# Aurelia Sky Casino

**A twin-airship casino over Vice City** · GTA VI story mode · VODKA on Windows x64

[Download the Windows installer ZIP](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/releases/download/v1.0.0/Aurelia-Sky-Casino-1.0.0-Windows-x64.zip) · [Installation](#install) · [Night gallery](#aurelia-after-dark) · [Release notes](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/releases/latest) · [Report a bug](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/issues/new)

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

**First release support** covers Windows x64, VODKA 0.8.1, game build 1.0.2.1, .NET Framework 4.8 and Python 3.10 or later. Start with a separate, clean runner folder. Setup checks exact file hashes and refuses incompatible or occupied paths.

### Install

1. Download **Aurelia-Sky-Casino-1.0.0-Windows-x64.zip** under [Releases](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/releases/tag/v1.0.0). Extract the entire folder outside VODKA. The GitHub source archives and the small `Aurelia.channel` file are not installers.
2. Use your own matching game installation and a working [VODKA runner](https://github.com/skuza-oss/vodka). Enable native mods and keep the standard `mods` folder. Exit the game.
3. From the [VISE 0.7.1 Windows x64 Runner Bundle](https://github.com/letilav0/VISE/releases/tag/v0.7.1), copy just the five files shown below into the runner folder. Keep the subfolders. Skip the root ViceHook bridge.
4. From [Kerosene 0.14.0-alpha](https://github.com/ACDevkit/Kerosene/releases/tag/v0.14.0-alpha), open **Kerosene-0.14.0-alpha-larp.zip** and extract only `mods/ViceHook.dll`. The trainer itself is optional. This build of ViceHook 0.20.0 differs from the standalone archive.
5. Copy both supplied `config-examples` INIs into the clean runner folder. They enable streaming and turn off the overlay, watches and save blob. Preserve any existing custom settings in your original installation.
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
  mods/ViceHook.dll                Kerosene archive
  vise.ini                         config-examples
  vise-vfs.ini                     config-examples
```

The required ViceHook DLL has SHA-256 `91795748aa4226a98a91b2a739508758c1b44f32978a7c6dc6fb537a4049a147`. A trainer update can replace the shared loader or host. If the club disappears, check those files before reinstalling.

## Playing

- **E** or **D-pad right** sits down and gets up. Confirming an exit during a live hand can forfeit your bet. Let the wheel stop before leaving.
- **Left / Right** chooses an action. **Enter** or **A** confirms. **V** switches camera. **Tab** changes the card display.
- At poker, choose your buy-in and deal. **Up / Down** adjusts a raise by $1. **Page Up / Down** adjusts by $10 or $100 depending on the table. **Home** selects the minimum legal raise and **End** selects all-in.
- At roulette, move with the arrow keys and change the wager with **Q / R**.
- Walk up the ribbed step onto the diving board, face the water and jump near the chevrons. Swim to the helipad end and face a ladder to climb out.

## Updates and removal

Aurelia uses **Meridian** internally. The helper checks GitHub Releases on startup and shows one notice in game. By default, close the game and run `mods\Meridian\update.bat` to install a newer signed release. Set `mods\Meridian\mode.txt` to `auto` for installation after exit, `notify` for notices only or `off` to disable startup checks. Checks contact GitHub for public release files. The helper sends no save data or inventory. It backs up changed files under `mods\Meridian\Backups`.

To remove the mod, save on solid ground, exit the game and move the three Meridian plugins, `mods\Meridian` and the 129 Aurelia stream files listed in `Meridian-files.json` out of the runner. Keep shared dependencies and any unrelated mods. Never remove the entire stream directory on a shared installation. The included guide explains the exact paths.

## Feedback

If something fails, [open an issue](https://github.com/TheRealDonJohn69/Aurelia-Sky-Casino/issues/new) with your game, VODKA, VISE and ViceHook versions, the first error and how to reproduce it. Please redact local paths and keep game archives, saves and full logs private.

The package includes original music and local reconstruction data. Supply your own game and dependencies. Credits and license notices are in the download. This is an independent fan project with no affiliation to Rockstar Games, Take-Two, VODKA, VISE or Kerosene.
