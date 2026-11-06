# Virtual Pokéwalker ROM setup and troubleshooting

SD Transporter • Updated 6 November 2026 • v1.6.2

This guide covers the virtual Pokéwalker used with HeartGold/SoulSilver ROMs
and real cartridges, the console companion apps, and Android/iPhone handoffs.

If a Pokémon has just disappeared, go directly to **Section 8**. Preserve the
current files before reinstalling, starting another stroll or resetting data.

## 1. Choose the correct setup

The v1.6.2 release has one folder per setup. Open only the one that matches
your console, then follow its `README.txt`.

| Release folder | Where the game, save and walker live | How you start it |
| --- | --- | --- |
| `DS or DS Lite - flashcart` | Flashcart microSD | Flashcart menu → `BOOT.NDS` → TWiLight → HGSS |
| `DSi - flashcart` | Flashcart microSD | Flashcart menu → `BOOT.NDS` → TWiLight → HGSS |
| `3DS - flashcart` | Flashcart microSD | HOME Menu → flashcart → `BOOT.NDS` → TWiLight → HGSS |
| `DSi - custom firmware` | Console SD card | Unlaunch → TWiLight → HGSS |
| `3DS - custom firmware` | Console SD card | HOME Menu → TWiLight Menu++ → HGSS |

The ROM setup needs two parts working together: the patched TWiLight menu
provides the **Virtual Pokewalker** option, and the modified Nightly bootstrap
puts the walker into the game. Installing only one of them doesn't work.

The virtual Slot-1 and Slot-2 options (Pal Park and Poké Transfer) only work
for games on the console's own SD card, so they only appear on the two custom
firmware setups.

## 2. Set up TWiLight Menu++ correctly

### Install from the release folder

Each setup folder already contains a complete TWiLight Menu++ 27.25.1
installation with the SD Transporter files applied on top. You don't need to
download TWiLight separately.

Close the console software before replacing files. Back up your saves, walkers
and configuration first. Then open the `Copy to ...` folder for your setup and
copy its **contents** to the root of the card it names. Merge folders and
replace files when asked. Don't copy the `Copy to ...` folder itself onto the
card.

Copying over an existing TWiLight installation is fine. Your settings, game
list and saves are kept.

After copying, these paths should exist at the card root:

```text
/_nds/nds-bootstrap-nightly.nds
/_nds/nightly-bootstrap.ver
/_nds/TWiLightMenu/akmenu.srldr
/_nds/TWiLightMenu/dsimenu.srldr
/_nds/TWiLightMenu/r4menu.srldr
/_nds/TWiLightMenu/settings.srldr
```

If they ended up under `/Copy to flashcart microSD/_nds/` or similar on the
card, move the contents up to the root.

| Theme in use | Patched loader |
| --- | --- |
| DSi, 3DS, Saturn or Homebrew Launcher style | `dsimenu.srldr` |
| R4 or Game Boy Color style | `r4menu.srldr` |
| Acekard/Wood style | `akmenu.srldr` |

`settings.srldr` is the stock 27.25.1 settings program with one change: it
shows the full **SD Transporter** name for the Nightly bootstrap.

Updating TWiLight with its own updater, or downloading a different Nightly
afterwards, can replace these files. If that happens, copy the release folder
over again.

If you're applying an overlay-only package to your own TWiLight install
instead, it must be TWiLight Menu++ **27.25.1**. The patched loaders are
built against that version.

### Configure the game

1. Put the HGSS ROM and its existing save on the intended card. For a first
   check, use an unmodified dump and a known-good save.
2. Open the patched TWiLight menu and browse that same storage device.
3. Highlight HeartGold/SoulSilver and press **Y**.
4. Set **Bootstrap:** to **Nightly**.
5. Highlight **Virtual Pokewalker: Off** and press **A** so it reads
   **Virtual Pokewalker: On**.
6. Launch HGSS normally with its default run mode.

The patched menu also routes the game through the custom Nightly bootstrap
whenever its Virtual Pokewalker option is on. A stock menu doesn't.
Where a flashcart **Game Loader** choice is offered, use **nds-bootstrap**.

For the usual save-folder layout:

```text
/roms/nds/Pokemon HeartGold.nds
/roms/nds/saves/Pokemon HeartGold.sav
/roms/nds/saves/Pokemon HeartGold.walker
```

The walker is worked out from the **actual save path**, so a different
save-folder setting can put it somewhere else. Check which save HGSS really
loaded. Don't switch save slots, trainer saves or save locations while a
stroll is active.

### Install a companion

- **3DS:** run `3ds/pokewalker3ds/pokewalker3ds.3dsx` from the Homebrew
  Launcher. It can count real steps with the 3DS pedometer. (A CIA isn't
  included in v1.6.2.)
- **DS/DSi/3DS:** run `roms/nds/Pokewalker-NDS.nds` from TWiLight, with
  working SD/DLDI access.
- **Android/iPhone:** install the matching phone build and use console Wi-Fi
  sync to receive a Pokémon. A backup export isn't a normal active profile.

Keep the console and phone builds on the same version. Don't uninstall a
phone app holding an active Pokémon to get around an update or signing error.
Return it, or preserve its recovery data, first.

### Real HGSS cartridges (DSi/3DS custom firmware)

`roms/nds/Virtual-Pokewalker-Cartridge.nds` runs a real HeartGold/SoulSilver
cartridge with the virtual walker. It needs a DSi or 3DS in DSi mode with
access to the console SD card: either custom firmware, or a flashcart such as
DSpico that can start programs that way.

1. Back up the cartridge save first if you can.
2. Start the launcher, insert the cartridge when asked, and press **A**.
3. Check the trainer and partner it shows, then press **A** to launch or
   **B** to cancel.
4. Keep the console SD inserted for the whole session.

The cartridge's walker is saved on the console SD as
`roms/nds/saves/Cartridge-<game code>-<header CRC>.walker`. That name is per
game edition, not per physical cartridge, so two cartridges of the same
edition share one walker file. Check the trainer shown before launching.

## 3. Complete the first stroll

1. In HGSS, open its normal Pokéwalker menu and choose the send or connection
   option you want.
2. On the actual connection/search screen, press **SELECT** once to switch
   on the virtual walker, like the button on a real Pokéwalker. A quick
   press is enough. **SELECT on its own.** See Section 4 before pressing any
   other button with it.
3. Wait for the exchange, the transfer animation and the game's own saving to
   finish.
4. Close HGSS before opening the companion. A finished animation alone doesn't
   prove that the game has finished saving.
5. Open the companion and pick the matching `.walker`. Check the trainer ID
   and partner before earning progress or sending it to a phone.
6. Before leaving the companion, press **START — Save and exit**. Wait for
   saving and verification to finish. A save error needs attention; it is not
   a successful exit.

The console companions show each saving stage and lock their controls while
saving. The 3DS app also blocks HOME during that time. The companion can't
prevent power-off or an external reset.

To return: if the phone has the Pokémon, return it to the console first. Save
and exit the console companion, then use HGSS's **Return from a Stroll** or
**Receive a Gift** as appropriate. Press SELECT during the connection search
and wait for HGSS to finish saving. Keep the same HGSS save and walker pairing.

An empty walker (no partner) still earns steps and watts in the companion, but
Radar, Dowsing and catches need a partner sent from HGSS. From v1.6.1 a wild
Pokémon no longer joins an empty walker (see Section 7).

## 4. SELECT + LEFT: resetting the virtual walker

The virtual walker has a built-in reset, the same as taking the battery out
of a real Pokéwalker and starting over.

**How it works:** while HGSS is on its connection/search screen, **hold
SELECT and LEFT together for about two seconds**. The virtual walker is then
wiped back to a brand-new, unregistered walker, the same as deleting the
`.walker` file. That includes the trainer registration, the partner, caught
Pokémon, items, watts and step history. From v1.6.2 a quick or accidental
press of both buttons does nothing, and keeping them held after the wipe
doesn't wipe again. The wiped walker is written to the `.walker` file just
like any other change.

**When to use it:**

- The walker belongs to a different trainer or save, and HGSS refuses it.
- You've deliberately decided to start over with a fresh walker, for example
  after recovering your Pokémon some other way.

**When not to use it:**

- As a general "try this" step when the game won't connect. If SELECT alone
  doesn't connect, work through Section 6 instead.
- While a Pokémon is on a stroll that you want to keep. The partner is lost
  from the walker, and HGSS won't get it back.

The wipe only listens while HGSS is searching and the walker isn't linked yet,
so pressing LEFT during normal gameplay is safe, and it can't happen once a
connection has started.

After a wipe, HGSS treats the walker as new and will offer to register it
again. HGSS also has its own Pokéwalker reset options, separate from this one.

**If you pressed it by accident while a Pokémon was out on a stroll:** close
the game and start it again from TWiLight. When the game launches, SD
Transporter sees that your save has a Pokémon out but the walker is empty, and
puts the walker back automatically (Section 8, "Automatic repair").

**If nothing was out, or the automatic repair didn't apply:** stop. Don't
connect again or start a new stroll. Before each launch, SD Transporter saves a
copy of the walker as it was:

```text
roms/nds/saves/transfers/backups/<game>.walker.prelaunch-XXXXXXXX.bak
```

Open the companion, go to **Recovery** (Section 8), choose the most recent
`prelaunch` snapshot from before the wipe, and restore it. Then reopen the
walker from the file list and check the trainer and partner before playing.

## 5. The Virtual Pokewalker option is missing

Check these in order:

1. Make sure the selected game is HeartGold or SoulSilver. The option isn't
   offered for Diamond, Pearl, Platinum or Gen V.
2. Check that the loader for the theme you're using was replaced with the
   patched file. Replacing `dsimenu.srldr` doesn't update the R4 or Acekard
   theme.
3. Check which TWiLight installation actually started. A console SD and a
   flashcart can each have their own `_nds/TWiLightMenu` folder.
4. On a DSi/3DS using a flashcart in DSi mode, the option is only offered in
   B4DS mode. Try the console-SD installation, or a DS-mode flashcart setup.
5. If the option vanished after an updater ran, copy the release folder over
   again.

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

Renaming or moving the ROM changes that key. Turn the option on again
through Y after a deliberate move. Editing the INI alone doesn't install a
missing patch or get around an unsupported storage setup.

## 6. The option is on, but HGSS keeps searching

1. Press SELECT **after reaching the game's connection screen**. Each
   connection needs its own press. The walker stays quiet for a moment
   after each transfer so the game can finish saving, so wait a second or
   two before connecting again.
2. Check that `nds-bootstrap-nightly.nds` is the SD Transporter build. An
   upstream Nightly with the same filename doesn't contain the walker.
3. Launch the game from the patched TWiLight menu through nds-bootstrap. Check
   the Game Loader setting if you started it from a flashcart kernel or
   forwarder.
4. Keep the game, its save and its walker on the same storage device. The
   launcher refuses to connect the walker when the game and save are on
   different devices.
5. Check for a phone lease. A walker checked out to a phone is deliberately
   unavailable to HGSS until it's returned or explicitly recovered.
6. Check `/_nds/nds-bootstrap/pokewalker-error.txt` if it exists. It says why
   the walker wasn't connected: a bad file size, phone lock, missing payload
   or another preparation problem.
7. For a ROM hack, compare with an unmodified HGSS dump. Changed IR routines
   can stop the patch from finding them; not every hack will work.

### "This Pokéwalker has not been registered"

The walker has lost its pairing with your game. The usual cause is a pairing
that got cut off part way: when HGSS registers a walker, it first resets it
(which clears the old registration) and then writes your trainer details. If
the connection drops in between, the walker is left unregistered.

From v1.6.2, close the game and start it again from TWiLight. If your save has
no Pokémon out and an earlier copy of this walker was registered to the same
trainer, the automatic repair (Section 8) puts that registered walker back,
with its steps and watts. Then connect as normal.

If the message comes back after a restart, there was no registered copy to
restore (for example a brand-new walker, or one you wiped on purpose with
SELECT + LEFT). Pair it again from HGSS's Pokéwalker menu, and don't press
anything or move the console until the game says it's finished.

### "There is already a Pokémon on the Pokéwalker"

HGSS keeps its own note in the save of which Pokémon is out on a stroll. This
message means the walker has a Pokémon that the save doesn't think was sent,
usually because a send got onto the walker but the game didn't finish saving.
Your Pokémon is still in your party or PC.

Before v1.6.1 the usual cause was holding SELECT down through a transfer:
the walker started announcing itself again the instant the transfer ended,
while HGSS was still closing the connection, and the game gave up without
saving. Just press SELECT; don't hold it. From v1.6.1 holding it is safe
too: the walker ignores SELECT until it's released and pressed again, and
stays quiet for a moment after every transfer.

Close the game and start it again from TWiLight. The automatic repair
(Section 8) sees the leftover copy on the walker and removes it, and you can
send a Pokémon again. If you'd walked that leftover copy in a companion app,
that progress can't be brought into the game, because the game never sent it.

An active `.walker` is exactly **65,536 bytes**. A blank file created before
first registration isn't the same as a registered walker with a Pokémon in
it. Never cut down or pad an existing file to force it to load.

### Real-cartridge launcher messages

| Message | What it means |
| --- | --- |
| **Real HGSS cartridge and DSi mode are required.** | The launcher wasn't started in DSi mode, or the inserted card isn't HGSS. |
| **Pokemon is checked out to a phone…** | Return the Pokémon from the phone first. |
| **Missing active walker. Recover it in the companion before launching.** | `.bak`/`.tmp` files exist without the active `.walker`. Recover first (Section 8). |
| **Invalid walker. Use companion Recovery.** | The walker file is damaged or the wrong size. |
| **Cannot verify the SD sector map.** | Fixed in v1.6.1; this appeared on every launch in earlier builds. If you still see it with v1.6.1, the console SD must be FAT32. |
| **Cannot verify the SD card identity.** | The console SD couldn't be identified. Reinsert the card and try again. |

## 7. White screens, missing Nightly version, pauses and odd Pokémon

### TWiLight goes white before the ROM browser

This is a menu or startup problem, before the walker is running. Make sure
the whole TWiLight installation from your release folder is present, then
recheck the patched theme files and the device being used. Restore a
known-good copy of the menu to narrow it down. Don't delete saves or walkers.

### Nightly says "No version available"

Check both files at the card root:

```text
/_nds/nds-bootstrap-nightly.nds
/_nds/nightly-bootstrap.ver
```

The version display reads a separate marker file. A missing marker alone
doesn't prove the bootstrap is missing, and a displayed version doesn't prove
the bootstrap matches it. Copy both again from the same release. The
bootstrap doesn't need to appear in the normal ROM browser to work.

### HGSS goes white/black after launch

Note whether Release boots while the custom Nightly doesn't. Check the actual
Nightly path, game-loader choice, per-game overrides and installed release
version. A working stock Release is useful evidence, but doesn't show that the
walker patch is active.

### The transfer animation briefly pauses

SD reads and verified writes can cause a pause. Let communication and saving
finish rather than resetting straight away. The walker saves its changes as
soon as the connection ends, while HGSS is saving the game, so a short pause
around then is normal.

A freeze that doesn't clear still needs looking into. Write down the screen,
whether music or animation keeps going, whether it happened before or after
SELECT, and whether the game confirmed completion.

If you're investigating the card, copy the whole card to a PC before any
filesystem checks or formatting. Formatting isn't a first troubleshooting step,
and it doesn't bring back missing Pokémon data.

### A caught Pokémon is illegal, or shows PP on an empty move slot

Both were fixed in v1.6.1:

- **Empty move slot with PP.** HGSS creates walker Pokémon with their normal
  level-up moves, then swaps in the walker's moves without fixing the PP of
  slots left empty. Real Pokéwalkers do this too. v1.6.1 corrects it in the
  game while the walker is connected, so empty slots now get 0 PP.
- **Illegal Pokémon.** Before v1.6.1, an empty walker could have a wild
  Pokémon "join" it in the companion. HGSS treats a joined partner as an
  event Pokémon and builds it from walker data the companion never had, so it
  came back illegal. That feature has been removed.

A partner that joined under an older version is still on the walker and will
still come back illegal. If you'd rather avoid that, restore a recovery
snapshot from before the join (Section 8), or return it and release it.

## 8. A Pokémon disappeared, or the companion is empty

**Stop new transfers and preserve the current files first.**

1. Don't start another stroll, force-unlock the companion, restore a backup
   walker profile, or recover the walker from a device that holds the only
   remaining copy.
2. If the app still shows the Pokémon in memory, keep it open. Retry its save,
   or use its recovery/export controls, before closing it.
3. Copy the affected save folder and its `transfers/backups` folder to a PC.
   Keep every neighbouring file that exists, including:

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

4. Check that you reopened the same trainer save, storage device and walker
   path. A different folder or save can look like missing progress.
5. If `.walker` is missing but `.tmp`/`.bak` files remain, **don't launch HGSS
   again until you've preserved or recovered them**. The launcher can create a
   blank file when the active file is missing, which hides the original state.
6. Check whether SELECT + LEFT was pressed on the search screen (Section 4).
   That empties the walker on purpose.
7. Use the recovery controls below. Don't just rename backups into active
   files or delete ownership records to get past a lock.

**What changed in v1.6.1:** builds from v1.5.1 had a timing problem on
DSi/3DS. The walker waited until all its changes were saved to the SD card
before telling HGSS the connection was complete. On a slower card that could
take longer than HGSS is willing to wait, so the game gave up on a return
after the Pokémon had already left the walker. The Pokémon ended up in
neither place, and the game then said "a Pokémon is already on the
Pokéwalker" because its own save still thought it was out on a stroll.
v1.6.1 replies to the game straight away and saves right after. If you lost
a Pokémon this way on an older build, the `prelaunch` snapshot from before
that session still has it.

### Automatic repair at launch

From v1.6.1, every time HGSS is launched with the virtual Pokéwalker, SD
Transporter first compares the walker with your save:

| Your save says | The walker has | What it does |
| --- | --- | --- |
| a Pokémon is out | that Pokémon | nothing to fix; keeps a "last good" copy |
| nothing is out | nothing | nothing to fix; keeps a "last good" copy |
| nothing is out | a Pokémon | removes the leftover copy (the game already has that Pokémon) |
| a Pokémon is out | nothing, or a wiped walker | puts the walker back from the "last good" copy, or the newest matching pre-launch backup |
| nothing is out | lost its registration (v1.6.2) | puts back the last copy registered to you, from the "last good" copy or a pre-launch backup, with any leftover stroll ended. A walker you wiped on purpose, or a `.walker` file you deleted, is left as new. |

The "last good" copy is `Game.walker.lastgood`, next to the walker. Only the
launcher uses it; the companion apps don't show it. Leave it there.

It only acts when the walker and save belong to the same trainer (Trainer ID
and Secret ID), never touches a walker that's out on a phone, and leaves
partners that joined an empty walker under older versions alone. The walker
as it was before any repair is always in `transfers/backups` as a pre-launch
snapshot. When it does repair something, it writes
`/_nds/nds-bootstrap/pokewalker-repair.txt` saying what it did.

This covers ROMs. The real-cartridge launcher can't read the cartridge's save
before launch, so it doesn't repair automatically.

### Recover a missing active file

On the NDS/3DS companion:

1. Rescan `/roms`, then press **SELECT** in the walker file list to open
   Recovery.
2. Use **Y** to pick the affected walker/history where available.
3. Press **SELECT** in Recovery to look at interrupted-save candidates.
   START also opens this flow when there are no normal history snapshots.
4. Use **L/R** to look through candidates and their trainer/pack details.
5. Press **A** to restore the candidate you chose, then reopen it from the
   normal file list.

The candidate types are `.tmp`, `.replace-old`, `.bak` and `.bak.tmp`. A
`.tmp` may be newer than a `.bak`, but the suffix alone doesn't prove it's
the right one. Missing-file recovery won't overwrite an existing active file
and doesn't get around a phone lease. Keep all candidates until you've
confirmed the result. If a blank active file has already been recreated, keep
that too and use the history restore below; missing-file recovery won't
overwrite it.

### Restore an older history snapshot

- From companion **Settings**, press **X** for Recovery copies.
- From the file list, **SELECT** finds histories even when active files are
  missing.
- On a locked-walker screen, **R** opens Backups.
- In Recovery, use **Y** to change walker and **L/R** to change snapshot.
- **START** opens the restore confirmation for the selected history; check it
  and confirm with **A**. Inside this browser START restores. It doesn't do
  the usual "Save and exit".

Restoring history is a rollback, not a merge with the HGSS save or the phone.
It can cancel an outstanding phone session. Restoring a snapshot from before a
successful game return can also bring back a Pokémon that was already
returned, so only use recovery to fix an actual loss or interrupted operation.

History keeps up to **10 recovery snapshots per walker**, not ten in total.
Active data and handoff safety records don't count towards that limit.

## 9. "Save failed" or unsaved progress

Keep the companion open and use its retry option. Don't assume the Pokémon on
screen has reached the card.

Check free space, write protection, and the exact save stage and error. Close
any other tools that might be changing the same file. If the app says the
file changed outside the app, keep both the files on the card and any export
still in memory before deciding which to recover.

| Save stage | What it means |
| --- | --- |
| **File changed outside this app** | Something else wrote the walker while the companion had it open. |
| **Partner preservation check** | The save would have removed or replaced the strolling partner. It was refused, and nothing was written. |
| **Walker data check** | New in v1.6.1. The walker's mirrored records or a Pokémon in it are malformed. Saving was refused so HGSS never receives broken data. A damaged copy of a mirrored record is repaired automatically; this error means both copies were bad, or a Pokémon is invalid. Preserve the files and use Recovery. |
| **Writing / Reading / Replacing …** | A card read or write failed. Check the card and retry. |

**Save and exit** only closes after the final file has been verified. Known
save errors keep the app open. Use it rather than cutting power or using an
external reset. A backup in the folder is useful for recovery, but doesn't by
itself prove that the newest save worked.

If caught Pokémon or items disappear after restarting, include whether the
active `.walker` existed, whether only `.tmp`/`.bak` were left, how you exited
and any save error. Catching more rewards can overwrite useful older recovery
copies.

## 10. Phone handoff or Wi-Fi problems

### Normal handoff

1. Connect both devices to the same local network.
2. On the console companion, open the walker and go to **Settings → Phone
   sync**.
3. Leave that screen open. Enter its IP address on the phone; the default
   port is **30820**. No pairing code is needed.
4. Choose **Receive Pokemon from console**, or **Return Pokemon** to bring it
   back.
5. Wait for confirmation, and check which device has the active Pokémon.

After a successful handoff, the sending device no longer has the active
Pokémon. Recovery snapshots stay available only through Recovery. Don't keep
using two copies just because both screens briefly showed old information.
If the console is on its locked-walker screen, back out to the file list
before exiting. Don't force-unlock just to close the companion.

From v1.6.1 the console checks a returning walker with the same data check the
companions use before saving. A return containing malformed data is refused,
and the phone keeps its copy.

For a connection reset or timeout, check the IP address, the console's Phone
sync screen, the app versions, phone permissions, and guest-network/client
isolation. A router's 2.4 and 5 GHz bands can talk to each other if the router
bridges them; matching the band alone doesn't fix client isolation. No
internet port forwarding is needed for a same-network handoff.

Don't open Wi-Fi setup/scan while returning a Pokémon. Set up the network
first, leave the scan screen, then open Phone sync. On Android, scroll down to
Console Wi-Fi sync if it's below the profile's controls.

### DS Lite Wi-Fi

The NDS companion's manual Wi-Fi setup screen is only enabled for DS Lite. It
supports open and WEP networks, not WPA-only ones. Hidden SSIDs can be typed
in; SSID case and WEP key format matter. Set this up before checking a walker
out to a phone.

The NDS build and the native 3DS build use different network stacks. Running
the NDS app on a newer console doesn't give it the 3DS app's Wi-Fi abilities.
If the manual DS Lite screen is missing on a DSi/3DS, that doesn't mean a file
is missing.

### Locked, duplicated or unconfirmed copies

- Retry the same pending transfer first. An unconfirmed return keeps the
  phone copy frozen until the console confirms it's stored.
- If both devices seem usable, stop and preserve both. Don't keep sending each
  one over the other.
- If the phone really can't be recovered, use the console's
  **Recover/Force unlock** flow. This restores the snapshot taken at checkout
  and cancels the old phone session. It can't merge later progress made only
  on the phone.
- If the console's active files were deliberately deleted, use the
  companion's file-list **Y → matching HGSS destination** return/recovery
  flow. It still needs the right destination game under `/roms`. Don't create
  a new stroll or active file over a phone-owned Pokémon just to make sync
  work.

## 11. Steps or watts don't look right

- The default timer rate is **one step every ten seconds**. Every twenty
  credited steps normally earns one watt; a part-finished group can make the
  first watt come sooner.
- NDS/DSi time-based walking needs the companion to stay open. Sleep is
  counted when the open app wakes up; time after exiting isn't.
- On the native 3DS app, check the pedometer and timer settings separately.
  Turning off the timer doesn't necessarily turn off the pedometer.
- On phones, check the selected profile's step source and motion permissions.
  Time-based walking is off by default. Background behaviour differs by
  platform.
- Radar and Dowsing spend watts, and some walking events give extra rewards,
  so a quick watts-versus-steps comparison won't always match the twenty-step
  rule.
- Check current-stroll versus lifetime totals. A normal return to HGSS resets
  stroll progress; lifetime history shouldn't disappear.
- An empty walker earns steps and watts, but no Pokémon will join it in
  v1.6.1. That's intended.

If it still looks wrong, note the exact app and build, step source, timer
rate, starting and ending step and watt counts, sleep/exit behaviour, and any
activities or reward events.

## 12. Information to include in a support report

Please include:

- Console model, flashcart model if any, which release folder you used and
  how you started TWiLight.
- HGSS ROM language and revision, if known, or the cartridge's game code if
  using the real-cartridge launcher.
- The SD Transporter version and companion type: NDS, 3DS (3DSX), Android or
  iPhone.
- Active TWiLight theme, selected storage, loader choice and Nightly setting.
- The exact steps, screen and message: send, companion save, phone
  receive/return, Receive a Gift or Return from a Stroll. Include how you
  exited, and whether SELECT + LEFT was pressed.
- Whether the partner, caught Pokémon, items or everything is missing, and
  whether either app still has a copy open.
- The preserved files and recovery folders, copied before any new transfers or
  resets.

Useful logs, **if present**, on the relevant card:

| File | Purpose |
| --- | --- |
| `/_nds/nds-bootstrap/pokewalker-error.txt` | Why the walker wasn't connected |
| `/_nds/nds-bootstrap/pokewalker-repair.txt` | What the automatic repair changed, if anything |
| `/NDSBTSRP.LOG` | Bootstrap log, when logging is turned on |
| `/data/pokewalker/save-error.log` | NDS companion save errors |
| `/data/pokewalker/sync-error.log` | NDS companion sync errors |
| `/3ds/pokewalker3ds/save-error.log` | 3DS companion save errors |
| `/3ds/pokewalker3ds/sync-error.log` | 3DS companion sync errors |

v1.6.1 no longer writes `pokewalker-status.txt` or forces bootstrap logging on
DS flashcarts; those were development diagnostics. To get `/NDSBTSRP.LOG`,
turn on logging in TWiLight's nds-bootstrap settings.

Some logs are only written in certain modes or after an error, so a missing
log doesn't prove the patch never loaded. Don't include Wi-Fi passwords,
signing keys or complete game ROMs in a public report.

## References

Project behaviour and recovery controls were checked against the v1.6.2 source
on 6 November 2026. Patch restrictions and features in this guide belong to SD
Transporter, not stock TWiLight Menu++.

[SD Transporter project](https://github.com/Shinygati/SD-Transporter) ·
[TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu) ·
[nds-bootstrap](https://github.com/DS-Homebrew/nds-bootstrap)