# Dirge of Cerberus HD texture pack (merged)

HD replacement textures for *Dirge of Cerberus: Final Fantasy VII* (PS2, USA, SLUS-21419).

You can use this pack in two ways:

- **[The native PC port](https://github.com/AbsoluteXYZero/dirge-of-cerberus-pc-port).** Its launcher downloads and installs this pack for you, so you do not need to download anything from this page yourself.
- **The PCSX2 emulator.** See [Use it in PCSX2](#use-it-in-pcsx2) below.

## Where it came from

This pack is a merge of three Dirge of Cerberus HD texture packs that were shared online over the years. From each pack, it takes the best version of each texture. It also contains a small number of menu and HUD textures that were redone for the PC port (the title copyright text, the Pause plate, the "Select Difficulty" header, and the weapon slot numbers).

## Credits

The original authors of the three packs are not known. If you made one of them and want credit, [open an issue](../../issues) on this repository. You will be credited here and in the launcher.

## Download

The pack is in this repository's [releases](../../releases), as independent zip parts. Each part extracts by itself into the same folder tree (`SLUS-21419/replacements/...`), so you can extract all parts into one folder.

`manifest.json` in each release lists every part with its size and SHA-256. The launcher uses it to check each download.

To install the pack in the native port by hand:

1. Download all `doc-hd-textures-*-part*.zip` files from the newest release.
2. Extract all of them into the same folder.
3. In the launcher, on the Play page, choose that folder as the texture pack folder.

## Use it in PCSX2

1. Download all `doc-hd-textures-*-part*.zip` files from the newest release.
2. Extract all of them into PCSX2's `textures` folder. The result must be `textures/SLUS-21419/replacements/...`.
3. In PCSX2, open Settings > Graphics > Texture Replacement, and turn on "Load Textures".
