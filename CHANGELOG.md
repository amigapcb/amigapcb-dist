# Changelog

## Release 0.4.0 (2026-12-30)

- 32 new boards, 40 in total: Amiga 500, 600, 2000, 3000, 3000T and 4000 revisions, A4000T modules, pre-production boards, prototypes
and expansion cards (Zorro II, CPU slot, video slot), reconstructed from the original layout data. This would have been impossible 
without AI support.

- Viewer 0.3.5 with many new part drawings, board status next to the board name, milled slots and gold-plated edge contacts

### Viewer and user guide 0.3.5 (was 0.2.1)

- Edge contacts drawn in several pieces on the film are shown gold-plated over their full length (A4000 daughterboard)
- Edge contacts plotted as rectangular pads are shown gold-plated as well (e.g. A2052, A2058, A2065, A3000 daughterboard)
- New package: through-hole socket for 144-pin QFP chips (Nyx board)
- The board status (production, pre-production, prototype, unreleased or Commodore internal) is shown next to the board name
- New part drawings: right-angle 50-pin SCSI-2 socket and right-angle DIP switch (A4000T disk module); right-angle socket strip with reversed numbering
- New part drawings: right-angle two-row socket header with a wide row spacing, 3.5 mm headphone jack (A4000T audio/video module)
- Milled slots are shown as slots instead of round holes
- New part drawings: upright D-sub connector, right-angle two-row shrouded header; right-angle pin headers can also point up or down
- New part drawings: 179-pin ceramic PGA (68040) and plug for the CPU slot
- CPU slot socket (A3000, A4000) drawn to the dimensions of the manufacturer data sheet
- SMD pads that the original films only show as lines can be shown as exposed pads
- RF modulators with mounting tabs in other positions (A600 Rev. 1.5, A300 Rev. 1.0) and filter cans with ground lugs further in
- Edge connector contacts on both sides are assigned to the correct side for rebuilt boards too
- New part drawings: 44-pin QFP with 1 mm pitch, 300 mil SOJ (e.g. SOJ-26/20 DRAM)
- New part drawings: right-angle BNC socket, lying crystal with the holding pin further down
- New part drawings: DO-41 diode (black plastic body), wire bridge, single-row power connector with locking wall
- New part drawing: RCA jack in a metal frame with the signal pin further back (A500 Rev. 6A)
- New part drawings: 2 × 12 power connector, RCA jack with five pads, axial electrolytic capacitor
- New part drawings: empty DIP and ZIP sockets, right-angle VGA socket (15-pin high-density D-sub), right-angle toggle switch, multi-turn trimmer, 3 × 5 power connector
- Trimmer potentiometers are named as such
- Pin headers numbered row by row, as used for ribbon cables to D-sub sockets
- Boards with blue solder mask are shown in blue
- New part drawings: zig-zag in-line package (ZIP, e.g. DRAM), piezo buzzer, axial fuse, watch crystal without holding pin
- Parts with fewer pins than their package (e.g. a delay line in a 14-pin DIP) show only the existing pins
- Value labels of capacitor networks in single in-line packages
- Internal improvements to the part drawings

### A500 SCSI Adapter Rev. 3 0.1.0 (new)

- New board, probably an early incarnation or prototype of the A590

### A1000+ Jr. Rev. 0 0.1.1 (new)

- New board, precursor to the Amiga 4000 with ECS chip set (uses same board form-factor)

### A2052 2 MB RAM Rev. 1 0.1.0 (new)

- New board, most likely a pre-production board

### A2058 8 MB RAM Rev. 3 0.1.0 (new)

- New board, most likely a pre-production board

### A2065 Ethernet Card Rev. 3 0.1.0 (new)

- New board

### A2088T Bridgeboard Rev. 5.0 0.1.0 (new)

- New board, probably never released

### A2090 Autoboot Board Rev. 3 0.1.0 (new)

- New board, Autoboot card for the A2090 SCSI controller. 

### A2232 Multiport Serial Card Rev. 5 0.1.1 (new)

- New board

### A2232 Multiport Serial Card Rev. 6 0.1.1 (new)

- New board

### A2320 Display Enhancer Rev. 2D/04 0.1.0 (new)

- New board

### A2386SX Bridgeboard Rev. 1 0.1.0 (new)

- New board, revised and updated from previous PCB Explorer

### A3000 Daughterboard Rev. 7 0.1.0 (new)

- New board, most likely a revised production version without power plane short circuits

### A3000 Daughterboard Rev. 8 0.1.1 (new)

- New board, probably never seen in the wild

### A3640 CPU Card Rev. 4 0.1.0 (new)

- New board, probably unreleased successor of the Rev 3.x boards

### Amiga 500 Rev. 6A 0.1.1 (new)

- New board

### Amiga 600 (A300) Rev. 1.0 0.1.0 (new)

- New board, this is an earlier prototype board of the A300 Rev 1

### Amiga 600 Rev. 1.5 0.1.0 (new)

- New board, revised and updated from previous PCB Explorer

### Amiga 600 Rev. 2D 0.1.0 (new)

- New board, finally the real 2D revision. 

### Amiga 2000 Rev. 6 0.1.0 (new)

- New board

### Amiga 3000 Rev. 6.1 0.1.1 (new)

- New board

### Amiga 3000 Rev. 9 0.1.1 (new)

- New board

### Amiga 3000T (A3500) Rev. 2 0.1.0 (new)

- New board, A3000T prototype board

### Amiga 3000T Rev. 6 0.1.1 (new)

- New board, pre-production board

### Amiga 3000T Rev. 6.1 0.1.0 (new)

- New board

### Amiga 4000 Daughterboard Rev. B 0.1.0 (new)

- New board

### Amiga 4000 Rev. 2 0.1.0 (new)

- New board, pre-production variant

### Amiga 4000T AV Module Rev. 4 0.1.0 (new)

- New board

### Amiga 4000T Disk Module Rev. 1 0.1.0 (new)

- New board

### Amiga 4000T Ports Module Rev. 1 0.1.0 (new)

- New board

### Amiga CD32 FMV Module Rev. 4 0.1.0 (new)

- New board

### Nyx Rev. 1 0.1.0 (new)

- New board - yes, this is the Nyx AAA prototype board. :-)

### Vanilla Wafer Rev. 3 0.1.0 (new)

- New board, Commodore used this for QA testing at the factory

## Release 0.3.0 (2026-12-24)

Experimental public release.

This is an experimental test drive of an AI assisted reimplementation of the Amiga PCB Explorer, which
emerged from discussions and ideas following the shutdown of the original website.

Let's see where this leads. Merry Christmas.


Features:

- Rewritten from scratch using AI
- Runs offline on your local machine, one self-contained HTML file per board
- All layers, in one view or two side by side, each with its own side, layers, zoom and rotation
- Parts drawn as they look on the real board, transparent or opaque
- Net highlighting, pinouts and search
- Assembly variants where a board has them (not fully verified yet)
- PCB renderings, net lists and parts have been revised
- English and German, light and dark theme, illustrated user guide

### Viewer and user guide 0.2.1 (was 0.2.0)

- Additional part drawings
- Proper handling of multi-layer boards
- Cosmetic changes

### Amiga 500+ Rev. 8A 0.1.8 (was 0.1.7)

- CN15 is not fitted

### Amiga 4000T Rev. 4 0.1.1 (new)

- New board, reconstructed from incomplete data set

## Release 0.2.0 (2026-12-22)

Internal test release.

| Component | Version |
|---|---|
| Viewer and user guide | 0.2.0 |
| Amiga 500+ Rev. 8A | 0.1.7 |
| Amiga 1200 Rev. 1D.1 | 0.1.10 |
| Amiga 1200 Rev. 2B | 0.1.11 |
| Amiga 4000 Rev. B | 0.1.6 |
| Amiga 4000 Rev. D | 0.1.11 |
| Amiga CD32 Rev. 3 | 0.1.7 |
| Amiga CD32 Rev. 4.1 | 0.1.7 |
