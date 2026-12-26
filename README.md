# ZAK180 computer

ZAK180 is a DIY single-board computer built around the Zilog Z180, an extended
version of the Z80 with an MMU, DMA, timers and two UARTs on the chip. It is a
complete machine rather than a CPU trainer: it has its own VGA text output,
keyboard, floppy disk drive and sound, so it can be used without any other
computer.

It is designed in the spirit of the 8-bit home computers of the 1980s and uses
parts from that era where possible: DIP and PLCC chips, 74HC logic, an AY-3-8912
sound generator and a "super I/O" class floppy controller. Almost everything is
through-hole and there is no microcontroller or FPGA on the board. The only
programmable logic is a small XC9536 CPLD that generates the VGA timing.

The computer runs [ZAKOS](https://github.com/agkaminski/ZAKOS), a custom
multitasking, UN\*X-like operating system that boots from a floppy disk.

| Top | Bottom |
|-----|--------|
| <img src="img/top.png" alt="Assembled board, top side"> | <img src="img/bottom.png" alt="Assembled board, bottom side"> |

*The photos show revision C. The current revision is D.*

## Hardware features

- Z180 CPU at 6.144 MHz (12.288 MHz crystal),
- 1 MB of static RAM,
- 16 KB bootloader EPROM that can be switched off after boot,
- 80x60 black and white text mode on VGA (640x480 at 60 Hz) with hardware
  vertical scroll and up to 4 fonts,
- floppy disk controller (82077AA or PC8477) with DMA support,
- AY-3-8912 sound with an LM386 speaker amplifier,
- 16-bit user port (Z80 PIO),
- 2 UARTs: USB-C (CH340N) and RS-232,
- custom Cherry MX [mechanical keyboard](https://github.com/agkaminski/keyboard2),
- powered from USB-C.

## Memory map

| Start   | End     | Description                              |
|---------|---------|------------------------------------------|
| 0x00000 | 0x03FFF | ROM, disabled after boot, after that RAM |
| 0x04000 | 0xFDFFF | RAM                                      |
| 0xFE000 | 0xFFFFF | Memory mapped I/O, VGA VRAM              |

## I/O map

8-bit I/O is used.

| Start | End  | Description                                            |
|-------|------|--------------------------------------------------------|
| 0x00  | 0x3F | Z180 internal I/O                                      |
| 0x40  | 0x5F | VBLANK IRQ acknowledge (write any value)               |
| 0x60  | 0x7F | ROM disable control (write, bit 0: 1 - ROM disabled)   |
| 0x80  | 0x9F | Keyboard (read only)                                   |
| 0xA0  | 0xBF | Z80 PIO (user port)                                    |
| 0xC0  | 0xDF | AY-3-8912 (sound, VGA scroll and font selection)       |
| 0xE0  | 0xFF | 82077AA/PC8477 floppy controller                       |

VGA scroll (bits 0-5) and font selection (bits 6-7) are connected to the I/O
port A of the AY-3-8912.

## Interrupts and DMA

| Line   | Source                                |
|--------|---------------------------------------|
| /INT0  | Z80 PIO                               |
| /INT1  | Floppy controller                     |
| /INT2  | VBLANK, has to be acknowledged        |
| /DREQ1 | Floppy controller (both INT and DRQ)  |

The floppy controller /DACK is not connected to the CPU, so the controller has
to work in its non-DMA mode. In this mode INT requests each byte, and this is
what triggers the DMA channel 1 of the Z180.

## Connectors

| Connector | Description                                                    |
|-----------|----------------------------------------------------------------|
| J1        | Floppy disk drive, 34-pin                                      |
| J2        | User port, DB25 female                                         |
| J3        | VGA                                                            |
| J4        | Speaker                                                        |
| J5        | Keyboard                                                       |
| J6        | Floppy disk drive power, **5 V only** (no 12 V on the board)   |
| J7        | RS-232 (ASCI0), DE9 male                                       |
| J8        | USB-C: power and UART (ASCI1)                                  |
| J9        | Reset button                                                   |
| JTAG1     | CPLD programming                                               |

> **Warning:** by default RS-232 pin 4 (DTR) carries +5 V straight from the
> power supply, without a fuse. It powers add-ons such as the Wi-Fi board from
> `extras`. Cut the JP1 solder jumper to disconnect it.

### User port

| Pin       | Signal                    | Pin   | Signal  |
|-----------|---------------------------|-------|---------|
| 1, 13, 14 | +5 V, 500 mA fuse          | 12, 25 | GND    |
| 2-9       | PB0-PB7                   | 15-22 | PA0-PA7 |
| 10        | BRDY                      | 23    | ARDY    |
| 11        | /BSTB                     | 24    | /ASTB   |

## Building one

The PCB has 4 layers and measures 188 x 128 mm. Gerbers, BOM and component positions of the current
revision are in `kicad/production`, the schematic is in `schematic.pdf`.

Clone the repository with the keyboard project included:

```
git clone --recurse-submodules https://github.com/agkaminski/ZAK180.git
```

Three chips have to be programmed:

| Chip | Type                             | Content                                                                         |
|------|----------------------------------|---------------------------------------------------------------------------------|
| U29  | 27C128 EPROM                     | Bootloader, from the [ZAKOS](https://github.com/agkaminski/ZAKOS) repository    |
| U14  | 2764 EPROM                       | VGA font, `vga/font/rom.bin`                                                    |
| U5   | XC9536 in PLCC-44, **not** XL    | VGA timing generator, `vga/cpld/vga.jed`                                        |

Things to watch out for:

- the VGA circuit needs fast enough memories: VRAM (U10) 70 ns or faster, font
  ROM (U14) 150 ns or faster. It does not work with a 250 ns font ROM,
- the Z80 PIO should be at least the 6 MHz version (Z80B PIO), the CPU clock is
  too fast for the 4 MHz one,
- only floppy disk drives that need nothing but 5 V are supported.

## Firmware

The bootloader, drivers, kernel and user programs are in the
[ZAKOS](https://github.com/agkaminski/ZAKOS) repository, together with the
instructions on how to prepare a boot floppy disk.

## Simulator

The computer can be simulated on a PC with
[ZAKSIM](https://github.com/agkaminski/ZAKSIM), which also has a built-in
debugger. ZAK180 is the default machine, it can be also selected explicitly with
`--machine zak180`:

```
zaksim --machine zak180 --floppy disk.img eprom.bin
```

## Repository structure

### 3dprint

3D models designed for FDM printing, including the case.

### datasheet

Collection of useful datasheets, might be removed in the future.

### extras/ESP8266

Wi-Fi add-on board that plugs into the RS-232 port and is powered from it.
Despite the name, it uses an ESP32-WROOM-32E module.

### keyboard2

Submodule with the hardware project of the mechanical keyboard for the computer.

### kicad

KiCad 10 project of the computer's PCB, including production files.

### schematic.pdf

Schematic of the computer in a friendly .pdf form.

### vga

HDL of the VGA timing generator implemented in the XC9536 CPLD, the font ROM and
a tool to generate it.

## License

[Attribution-NonCommercial 4.0](LICENSE)
