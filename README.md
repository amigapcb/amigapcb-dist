# AMIGA PCB Explorer

An interactive viewer for Commodore Amiga mainboards that runs offline in your browser.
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

| Model | Revision | Date | File |
|---|---|---|---|
| Amiga 500+ | Rev. 8A (“Rock Lobster”) | 6/1991 | `a500_rev-8a.html` |
| Amiga 1200 | Rev. 1D.1 (“Channel Z”) | 10/1992 | `a1200_rev-1d1.html` |
| Amiga 1200 | Rev. 2B (“Channel Z”) | 5/1993 | `a1200_rev-2b.html` |
| Amiga 4000 | Rev. B | 9/1992 | `a4000_rev-b.html` |
| Amiga 4000 (CR) | Rev. D | 12/1993 | `a4000_rev-d.html` |
| Amiga 4000T | Rev. 4 | 1/1994 | `a4000t_rev-4.html` |
| Amiga CD32 | Rev. 3 (“Spellbound”) | 5/1993 | `cd32_rev-3.html` |
| Amiga CD32 | Rev. 4.1 (“Spellbound”) | 9/1993 | `cd32_rev-4.html` |

## Features

- All layers of the top and bottom side, in one view or two side by side, each with its own side, layers, zoom and rotation
- Parts drawn as they look on the real board, transparent or opaque
- Click a pin to highlight its net across all layers
- Pinouts with signal and net names
- Search for parts, signals and part numbers
- Assembly variants, such as PAL/NTSC, where a board has them
- Grid, rulers and snapshots as PNG

## Accuracy

The information was compiled with care but may be incomplete or wrong. This applies in particular to
the assembly variants, which have not been fully verified yet. On the Amiga 4000T, the part placement had to be
reconstructed from incomplete data; positions, pin assignments and values may contain errors there. Always check against your own board
before repairing or modifying it.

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
