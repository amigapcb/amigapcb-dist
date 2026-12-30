# AMIGA PCB Explorer

An interactive viewer for Commodore Amiga mainboards and expansion cards that runs offline in your browser.
Explore copper layers, parts, pins and nets, look up pinouts and trace signals across the board.

## Getting started

1. Download the release archive (`amiga-pcb-explorer-<version>.zip`) and unpack it, or download all
   files of this repository into one folder.
2. Open `index.html` in a current browser (Chrome, Edge, Firefox or Safari).
3. Pick a board.

There is nothing to install, and no internet connection is needed. Each board is a single,
self-contained HTML file that also works on its own. No data is transmitted; settings are stored
locally by your browser.

The interface is available in English and German. See the user guide in [English](help.html) or
[German](hilfe.html); download the files and open them in your browser.

## Boards

40 boards, from production boards to pre-production boards and prototypes that never went on sale.

### Mainboards and modules

| Model | Revision | Date | Status | File |
|---|---|---|---|---|
| Amiga 500 | Rev. 6A (“Rock Lobster”) | 9/1988 | Production | `a500_rev-6a.html` |
| Amiga 500+ | Rev. 8A (“Rock Lobster”) | 6/1991 | Production | `a500_rev-8a.html` |
| Amiga 600 | Rev. 1.5 (“June Bug”) | 2/1992 | Production | `a600_rev-1.5.html` |
| Amiga 600 | Rev. 2D (“June Bug”) | 9/1992 | Production | `a600_rev-2d.html` |
| Amiga 1200 | Rev. 1D.1 (“Channel Z”) | 10/1992 | Production | `a1200_rev-1d1.html` |
| Amiga 1200 | Rev. 2B (“Channel Z”) | 5/1993 | Production | `a1200_rev-2b.html` |
| Amiga 2000 (B2000-CR) | Rev. 6 | 8/1988 | Production | `a2000_rev-6.html` |
| Amiga 3000 | Rev. 6.1 | 2/1990 | Production | `a3000_rev-6.1.html` |
| Amiga 3000 | Rev. 9 | 1990 | Production | `a3000_rev-9.html` |
| A3000 Daughterboard | Rev. 7 | 5/1990 | Production | `a3000db_rev-7.html` |
| A3000 Daughterboard | Rev. 8 | 1/1991 | Unreleased | `a3000db_rev-8.html` |
| Amiga 3000T | Rev. 6 | 1/1991 | Pre-production | `a3000t_rev-6.html` |
| Amiga 3000T | Rev. 6.1 | 1/1991 | Production | `a3000t_rev-6.1.html` |
| Amiga 4000 | Rev. 2 | 8/1992 | Pre-production | `a4000_rev-2.html` |
| Amiga 4000 | Rev. B | 9/1992 | Production | `a4000_rev-b.html` |
| Amiga 4000 (CR) | Rev. D | 12/1993 | Production | `a4000_rev-d.html` |
| Amiga 4000 Daughterboard | Rev. B | 9/1992 | Production | `a4000db_rev-b.html` |
| Amiga 4000T | Rev. 4 | 1/1994 | Production | `a4000t_rev-4.html` |
| Amiga 4000T AV Module | Rev. 4 | 1/1994 | Production | `a4000tav_rev-4.html` |
| Amiga 4000T Disk Module | Rev. 1 | 1/1994 | Production | `a4000tdisk_rev-1.html` |
| Amiga 4000T Ports Module | Rev. 1 | 1/1994 | Production | `a4000tports_rev-1.html` |
| Amiga CD32 | Rev. 3 (“Spellbound”) | 5/1993 | Production | `cd32_rev-3.html` |
| Amiga CD32 | Rev. 4.1 (“Spellbound”) | 9/1993 | Production | `cd32_rev-4.html` |
| Amiga CD32 FMV Module | Rev. 4 | 1/1994 | Production | `fmv_rev-4.html` |

### Prototypes

| Model | Revision | Date | File |
|---|---|---|---|
| Amiga 600 (A300) | Rev. 1.0 (“June Bug”) | 9/1991 | `a300_rev-1.0.html` |
| A1000+ Jr. | Rev. 0 | 2/1992 | `a1000plus_rev-1.html` |
| Amiga 3000T (A3500) | Rev. 2 | 5/1990 | `a3500_rev-2.html` |
| Nyx | Rev. 1 | 10/1992 | `nyx_rev-1.html` |

### Expansion cards

| Model | Revision | Date | Status | File |
|---|---|---|---|---|
| A500 SCSI Adapter | Rev. 3 | 4/1987 | Pre-production | `a500scsi_rev-3.html` |
| A2052 2 MB RAM | Rev. 1 | 8/1986 | Pre-production | `a2052_rev-1.html` |
| A2058 8 MB RAM | Rev. 3 | 12/1987 | Pre-production | `a2058_rev-3.html` |
| A2065 Ethernet Card | Rev. 3 | 12/1989 | Production | `a2065_rev-3.html` |
| A2088T Bridgeboard | Rev. 5.0 | 2/1991 | Unreleased | `a2088t_rev-5.html` |
| A2090 Autoboot Board | Rev. 3 | 2/1989 | Unreleased | `a2090autoboot_rev-3.html` |
| A2232 Multiport Serial Card | Rev. 5 | 6/1989 | Pre-production | `a2232_rev-5.html` |
| A2232 Multiport Serial Card | Rev. 6 | 1/1990 | Production | `a2232_rev-6.html` |
| A2320 Display Enhancer | Rev. 2D/04 | 10/1990 | Production | `a2320_rev-2d04.html` |
| A2386SX Bridgeboard | Rev. 1 | 1991 | Production | `a2386_rev-1.html` |
| A3640 CPU Card | Rev. 4 | 4/1993 | Unreleased | `a3640_rev-4.html` |
| Vanilla Wafer | Rev. 3 | 1991 | Commodore internal | `vanillawafer_rev-3.html` |

## Features

- All layers of the top and bottom side, in one view or two side by side, each with its own side, layers, zoom and rotation
- Parts drawn as they look on the real board, transparent or opaque
- Click a pin to highlight its net across all layers
- Pinouts with signal and net names
- Search for parts, signals and part numbers
- Assembly variants, such as PAL/NTSC, where a board has them
- Board status (production, pre-production, prototype, unreleased or Commodore internal) next to the board name
- Grid, rulers and snapshots as PNG

## Accuracy

The information was compiled with care but may be incomplete or wrong. This applies in particular to
the assembly variants, which have not been fully verified yet. On the Amiga 4000T, the part placement had to be
reconstructed from incomplete data; positions, pin assignments and values may contain errors there. Many boards
were reconstructed from the original layout data; part types and values were added from design data and photos
where available and may differ from the boards actually built. Pre-production boards and prototypes may also
differ from the boards you know. Always check against your own board before repairing or modifying it.

Corrections are welcome at [amigapcb@amigapcb.org](mailto:amigapcb@amigapcb.org). Please name the board,
its revision and the part, and add a photo or another source if you can.

## Credits and sources

This project is based on the original [amigapcb.org](https://www.amigapcb.org) project by the same
author. Part data and netlists were checked for plausibility and correctness against available
documentation as far as possible. The following sources were used for this:

- [amiga.resource.cx](https://amiga.resource.cx) – board photos
- [amigawiki.de](https://amigawiki.de) – parts lists and schematics

The photos, parts lists and schematics themselves are not part of this package.

## Made with AI

This package was created with the help of artificial intelligence (AI).

## License

The project's own contributions (viewer, part drawings, user guides and the preparation of the part
data) are licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): you may share and adapt them for
non-commercial purposes if you give credit and use the same license. See [LICENSE](LICENSE).

The license does not cover the board designs themselves, they originate from historical manufacturing
data that is more than 30 years old. The project claims no rights in these designs and cannot grant
any. If you hold rights in this material and have concerns, please contact
[amigapcb@amigapcb.org](mailto:amigapcb@amigapcb.org).

This is an unofficial project, not affiliated with or endorsed by any rights holder. Amiga and
Commodore are trademarks of their respective owners.
