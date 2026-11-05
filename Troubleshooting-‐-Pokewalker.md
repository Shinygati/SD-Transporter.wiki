# Virtual Pokéwalker: setup and troubleshooting

SD Transporter • Updated 5 November 2026 • Main v1.5.1 builds

This guide covers the virtual Pokéwalker used with HeartGold/SoulSilver ROMs,
the console companion apps, and Android/iPhone handoffs. The separate
real-cartridge development branch is covered at the end. It has not yet had a
physical cartridge send/return round trip verified.

If a Pokémon has just disappeared, go directly to **Section 7**. Preserve the
current files before reinstalling, starting another stroll or resetting data.

## 1. Choose the correct setup

| Setup | Where to put the game, save and walker | Recommended starting point |
| --- | --- | --- |
| 3DS or DSi using a ROM | Console SD/microSD | Launch the console-SD TWiLight installation and use the modified Nightly bootstrap. |
| DS/DS Lite using an R4 or other flashcart | Flashcart microSD | Flashcart menu → TWiLight → HGSS through the modified Nightly bootstrap. |
| DSpico on DSi/3DS | Console SD for the baseline setup in this guide | The Pico can launch TWiLight, but the loaded menu, selected storage and available SD access still matter. See Section 9. |
| Real HGSS cartridge on DSi/3DS | Real cartridge plus a walker on console SD | Requires the separate cartridge launcher; the normal Slot-1 launch does not install the virtual walker patch. See Section 12. |

The normal ROM setup uses two separate components: the patched TWiLight menu
provides the option, and the modified bootstrap installs the in-game protocol.
Installing only one of them is insufficient.

## 2. Set up TWiLight Menu++ correctly

### Install the complete base menu

Start with a working TWiLight installation for your console or flashcart.
Use the base version specified by the SD Transporter package; the current
patched theme sources are based on TWiLight Menu++ 27.25.1. The official guides
explain the platform installation process, but their latest download may be a
different version from this project's base:

- [Official 3DS installation guide](https://wiki.ds-homebrew.com/twilightmenu/installing-3ds)
- [Official DSi installation guide](https://wiki.ds-homebrew.com/twilightmenu/installing-dsi)
- [Official flashcart installation guide](https://wiki.ds-homebrew.com/twilightmenu/installing-flashcard)

An update containing only our three theme loaders is an overlay, not a complete
TWiLight installation. Keep the base menu's `main.srldr`, settings program,
fonts, themes and other required resources.

### Apply the project files last

Close the console software before replacing files. Back up your existing game
saves, walkers and configuration first. Extract the project archive on the PC,
then copy the **contents** of its `SD` folder to the relevant card's root. In a
source-and-build archive this may instead be under `compiled/SD`.

The resulting paths should include:

```text
/_nds/nds-bootstrap-nightly.nds
/_nds/nightly-bootstrap.ver
/_nds/TWiLightMenu/akmenu.srldr
/_nds/TWiLightMenu/dsimenu.srldr
/_nds/TWiLightMenu/r4menu.srldr
```

Do not leave these nested under `/SD/_nds/` or `/compiled/SD/_nds/` on the card.
Merge the program folders while retaining your saves and existing settings.

| Theme in use | Patched loader |
| --- | --- |
| DSi, 3DS, Saturn or Homebrew Launcher style | `dsimenu.srldr` |
| R4 or Game Boy Color style | `r4menu.srldr` |
| Acekard/Wood style | `akmenu.srldr` |

Use the files from the same project package. Updating TWiLight or downloading a
different Nightly afterward can replace the custom files. If you update the
base menu, reapply a compatible project overlay afterward.

### Configure the game

1. Put the HGSS ROM and its existing save on the intended card. For an initial
   check, use an unmodified dump and a known-good save.
2. Open the patched TWiLight menu and browse that same storage device.
3. In TWiLight settings, select **Nightly** for nds-bootstrap. Where a flashcart
   **Game Loader** choice is offered, use **nds-bootstrap** for this setup.
4. Highlight HeartGold/SoulSilver, press **Y**, and set **Virtual Pokewalker: On**.
5. Check for any per-game bootstrap override and choose Nightly or the global
   default. The patched menu also forces the custom Nightly route when its
   virtual walker option is active; a stock menu does not provide that routing.
6. Launch HGSS normally. Leave ordinary HGSS run-mode settings at their normal
   default; the ROM is a DS game. Do not confuse this with the separate cartridge
   launcher, which itself must start in DSi mode.

For the usual save-folder layout:

```text
/roms/nds/Pokemon HeartGold.nds
/roms/nds/saves/Pokemon HeartGold.sav
/roms/nds/saves/Pokemon HeartGold.walker
```

The walker is derived from the **actual save path**, so a different save-folder
setting can place it elsewhere. Confirm which save HGSS really loaded. Do not
switch save slots, trainer saves or save locations while a stroll is active.

### Install a companion

- **3DS:** install `cias/3DS-Pokewalker.cia`, or use
  `3ds/pokewalker3ds/pokewalker3ds.3dsx` through Homebrew Launcher.
- **DS/DSi:** run `roms/nds/Pokewalker-NDS.nds` with working SD/DLDI access.
- **Android/iPhone:** install the matching phone build and use console Wi-Fi
  sync to receive a Pokémon. A backup export is not a normal active profile.

Keep the console and phone builds aligned when updating sync features. Do not
uninstall a phone app holding an active Pokémon just to resolve an update or
signing error; return it or preserve its recovery data first.

## 3. Complete the first stroll

1. In HGSS, open its normal Pokéwalker menu and choose the appropriate send or
   connection option.
2. On the actual connection/search screen, hold **SELECT** to activate the
   virtual walker.
3. Wait for the exchange, transfer animation and the game's own saving to finish.
4. Close HGSS before opening the companion. Do not treat a completed animation
   alone as proof that all game saving has finished.
5. Open the companion and select the matching `.walker`. Check the trainer ID
   and partner before earning progress or sending it to a phone.
6. Before leaving the console companion, press **START — Save and exit**.
   Wait for saving and verification to finish. A save error requires attention;
   it is not a successful exit.

The current console update shows saving stages and locks its controls during
the save. The 3DS app blocks HOME during that operation. Power-off and external
reset shortcuts cannot be prevented by the companion.

To return: return the Pokémon from the phone first if it owns it, save and exit
the console companion, then use HGSS's **Return from a Stroll** or **Receive a
Gift** as appropriate. Hold SELECT during the connection search and wait for
HGSS to finish its normal saving. Keep the same HGSS save and walker pairing.

**Use SELECT alone.** SELECT + LEFT is a virtual-walker reset shortcut.
HGSS also has its own destructive Pokéwalker reset controls. Do not use reset
shortcuts as a general troubleshooting step.

## 4. The Virtual Pokewalker option is missing

Check these in order:

1. Confirm that the selected game is HeartGold or SoulSilver. The option is not
   offered for Diamond, Pearl, Platinum or Gen V.
2. Confirm that the loader for the active theme was replaced with our patched
   file. Replacing `dsimenu.srldr` does not update the R4 or Acekard theme.
3. Check which TWiLight installation actually started. A console SD and a
   flashcart can each contain their own `_nds/TWiLightMenu` folder.
4. On DSi/3DS, try the console-SD installation and browse the ROM there as a
   baseline. The current code treats console-SD and flashcart-backed launches
   differently; a DSi-featured flashcart route is not automatically equivalent
   to the DS-mode flashcart route.
5. If the option vanished after an updater ran, reapply the compatible patched
   menu files.

The setting is stored on the selected device at:

```text
/_nds/nds-bootstrap/pokewalker.ini
```

Each ROM has a section keyed by **SHA-1 of its exact full path**, including
`sd:/` or `fat:/`, case, spaces and filename:

```ini
[<40-character path hash>]
VIRTUAL_WALKER = 1
ROM_PATH = sd:/roms/nds/Pokemon HeartGold.nds
```

Renaming or moving the ROM changes that key. Re-enable the option through Y
after an intentional move. Editing the INI alone does not install a missing
patch or bypass an unsupported storage route.

## 5. The option is on, but HGSS keeps searching

1. Press/hold SELECT **after entering the game's connection screen**.
2. Check that `nds-bootstrap-nightly.nds` is our modified build. An unrelated
   upstream Nightly with the same filename does not contain this project's patch.
3. Confirm that the game went through nds-bootstrap rather than a flashcart
   kernel, Pico Loader or an external forwarder that bypassed the patched menu.
4. Keep the game, its save and walker on the same supported filesystem. The
   launcher refuses a split game/save-device arrangement for this feature.
5. Check for a phone lease. A checked-out walker is deliberately unavailable
   to HGSS until it is returned or explicitly recovered.
6. Check `/_nds/nds-bootstrap/pokewalker-error.txt` if present. It may identify
   a bad file size, phone lock, missing payload or another preparation failure.
7. For a ROM hack, compare with an unmodified HGSS dump. Altered IR routines
   can prevent signature detection; the patch does not assume every hack works.

An ordinary active `.walker` is exactly **65,536 bytes**. A blank file created
before first registration is not the same as a registered walker containing a
Pokémon. Never truncate or pad an existing file to force it to load.

## 6. White screens, missing Nightly version or pauses

### TWiLight goes white before the ROM browser

This is a menu/startup problem, before HGSS's virtual walker is running.
Confirm that the complete base menu and its resources are present, then
recheck the matched patched theme files and the device being used. Restore a
known-good menu copy to isolate the issue. Do not delete saves or walkers.

### Nightly says “No version available”

Check both files at the card root paths:

```text
/_nds/nds-bootstrap-nightly.nds
/_nds/nightly-bootstrap.ver
```

The version display reads a separate marker file. A missing marker alone does
not prove the executable is absent, and a displayed version does not prove the
executable matches it. Recopy both from the same project archive. The bootstrap
also does not have to appear in the normal ROM browser to be usable.

### HGSS goes white/black after launch

Record whether Release boots while the custom Nightly does not. Check the
actual Nightly path, game-loader choice, per-game overrides and installed
package version. A working stock Release is useful diagnostic evidence, but
does not establish that the custom virtual walker patch is active.

### The transfer animation briefly pauses

SD reads and verified writes can cause a pause. Allow communication and saving
to finish rather than immediately resetting. A persistent freeze still needs
investigation: record the screen, whether music/animation continues, whether
it occurred before/after SELECT, and whether the game confirmed completion.
Do not assume a freeze is harmless, or that an SD-speed warning proves its cause.

If investigating the card, copy the entire card to a PC before filesystem checks
or formatting. Formatting is not the first troubleshooting step and does not
repair missing Pokémon data by itself.

## 7. A Pokémon disappeared, or the companion is empty

**Stop new transfers and preserve the current files first.**

1. Do not start another stroll, reset Pokéwalker data, force-unlock repeatedly,
   delete profiles, or reinstall an app holding the only remaining copy.
2. If an app still shows the Pokémon in memory, keep it open. Retry its save or
   use its explicit recovery/export controls before closing it.
3. Copy the affected save folder and `transfers/backups` folder to a PC. Keep
   every neighbouring file that exists, including:

```text
Game.walker
Game.walker.bak
Game.walker.tmp
Game.walker.bak.tmp
Game.walker.replace-old
Game.walker.phone
Game.walker.lease
Game.walker.returned
Game.walker.session-....receipt
transfers/backups/...
```

4. Confirm that you reopened the same trainer save, storage device and walker
   path. A different folder or save can look like missing progress.
5. If `.walker` is missing but `.tmp`/`.bak` files remain, **do not launch HGSS
   again before preserving/recovering them**. The normal ROM launcher can create
   a blank file when the active filename is absent, obscuring the original state.
6. Use the recovery controls below. Do not simply rename arbitrary backups into
   active files or delete ownership records to get past a lock.

The reported first-watt disappearance has not been reproduced on physical
hardware. The latest console safeguards reject unexpected partner loss in an
ordinary companion save, but they do not establish the original cause as fixed.

### Recover a missing active file

On the current NDS/3DS companion:

1. Rescan `/roms`, then press **SELECT** from the walker file list to open Recovery.
2. Use **Y** to select the affected walker/history where available.
3. Press **SELECT** within Recovery to inspect interrupted-save candidates.
   START also opens this flow when no normal history snapshots are available.
4. Use **L/R** to inspect candidates and their trainer/pack details.
5. Press **A** to restore the deliberately selected candidate, then reopen it
   from the normal file list.

The candidate types are `.tmp`, `.replace-old`, `.bak` and `.bak.tmp`. A `.tmp`
may be newer than a `.bak`, but the suffix alone does not prove it is the right
state. Missing-file recovery refuses an existing active target and does not
bypass a phone lease. Preserve all candidates until the outcome is confirmed.
If a blank active file has already been recreated, preserve it too and inspect
the history-restore flow below; missing-file recovery will not overwrite it.

### Restore an older history snapshot

- From companion **Settings**, press **X** for Recovery copies.
- From the file list, **SELECT** can find histories even when active files are missing.
- On a locked-walker screen, **R** opens Backups.
- In Recovery, use **Y** to change walker and **L/R** to change snapshot.
- **START** opens the selected history's restore confirmation; inspect it and
  confirm with **A**. START has this recovery function inside that browser, not
  the ordinary “Save and exit” function.

Restoring history is a rollback, not a merge with the HGSS save or phone. It
can revoke an outstanding phone session. Restoring a snapshot from before a
successful game return can also recreate an already-returned Pokémon; use
recovery only to resolve an actual loss or interrupted operation.

History keeps up to **10 recovery snapshots per walker**, not ten total across
the app. Active data and handoff safety records are separate from that limit.

## 8. “Save failed” or unsaved progress

Keep the companion open and use its retry action. Do not assume that the
Pokémon visible on screen has reached disk.

Check free space, card write protection, and the exact save stage/error. Close
other tools that might be changing that same file. If the app reports that the
file changed outside the app, preserve both the on-disk files and any export
still available in memory before deciding which state to recover.

The current **Save and exit** path exits only after successful final-file
verification. Known save errors keep the app open. Use it rather than cutting
power or relying on an external reset. A backup in the folder is useful recovery
evidence; it is not by itself proof that the newest active save succeeded.

If caught Pokémon or items disappear after restarting, include whether the
active `.walker` existed, whether only `.tmp`/`.bak` remained, the exact exit
method and any save error. Repeatedly catching new rewards can overwrite useful
older recovery evidence.

## 9. DSpico, BOOT.NDS and BOOT_ALT.NDS

The two supplied launchers have identical ARM9 launcher code, but BOOT_ALT has
a DSi-enhanced header and a different ARM7 build. Their filenames alone do not
tell you which menu installation or storage selection will be used.

For the console-SD setup:

1. Install the complete menu and our patched overlay on the DSi/3DS SD card.
2. Put the ROM, save and walker on that console SD card.
3. If using the prepared Pico DSi-mode package, its `Console-SD` contents go on
   the console SD; `Pico-microSD/BOOT_ALT.NDS` goes on the Pico card.
4. The console-SD `/_nds/primary` marker asks the upstream Pico/flashcart
   launcher to select the console-SD menu when that SD is accessible.
5. Once in TWiLight, confirm that you are browsing the console SD and use the
   modified Nightly bootstrap. An existing setting can still remember another
   browser device.

The marker cannot unlock SD hardware access. If the console SD is unavailable
from that Pico boot environment, launch TWiLight through the console's normal
homebrew entry point instead. Pico-to-console SD routing remains a hardware
verification item; the package is not proof it works on every firmware setup.

Do not assume hiding and execution are the same issue. Manually unhiding an
option or setting an INI value does not add a storage backend. The working
DS-mode flashcart path and the DSi-featured flashcart path are distinct.

## 10. Phone handoff or Wi-Fi problems

### Normal handoff

1. Connect both devices to the same local network.
2. On the console companion, open the intended walker and **Settings → Phone sync**.
3. Leave that screen open. Enter its current IP address on the phone; the
   default service port is **30820**. No six-digit pairing code is required.
4. Choose **Receive Pokemon from console**, or **Return Pokemon** for the return.
5. Wait for confirmation and verify which device owns the active Pokémon.

After a successful handoff, the sender's active Pokémon leaves that device.
Recovery snapshots remain available only through recovery. Do not keep using
two copies because both screens briefly retained old information.
If the console is on its locked-walker screen, back out to the file list before
exiting. Do not force-unlock merely to close the companion.

For a connection reset or timeout, check the IP address, the console's Phone
sync screen, the app versions, phone permissions, and guest-network/client
isolation. A router's 2.4/5 GHz bands can communicate if the router bridges
them; matching the band alone does not resolve client isolation. No internet
port forwarding is needed for a normal same-network handoff.

Do not open Wi-Fi setup/scan while returning a Pokémon. Configure networking
first, leave the scan screen, then open Phone sync. On Android, scroll down to
Console Wi-Fi sync if it is below the active profile's controls.

### DS Lite Wi-Fi

The NDS companion's manual Wi-Fi setup screen is specifically enabled for DS
Lite. It supports compatible open/WEP networks, not WPA-only networks. Hidden
SSIDs can be entered manually; SSID case and WEP key format matter. Configure
this before checking a walker out to a phone.

The NDS build and native 3DS build use different network stacks. Running the
NDS app on a newer console does not automatically give it all the native 3DS
app's Wi-Fi capabilities. If the manual DS Lite screen is absent on DSi/3DS,
that is not by itself a missing-file error.

### Locked, duplicated or unconfirmed copies

- Retry the same pending transaction/session first. An unconfirmed return
  keeps the phone copy frozen until the console confirms storage.
- If both devices appear usable, stop activities and preserve both states.
  Do not repeatedly send each over the other.
- If the phone is genuinely unrecoverable, use the console's explicit
  **Recover/Force unlock** flow. This restores an earlier checkout snapshot
  and revokes the old phone session. It cannot merge later phone-only progress.
- If the console's active files were intentionally deleted, use the companion's
  file-list **Y → matching HGSS destination** return/recovery flow where offered.
  It still requires the correct destination game under `/roms`. Do not create a
  new stroll or new active file over a phone-owned Pokémon just to enable sync.

## 11. Steps or watts do not look right

- The default timer rate is **one step every ten seconds**. A full group of
  twenty credited steps normally earns one watt; a partly completed cycle can
  make the first watt appear sooner.
- NDS/DSi time-based walking requires the companion to remain open. Sleep can
  be credited when the open app wakes; time after exiting is not simulated.
- On the native 3DS app, check the physical-pedometer and timer settings
  separately. Turning off the timer does not necessarily turn off the pedometer.
- On phones, check the selected profile's step source and motion permissions.
  Time-based walking is off by default. Background behavior differs by platform.
- Radar and Dowsing spend watts, while some walking events can award additional
  rewards. A casual watt/step comparison can therefore differ from the ordinary
  twenty-step conversion.
- Check current-stroll versus lifetime totals. A normal return to HGSS resets
  stroll progress; it does not mean lifetime history should disappear.

If the issue persists, record the exact app/build, step source, timer rate,
starting/ending step and watt counters, sleep/exit behavior, and whether any
activities or reward events occurred.

## 12. Separate real-cartridge launcher

The normal main build does not install the virtual walker when simply opening
a real HGSS cartridge through TWiLight's Slot-1 option.

The separate local branch `feature/real-cartridge-pokewalker` provides
`Virtual-Pokewalker-Cartridge.nds`. It targets DSi and 3DS with a real HGSS
cartridge in Slot-1 and the walker on the console's FAT32 SD card. It is a
standalone program, not a replacement for the main ROM loaders.

Launch that program in DSi mode from the console-SD TWiLight installation. Its
default file is:

```text
/roms/nds/saves/Cartridge-<game code>-<header CRC>.walker
```

The filename identifies a game/header version, not a unique physical cartridge.
Two identical-edition cartridges can share that path. Follow its included
README and check the displayed partner/trainer before using it.

**Physical cartridge communication and cartridge-save round trips remain
unverified.** Software build and hook checks are not a substitute for those
tests. Keep an independent cartridge-save backup before initial testing.

## 13. Information to include in a support report

Provide:

- Console model, flashcart/Pico model if applicable, and boot entry used.
- Whether the game is a ROM or a real cartridge; game language/revision if known.
- The project package/build and companion format: NDS, 3DS CIA/3DSX, Android or iPhone.
- Active TWiLight theme, selected storage, loader choice and Nightly setting.
- Exact sequence, screen and message: send, companion save, phone receive/return,
  Receive a Gift, or Return from a Stroll. Include the exit method used.
- Whether the partner, caught Pokémon, items or all data are missing, and
  whether either app still has a copy loaded in memory.
- Preserved affected files and recovery folders, before new transfers or resets.

Useful logs, **if present**, on the relevant card:

| File | Purpose |
| --- | --- |
| `/_nds/nds-bootstrap/pokewalker-error.txt` | Walker preparation error |
| `/_nds/nds-bootstrap/pokewalker-status.txt` | Available DS flashcart launch diagnostics |
| `/NDSBTSRP.LOG` | Bootstrap logging when enabled/generated |
| `/data/pokewalker/save-error.log` | NDS companion save errors |
| `/data/pokewalker/sync-error.log` | NDS companion sync errors |
| `/3ds/pokewalker3ds/save-error.log` | Native 3DS companion save errors |
| `/3ds/pokewalker3ds/sync-error.log` | Native 3DS companion sync errors |

Some logs are written only for particular modes or after an error. Their
absence alone does not prove that the patch was never loaded. Do not include
Wi-Fi passwords, private signing keys or complete game ROMs in a public report.

## References

Project behavior and recovery controls were checked against the current source
and `howtouse.txt` on 5 November 2026. General TWiLight installation references
are linked in Section 2; custom patch restrictions and features in this guide
belong to SD Transporter rather than stock TWiLight Menu++.

[SD Transporter project](https://github.com/Shinygati/SD-Transporter) ·
[TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu) ·
[nds-bootstrap](https://github.com/DS-Homebrew/nds-bootstrap)
