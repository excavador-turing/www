---
title: Board I/O
description: "Turing Pi 2 connectors and BMC pins: node power, USB, UARTs, the 40-pin and OLED headers, and where board v2.4 and v2.5 differ."
slug: reference/board-io
---

What each connector and each BMC pin of a Turing Pi 2 reaches, and where the
board revisions differ. Use it to find a port, to see what a node is wired to,
and to avoid driving a pin that already has a job.

The BMC is an Allwinner T113 (T113-S3). Pin names such as PG12 are its own. The
Linux line number is `32 × bank + pin`, with bank A = 0, so PG12 is line 204.

:::caution[Check a pin before you solder to it]
This page is not from the board's maker. Each section names its source, and a
value measured on one board says which revision and when. No pinout here was
checked on every revision.
:::

## Where this comes from

| Source | What it is |
|---|---|
| Device tree | The board description this firmware boots with, one per revision. A v2.5.2 board uses the v2.5.1 one |
| Daemon | The pins `bmcd` drives by number |
| Our boards | Read on 2026-12-24 from the two v2.5.2 boards this firmware is developed on |
| The note | [Daniel Steinhauf's board map](https://github.com/excavador-turing/BMC-Firmware/issues/172), with the OLED header measured on 2026-11-21 on a v2.5-class board |
| v2.4 schematic | Posted in the Turing Pi Discord on 2026-12-22. [adberger compared it with the note](https://github.com/excavador-turing/BMC-Firmware/issues/172), using a script, and confirmed some points on a v2.4 board. I have not read the schematic myself |

Nobody has compared the v2.5.2 schematic with this page yet.

## What differs between revisions

| | v2.4 | v2.5 | v2.5.1 and v2.5.2 |
|---|---|---|---|
| Node power and enable lines | direct pins | behind a latch, clock on PD20 | same latch |
| Power for node 2 / node 3 | PD6 / PD5 | PD5 / PD6 | PD6 / PD5 |
| Reset line per node | PD0, PD20, PD21, PD22 | none | none |
| Port marked `USB_OTG` | white USB-A | USB-C | USB-C |
| Other USB-A port | none | node 1 only | node 1 only |
| BMC's own USB port | host or device | device only | device only |
| Network switch reset | PG13 | PG3 | PG3 |
| Case fan speed | not controlled | PWM5 on PD21 | PWM5 on PD21 |
| Clock chip (PCF8563) | none described | on I2C0 | on I2C2, with the EEPROM |

*Source: device tree, daemon, and the note for the ports.* Both of our v2.5.2
boards have the clock chip, and it answers at `0x51` on I2C2.

## What each node has

| | Node 1 | Node 2 | Node 3 | Node 4 |
|---|---|---|---|---|
| Switch port | 0 | 1 | 2 | 3 |
| Console on the BMC | `ttyS1` | `ttyS2` | `ttyS3` | `ttyS4` |
| M.2 on the back | yes | yes | yes | yes |
| Mini PCIe | yes, with SIM | yes | — | — |
| SATA | — | — | 2 ports | — |
| USB 3.0 | — | — | — | 4 ports |
| HDMI, DSI | yes | — | — | — |
| 40-pin header | yes | — | — | — |

*Source: the note and the device tree.* A module sees only the devices of the
slot it is in. The four USB 3.0 ports of node 4 are two blue ports on the back
and two on the 20-pin front-panel header.

### Why a module sees the M.2 slot, the other device, or both

Every slot has two separate sets of PCIe pins. Which set a module uses decides
what it can see.

| Slot pins | Node 1 | Node 2 | Node 3 | Node 4 |
|---|---|---|---|---|
| 131–162 | M.2 | M.2 | M.2 | M.2 |
| 167–175, 183 | Mini PCIe | Mini PCIe | SATA (ASM1061) | USB 3.0 (VL805) |

*Source: v2.4 schematic.* A CM4 has no NVMe on the M.2 slots, and
[a CM5 in an adapter](/faq/) reaches only the second row.

## USB

| Port on the board | Revision | Reaches |
|---|---|---|
| `USB_OTG`, white USB-A | v2.4 | the one node you select |
| `USB_OTG`, USB-C | v2.5 and later | the nodes, to flash a module from a PC |
| USB-A | v2.5 and later | node 1 only, for a keyboard or a mouse |
| BMC micro-USB | all | the BMC, not a node. Linux shows it as `08de:1234` |
| USB-C UART | v2.5 | the BMC's serial console |
| Blue USB 3.0 | all | node 4 |

*Source: the note; the `08de:1234` id is in the firmware.*

**On a v2.4** one switch connects one node at a time, either to the USB-A port or
to the BMC. The node can be host or device.

**From v2.5** there is a USB hub with one port per node, so all four modules can
be seen at once. A module is always the device there. Host mode is refused. The
device tree names the hub `usb5e3,608`, ports 1 to 4 for nodes 1 to 4. It is not
on the BMC's side all the time: on our v2.5.2 boards, with the USB route set to
the port, the BMC does not see the hub at all.

A module with one USB controller, such as a CM4, has to choose on node 1: the
USB-A port or the BMC's hub.

### A USB card in the mini-PCIe slot gets in the way of flashing

On a v2.4, mini-PCIe pins 36 and 38 join the node's one USB pair through
resistors, with no switch between them (*source: v2.4 schematic*). So a USB
device in the mini-PCIe slot of node 1 or 2 is on the same two wires that flash
the module. [What that looks like, and the way
round it](/reference/known-faults/#flashing-a-module-in-slot-1-or-2-fails-when-a-mini-pcie-card-uses-usb).

### The pins that switch USB

`bmcd` drives these. Changing one by hand changes the USB route under it.

| Pin | v2.4 | v2.5 and later |
|---|---|---|
| PG0 | node select 2 | node 1 USB-A switch, output |
| PG1 | node select 1 | node 1 USB-A switch, source |
| PG2 | switch enable 1 | USB route: port or BMC |
| PG3 | switch enable 2 | network switch reset |
| PG4 | power of the USB-A port, active low | free |
| PG5 | USB route: port or BMC | free |
| PG12 | power of the BMC's own USB port, active low | clock chip on v2.5, else free |

*Source: daemon and device tree; "free" on v2.5.2 was read on our boards.*

## Buttons and LEDs

| Signal | Pin | Line | Active | Name in Linux |
|---|---|---|---|---|
| Power LED | PG8 | 200 | low | `fp::power` |
| Status LED | PG9 | 201 | low | `fp::status` |
| Power button | PG10 | 202 | high | `fp:power` |
| Reset button | PG11 | 203 | high | `fp:reset` |
| KEY1, on the board | PG15 | 207 | low | `key1` |

*Source: device tree.* The order of the pins on the front-panel header is not
known here.

What the buttons do while the BMC runs (*source: daemon*):

| Button | All nodes off | Some on | All on |
|---|---|---|---|
| Power, or KEY1 pressed briefly | all on | all off | all off |
| KEY1 held for 3 seconds | all on | all on | all off |
| Reset | restarts the BMC | restarts the BMC | restarts the BMC |

KEY1 held while the board gets power is something else: it starts the BMC in
[safe mode](/guides/recover-a-bad-flash/).

## Serial consoles

| Console | Device on the BMC | UART | BMC sends on | BMC receives on | Level |
|---|---|---|---|---|---|
| BMC itself | `ttyS0` | UART3 | PB6 | PB7 | 3.3 V |
| Node 1 | `ttyS1` | UART2 | PD1 | PD2 | 1.8 V |
| Node 2 | `ttyS2` | UART1 | PG6 | PG7 | 3.3 V |
| Node 3 | `ttyS3` | UART4 | PB2 | PB3 | 3.3 V |
| Node 4 | `ttyS4` | UART5 | PB4 | PB5 | 3.3 V |

*Source: device tree.* All run at 115200. The level is the one at the BMC's pin.

### The second UART of each module

Slot pins 236 and 238 are a second UART, separate from the console on 203 and
205. On node 1 it goes to pins 8 and 10 of the 40-pin header. Nodes 2, 3 and 4
each have a 4-pin header for it, at 3.3 V:

```text
1 module TX · 2 module RX · 3 GND · 4 3.3 V standby
```

*Source: v2.4 schematic.*

## Node 1's 40-pin header

These pins belong to the **module in slot 1**, not to the BMC. The layout is the
Raspberry Pi one, with two differences:

- **Pin 17 is GND, not 3.3 V.**
- **Pins 8 and 10** are not connected with a CM4. A Jetson has a second UART
  there.

Signals are 3.3 V. Pins 2 and 4 are 5 V, for supply only.

:::danger[Pin 17]
A Raspberry Pi accessory that takes its 3.3 V from pin 17 connects that supply
to ground here. Use pin 1.
:::

| Pin | CM4 GPIO | CM4 functions | Jetson |
|---|---|---|---|
| 1 | 3.3 V | | |
| 2 | 5 V | | |
| 3 | 2 | **I2C1 SDA**, SPI3 MOSI, UART2 CTS, I2C3 SDA | I2C SDA |
| 4 | 5 V | | |
| 5 | 3 | **I2C1 SCL**, SPI3 SCLK, UART2 RTS, I2C3 SCL | I2C SCL |
| 6 | GND | | |
| 7 | 4 | GPCLK0, SPI4 CE0, UART3 TX, I2C3 SDA | GPIO, audio clock |
| 8 | — | not connected | UART TX |
| 9 | GND | | |
| 10 | — | not connected | UART RX |
| 11 | 17 | UART0 RTS, SPI1 CE1, UART1 RTS | UART RTS |
| 12 | 18 | **PCM CLK**, SPI6 CE0, SPI1 CE0, PWM0 ch0 | I2S clock |
| 13 | 27 | SD1 DAT3, JTAG TMS, SPI6 CE1 | SPI1 SCK |
| 14 | GND | | |
| 15 | 22 | SD1 CLK, JTAG TRST, I2C6 SDA | GPIO |
| 16 | 23 | SD1 CMD, JTAG RTCK, I2C6 SCL | SPI1 CS1 |
| 17 | **GND** | | |
| 18 | 24 | SD1 DAT0, JTAG TDO, SPI3 CE1 | SPI1 CS0 |
| 19 | 10 | **SPI0 MOSI**, UART4 CTS, I2C5 SDA | SPI0 MOSI |
| 20 | GND | | |
| 21 | 9 | **SPI0 MISO**, UART4 RX, I2C4 SCL | SPI0 MISO |
| 22 | 25 | SD1 DAT1, JTAG TCK, SPI4 CE1 | SPI1 MISO |
| 23 | 11 | **SPI0 SCLK**, UART4 RTS, I2C5 SCL | SPI0 SCK |
| 24 | 8 | **SPI0 CE0**, UART4 TX, I2C4 SDA | SPI0 CS0 |
| 25 | GND | | |
| 26 | 7 | **SPI0 CE1**, SPI4 SCLK, UART3 RTS, I2C4 SCL | SPI0 CS1 |
| 27 | 0 | **I2C0 SDA** (HAT ID), SPI3 CE0, UART2 TX, I2C6 SDA | I2C SDA (ID) |
| 28 | 1 | **I2C0 SCL** (HAT ID), SPI3 MISO, UART2 RX, I2C6 SCL | I2C SCL (ID) |
| 29 | 5 | GPCLK1, SPI4 MISO, UART3 RX, I2C3 SCL | GPIO |
| 30 | GND | | |
| 31 | 6 | GPCLK2, SPI4 MOSI, UART3 CTS, I2C4 SDA | GPIO |
| 32 | 12 | **PWM0 ch0**, SPI5 CE0, UART5 TX, I2C5 SDA | PWM |
| 33 | 13 | **PWM0 ch1**, SPI5 MISO, UART5 RX, I2C5 SCL | PWM |
| 34 | GND | | |
| 35 | 19 | **PCM FS**, SPI6 MISO, SPI1 MISO, PWM0 ch1 | I2S FS |
| 36 | 16 | UART0 CTS, SPI1 CE2, UART1 CTS | UART CTS |
| 37 | 26 | SD1 DAT2, JTAG TDI, SPI5 CE1 | SPI1 MOSI |
| 38 | 20 | **PCM DIN**, SPI6 MOSI, SPI1 MOSI, GPCLK0 | I2S DIN |
| 39 | GND | | |
| 40 | 21 | **PCM DOUT**, SPI6 SCLK, SPI1 SCLK, GPCLK1 | I2S DOUT |

*Source: the note, which takes the CM4 columns from the BCM2711 datasheet and the
Jetson column from NVIDIA's own carrier boards.* Bold is the usual Raspberry Pi
use. The bus numbers of a Jetson differ between Nano, Xavier NX and Orin.

An **RK1** uses the Jetson pinout for its slot, so the same slot pins reach the
header. Which RK3588 GPIO is behind each one is not published. Check the RK1 data
sheet before you wire anything.

## The OLED header

*Source: the note, measured on 2026-11-21 on one v2.5-class board.* These pins
belong to the BMC. Pin 1 is GND:

```text
1 GND · 2 3.3V · 3 SCL · 4 SDA · 5 GP0 · 6 GP1 · 7 GP2 · 8 GP3
```

| Pin | Name | BMC pin | Line | I2C0 | PWM |
|---|---|---|---|---|---|
| 3 | SCL | PG12 | 204 | clock | PWM0 |
| 4 | SDA | PG13 | 205 | data | PWM2 |
| 5 | GP0 | PG14 | 206 | — | — |
| 6 | GP1 | PG5 | 197 | — | PWM4 |
| 7 | GP2 | PG4 | 196 | — | — |
| 8 | GP3 | PE11 | 139 | — | — |

All are 3.3 V, and each can be a GPIO input or output. On both of our v2.5.2
boards nothing in the firmware uses these six pins. The I2C and PWM functions
come from the Linux driver for this chip; nobody has tested them on the header.

**I2C there needs a device-tree change on v2.5.1 and v2.5.2**, where I2C0 is
switched off. On those boards `/dev/i2c-0` is a different bus, I2C2, with the
board's EEPROM and clock chip on it. So `i2cdetect -y 0` does not look at this
header. On a v2.5, I2C0 is on and already carries the clock chip at `0x51`.

:::danger[Not on a v2.4]
The v2.4 schematic has no such header, and there these pins have other jobs:

| Pin | On a v2.4 |
|---|---|
| PG4 | power of the USB-A port |
| PG5 | the USB route. Driving it moves the nodes' USB |
| PG12 | power of the BMC's own USB port |
| PG13 | network switch reset. Driving it cuts the network |
| PG14 | through resistors to the HDMI switch and the reset of an I2C switch |
| PE11 | not connected |
:::

## Node power

ATX power is PD3 on every revision. The PD pins are 1.8 V.

| | Node 1 | Node 2 | Node 3 | Node 4 |
|---|---|---|---|---|
| Power, v2.4, v2.5.1, v2.5.2 | PD7 | PD6 | PD5 | PD4 |
| Power, v2.5 | PD7 | PD5 | PD6 | PD4 |
| Enable, active low | PD11 | PD10 | PD9 | PD8 |
| USB boot (`rpiboot`), active low | PD15 | PD14 | PD12 | PD13 |
| USB device, v2.4 | PD19 | PD18 | PD17 | PD16 |
| USB device, v2.5 and later | PD19 | — | — | — |

*Source: device tree.* From v2.5, PD3 to PD11 go through a latch, clocked by
PD20. The latch keeps its state while the BMC restarts, which is why the nodes
stay on. Setting one of those pins does nothing until the clock moves, and the
clock then takes over all nine. Use `tpi power`, not the pins.

:::danger[The reset lines of a v2.4]
PD0, PD20, PD21 and PD22 are the reset lines of nodes 1 to 4. **Do not use them
to reset or shut down a module until somebody has measured them.** The schematic
shows:

- They go to slot pin 239 (`SYS_RESET_IN*`), and the BMC side is 1.8 V.
- In every slot the same line also reaches, through a resistor, the enable pin
  of the converter that makes the slot's 3.3 V, which feeds the M.2 slot. On
  node 4 it reaches the USB 3.0 chip's supply in the same way. Whether those
  resistors are fitted is not known.
- With a CM5 in a CM4 adapter the line may end at the CM5's power button pin,
  which is pulled up to 5 V. Not measured.
:::

## Network, storage and buses

| Function | Pins | Notes |
|---|---|---|
| Network switch control | PE12, PE13 | shared with I2C2 |
| Network switch reset | PG3, on v2.4 PG13 | active low |
| BMC's own network link | PE0–PE9 | to switch port 4 |
| BMC's network chip reset | PE10 | active low |
| EEPROM | I2C2, `0x50` | board revision and MAC address |
| Flash (SPI NAND) | PC2–PC7 | |
| microSD | PF0–PF5 | card detect on PF6, active low |
| Fan controller, v2.4 | I2C2, `0x2f` | an EMC2301, usually not fitted |

*Source: device tree.* Switch ports 0 to 3 are nodes 1 to 4, port 4 is the BMC,
and ports 5 and 6 are the two sockets on the back, `ge0` and `ge1`.

**Coin cell:** on a v2.4 the battery does not reach the modules. Slot pin 235,
where a module takes its clock battery, goes only to a test point (*source: v2.4
schematic*).

## BMC pins with no job

Read on 2026-12-24 on our two v2.5.2 boards: nothing in the firmware uses PC0,
PC1, PD0, PD16 to PD18, PD22, PE14 to PE17 and PG16 to PG18. That says the
firmware leaves them alone. It does not say they are connected to nothing.

## Something wrong, or measured on your board?

Tell us in [the issue](https://github.com/excavador-turing/BMC-Firmware/issues/172),
with your board revision. Most useful now: the reset lines and their resistors on
a v2.4, and the OLED header on a v2.5.2.
