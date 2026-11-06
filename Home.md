# SD Transporter

SD Transporter lets you do the things that used to need a second cartridge or
a real Pokéwalker, using ROMs and saves on your SD card. It's a modified
version of TWiLight Menu++ and nds-bootstrap.

- **Virtual Pokéwalker** for HeartGold and SoulSilver. Send a Pokémon on a
  stroll, walk with it on your DS, DSi, 3DS or Android phone, catch Pokémon
  and find items, then bring everything back into the game. Works with real
  HGSS cartridges too, on DSi and 3DS.
- **Pal Park without a GBA cartridge.** Pick a GBA game from your SD card and
  Diamond, Pearl, Platinum, HeartGold or SoulSilver sees it in the GBA slot.
- **Poké Transfer without a DS cartridge.** Move Pokémon from your Gen 4 save
  up to Black, White, Black 2 or White 2.

The current version is **v1.6.2**.

---

## Getting started

1. **Download** the latest release from the
   [Releases page](https://github.com/Shinygati/SD-Transporter/releases).
   You want `SD-Transporter-v1.6.2.zip`.
2. **Unzip it** and open `START HERE.txt`. It helps you work out which setup
   you have:

   | You have | Use this folder |
   | --- | --- |
   | A DS or DS Lite with a flashcart | `DS or DS Lite - flashcart` |
   | A DSi with a flashcart | `DSi - flashcart` |
   | A 3DS or 2DS with a flashcart | `3DS - flashcart` |
   | A DSi with Unlaunch or hiyaCFW | `DSi - custom firmware` |
   | A 3DS or 2DS with Luma3DS | `3DS - custom firmware` |

3. **Back up your SD card** before copying anything.
4. **Follow the README.txt** in your folder. TWiLight Menu++ is already
   included, so you don't need to download anything else.
5. **Turn on the Pokéwalker for your game:** in TWiLight, highlight HeartGold
   or SoulSilver, press **Y**, set **Bootstrap:** to **Nightly**, and turn
   **Virtual Pokewalker** on.
6. **Connect in the game:** use HGSS's normal Pokéwalker menu, and press
   **SELECT** once when it's searching for the walker, like the button on a
   real Pokéwalker. Don't hold it down.

> **Don't hold SELECT and LEFT together on the search screen.** Holding both
> for about two seconds resets the virtual walker to a brand-new one. If it
> happens by accident, see
> [Troubleshooting](https://github.com/Shinygati/SD-Transporter/wiki/Troubleshooting-%E2%80%90-Pokewalker),
> Section 4.

---

## Guides

- **[How to use the companion apps](https://github.com/Shinygati/SD-Transporter/blob/main/howtouse.txt)**
  covers walking, Poké Radar, Dowsing, phone sync, visits and battles, and
  recovering backups.
- **[Pokéwalker troubleshooting](https://github.com/Shinygati/SD-Transporter/wiki/Troubleshooting-%E2%80%90-Pokewalker)**
  helps when the option is missing, the game won't connect, a save fails or a
  Pokémon has gone missing.
- **[README](https://github.com/Shinygati/SD-Transporter#readme)** has the full
  feature list and technical details.
- **[Building from source](https://github.com/Shinygati/SD-Transporter/blob/main/BUILDING-WINDOWS.md)**
  is for compiling it yourself on Windows.

---

## Common questions

**Do I need custom firmware?**
No. A flashcart is enough for the virtual Pokéwalker. Pal Park, Poké Transfer
and real-cartridge Pokéwalker support do need TWiLight running from the
console's own SD card, which means custom firmware on a DSi or 3DS.

**Does it work with real cartridges?**
The virtual Pokéwalker does, on a DSi or 3DS. Use
`Virtual-Pokewalker-Cartridge.nds`; the README in the custom firmware folders
explains how. Pal Park and Poké Transfer use ROMs on the SD card.

**Will this replace my TWiLight Menu++ settings or saves?**
No. Copying the release over an existing TWiLight Menu++ keeps your settings,
game list and saves. Back up anyway.

**Can I use my phone?**
Yes. The Android app can take your Pokémon out, count your real steps and
send it back to the console over Wi-Fi. There's also an iPhone version, but
it has to be built from source on a Mac.

**Are the Pokémon legal?**
Pokémon caught on the walker come from the course data the game itself sends,
the same as a real Pokéwalker. v1.6.1 fixed the two known causes of illegal
results. Pokémon that joined an empty walker under older versions are still
illegal.

**Something went wrong and my Pokémon is gone!**
Stop, and don't start a new stroll. A backup is saved automatically before
every launch. Follow Section 8 of the
[troubleshooting guide](https://github.com/Shinygati/SD-Transporter/wiki/Troubleshooting-%E2%80%90-Pokewalker)
to get it back.

---

## Getting help

If the guides don't sort it out,
[open an issue](https://github.com/Shinygati/SD-Transporter/issues). It helps a
lot if you include:

- your console, and your flashcart if you use one
- which release folder you used
- exactly what you did and what happened, including any message on screen

Section 12 of the troubleshooting guide lists everything that's useful.

---

SD Transporter is an independent homebrew project, not affiliated with
Nintendo, Game Freak or The Pokémon Company. No ROMs, saves or firmware are
included. Always keep backups of your saves and walker files.