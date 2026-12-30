# RetroStoneOS game store

The catalog behind **Settings > Game store** on RetroStoneOS for the RetroStone2: native ports of N64 games
for the console (ARM, OpenGL ES 2 on the Mali-400). Most are PC ports, built from their public source code with
RetroStone2 patches; Rush 2 and Wave Race 64 are made on the console itself, from your ROM.

**No game is in this repository.** The packages hold only the port programs, their own files and the tools that
turn **your own ROM** into the game's data, on the console, when you install. The store finds the ROM in
`roms/n64` (or on a USB drive) by its checksum and never sends it anywhere.

| Game | Port | Package | Your ROM | Install time on the console |
|---|---|---|---|---|
| Ocarina of Time | Ship of Harkinian 9.3.1 | `oot-9.3.1-rs2` | US 1.2 | about 4 min |
| Majora's Mask | 2 Ship 2 Harkinian 5.0.1 | `mm-5.0.1-rs2` | US | about 7 min |
| Star Fox 64 | Starship | `sf64-1-rs2` | US 1.0 or 1.1 | about 15 min |
| Mario Kart 64 | SpaghettiKart | `mk64-1-rs2` | US | about 4 min |
| Super Smash Bros. | BattleShip | `smash-1-rs2` | US | under 1 min |
| Perfect Dark | perfect_dark | `pd-1-rs4` | US 1.1 | under 1 min |
| GoldenEye 007 | Project Midas 1.0.2b | `ge-1.0.2b-rs2` | US | under 1 min |
| Super Mario 64 | sm64ex | `sm64-d7ca2c0-rs2` | US | about 2 min |
| Earth 64 | Earth 64 d5054cf | `e64-d5054cf-rs2` | Super Mario 64 US | under 1 min |
| Rush 2: Extreme Racing USA | made from your ROM | `rush2-1-rs1` | US | about 8 min |
| Wave Race 64 | made from your ROM | `waverace-1-rs1` | US 1.1 | about 10 min |

Perfect Dark and GoldenEye read your ROM at every start (the store copies it into the game's folder);
the others make their game data from it once, at install.

**Rush 2 and Wave Race 64** are not PC ports. Their packages hold no game code, only tools: a translator, a small
Python, a C compiler for the console and the port's own graphics, sound and controller parts, with their source. At
install the console translates the game's program from your ROM to C and compiles it, once. The result must match the
tested program to the last byte, or nothing is installed. It contains the game's own code: keep it for yourself.
Rush 2 runs at 30 pictures a second (26 to 30 with two players), Wave Race 64 at 20: both are the original's own limits.
Not tried yet: HDMI and a second real controller.

**Earth 64** (real places, 1:1, on the Super Mario 64 engine) comes with 10 x 10 km of New York: a level whose
ground is drawn from the map data, with no aerial photo in it. More cities go in `roms/native/earth64/levels`;
the select screen lists them (CITY, up/down).

## How it works

* `catalog.json` lists the games; `catalog.json.sig` is its signature. The console checks it with the store key
  built into RetroStoneOS and refuses a catalog that does not match.
* Each entry gives the package's size and SHA-256; the console checks the download before it installs anything.
* `files/` holds the packages (`.tar.zst`): `install/` is copied into `roms/native/`, and `extract/` runs once to
  make the game data from your ROM, then is deleted.
* Removing a game in the store deletes the store's files and keeps the game's saves and settings.

Made with `scripts/store/make-catalog.py` (RetroStoneOS) from the packages that
`package/make-packages.py` (RetroStone-Ports) builds.

## Licences

Each catalog entry names the port's licence as its repository gives it. Ship of Harkinian and SpaghettiKart have no
licence file in their source; the game code of the decompilations has no explicit licence. The games themselves
belong to their owners: buy them, dump your own cartridge.

Rush 2 and Wave Race 64: the port is GPL-2.0 (its sound part comes from mupen64plus-rsp-hle), with the source in the
package. The compiler in it is GCC 14.3.0 with binutils 2.43.1, GPL-3.0; source: [ftp.gnu.org/gnu](https://ftp.gnu.org/gnu/).

Earth 64's New York level: map data (c) OpenStreetMap contributors, ODbL
([openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)); buildings and land cover from Overture Maps
Foundation (ODbL; land cover from ESA WorldCover, CC-BY 4.0); elevation from Terrain Tiles (AWS Open Data; SRTM,
USGS and others).
