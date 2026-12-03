# VaultKey USB

![VaultKey USB 3D render](docs/VaultKey_USB_3D_Isometric.png)

VaultKey USB is a compact hardware security key built around an ESP32-S3. It
has a built-in USB-A plug, a small OLED screen, four navigation buttons, and a
real-time clock with a backup battery.

The project includes the KiCad design, firmware, companion app, and files for
building the board. The design targets KiCad 10.

## Project files

- `VaultKey_USB.kicad_pro` — open this project in KiCad.
- `docs/` — board images, schematic, and printable board layouts.
- `fabrication/` — files for board manufacturing and assembly.
- `firmware/` — software that runs on the device.
- `companion/` — desktop app and command-line tools.

## Build the board

Manufacturing files are in `fabrication/`. Review the package and your
manufacturer's requirements before ordering. The board has not been confirmed
on physical hardware.

To regenerate the manufacturing files, install KiCad 10 and run:

```sh
python3 generator/export_fabrication.py
```

The final board is already routed. Avoid running `generator/build_pcb.py`
unless you intend to start a new routing pass; it replaces the board with an
unrouted version.

## Related projects

- [Firmware](firmware/README.md)
- [Companion app](companion/README.md)

Clone with submodules to include both projects:

```sh
git clone --recurse-submodules <repository-url>
```
