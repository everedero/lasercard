# Lasercard: USB interface for the Micro-Epsilon optoNCDT 1700 laser

Draft project for an interface board to plug a Micro-Epsilon laser through USB.

Disclaimer: still a draft, not routed, not verified, not produced, tread this project with
caution.

The original laser manufacturer provides off-the-shelf interfaces solutions, such as IF2008.

## Concept

* The male connector will just be a bunch of vertical posts instead of a proper connecter.
Hackish, but the real connector is really expensive.
* We use an STM32 for its 12-bit ADC and USB, which will probably be CDC-ACM. ADC have DMA
peripherals and allow to reach audio rates (48kHz) since this will measure speaker membrane
displacements and could be use to retransfer audio.
* We mostly use the laser analog behaviour. Switching output 1 and 2 are cabled to GPIOs.
* We try to design a full duplex differential RS422
communication too, but it’s more like an experimental feature.
* Everything is powered from one 12V power jack. It is compatible with 24V too.
* Default behaviour is 0-20mA for the analog line. We try to make it survive in case the user
switches to 0-10V while current mode is selected. We also provide a 0-10V option.
* There is a SYNC option to make sure the ADC samples at the right moment. It has max 2.5kHz.

Manufacturing
* Probably JLCPCB, PCBa (with assembly), 4 layers
* Though-hole components (DNP) will be hand-soldered.

## MCU dimensioning

A CDC ACM + DAC sample on Zephyr STM32F7 will use 85 kB of flash and 26 kB of RAM.

The chosen STM32G0B1CBT6 has:
* 128 kB flash (85.6 KB = 65%, ~75% if Cortex-M0+ code is ~15% larger than M7)
* 144 kB RAM
There is a pin-to-pin compatible STM32G0B1CCT6 (256 KB flash) if more flash headroom is needed.

## Flashing and debugging

The main flashing option is to use BOOT0 to enter bootloader, and then flash via native USB
or via the debug UART.

There is also a proper SWDIO port for debugging with an ST-Link probe or equivalent.

An onboard UART-USB converter is provided.

## Cost estimate

### BOM cost
Parts per board (LCSC, small quantity)

| Part | Unit price | Note |
|---|---|---|
| STM32G0B1CBT6 (C2847904) | ~$1.80-2.30 | extended |
| MAX3490EESA+T (C23404) | ~$2.08 | extended; SP3490 is a cheaper pin-compatible candidate (check datasheet) |
| AP63203WU-7 (C780769) | ~$0.80-1.20 | extended |
| CH340C (C84681) | ~$0.50 | replaces CP2102N (~$2.50) |
| HRO TYPE-C-31-M-12 x2 (C165948) | ~$0.17 each | |
| ESD, MOSFETs, diodes, LEDs, inductor, ferrite, BOOT0 button | ~$1.00 | |
| ~45 passives | ~$0.40 | 0.1% and 2512 parts cost a bit more |
| **JLC-assembled total** | **~$7.5-8** | the 3 big chips are ~70% |
| Hand-soldered: PJ-102AH (C3096093), 14 posts, SWD header, 1x02 header + shunt, Keystone 5001 | ~$2-2.5 | posts price is a guess |

### Adapter board BOM

| Ref | Part | LCSC | ~Price |
|---|---|---|---|
| J2 | CUI PJ-102AH 2.1 mm DC jack | C3096093 | $1.09 |
| J3 | CUI SJ1-3523N 3.5 mm jack | C20182914 | $1.46 |
| R20 | 150R 2W metal film | C601003 | $0.04 |
| R21 | 23.2k 1% 1/4W | C1364512 | $0.02 |
| R22 | 10k 1% 1/4W | C3565480 | $0.02 |
| R23 | 1k 1% 1/4W | C172978 | $0.02 |

The posts will be made of a 0.6mm thick wire.

### PCB and assembly

JLCPCB, 64x64mm, 4 layers, 5 boards

| Item | Cost |
|---|---|
| Bare boards | ~$2 with the 4-layer coupon (<=100x100mm), otherwise ~$7-10 |
| Assembly setup + stencil | ~$8 + $1.50 |
| Extended-part fees | ~$3 per unique non-basic part, on 10-12 lines: ~$30-36 (biggest cost) |
| SMD soldering | ~230 joints x $0.0017 = ~$0.40 per board |
| Hand soldering by JLC | $0 (done at home) |
| Parts | 5 x ~$8 = ~$40 |
| **Total** | **~$85-100** for 5 boards, plus ~$15-25 shipping/VAT, plus ~$11 of hand-soldered parts |

## To be done
* No laser post references found to match the ODU 0.6mm contacts. Hack with some wire?
* No poka-yoke, how to indicate pin 1?
* Plan for audio sync with an audio input / output?
