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
displacements.
* We mostly use the laser analog behaviour. Switching output 1 and 2 are cabled to GPIOs.
* We try to design a full duplex differential RS422
communication too, but it’s more like an experimental feature.
* Everything is powered from one 12V power jack. It is compatible with 24V too.
* Default behaviour is 0-20mA for the analog line. We try to make it survive in case the user
switches to 0-10V while current mode is selected. We also provide a 0-10V option.

Manufacturing
* Probably JLCPCB, PCBa (with assembly), 4 layers

Cost estimate (2026-11-28, from search snapshots of LCSC/JLC pages, not live prices)

JLC assembles only the parts without DNP. Hand-soldered parts are DNP in the schematic: barrel jack J1,
laser posts J7, SWD header J4, FORCE_ON header JP1, GND clip TP7 (plus the NE EXT_12V/EXT_3V3 headers).
BOMs: `lasercard/lasercard_bom.csv` (all parts, DNP column) and `lasercard/lasercard_bom_jlc.csv`
(JLC format, DNP excluded).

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

JLCPCB, 64x64mm, 4 layers, 5 boards

| Item | Cost |
|---|---|
| Bare boards | ~$2 with the 4-layer coupon (<=100x100mm), otherwise ~$7-10 |
| Assembly setup + stencil | ~$8 + $1.50 |
| Extended-part fees | ~$3 per unique non-basic part, ~10-12 lines: **~$30-36** (biggest cost) |
| SMD soldering | ~230 joints x $0.0017 = ~$0.40 per board |
| Hand soldering by JLC | $0 (done at home) |
| Parts | 5 x ~$8 = ~$40 |
| **Total** | **~$85-100** for 5 boards, plus ~$15-25 shipping/VAT, plus ~$11 of hand-soldered parts |

Power input (2026-11-28): 11 V to 24 V, 12 V or 24 V supply (the laser's nominal is 24 V, range 11-30 V,
150 mA max). Max 24 V is set by the PJ-102AH jack rating (24 V, 5 A). The rest is good to 28 V:
- Q1 DMP6350S-7 (60 V P-FET, C155308) with a 12 V zener (BZT52-C12X, C550251) clamping Vgs.
- TVS SMBJ28A (C178227).
- 50 V input caps (CL31A106KBHNNNE, C13585).
- AP63203 buck, rated to 32 V.
Power: 4.2 W worst case at 24 V (laser 3.6 W + 3V3 side 0.6 W, ~175 mA). The net keeps the name `+12V`.

Laser posts (J7): no catalog part found that is confirmed to mate with ODU 0.6mm contacts.
Candidate: Promax machined PCB pin, D0.60 +/-0.02mm, offered for 0.80mm holes (matches the footprint
drill). Mill-Max 3128/3320 pins mount in 0.61mm holes and have 0.51mm tails, so they would need a smaller
drill. Ask for a sample and test the fit in the cable connector before ordering in quantity.

Connector 14 pins
* Contact borehole 0.6mm diameter
* 4 holes in the 1st row, 10 in the second row
* Angle separation: 10 x 36 degrees (second row)
* First row diameter (center of holes): 2.65mm
* Second row diameter (center of holes): 6.52mm diameters
* No poka-yoke, everything evely spaced (mark pin 1 really nicely)
* Numbering: pin 1 outside ring, top one slightly on the left. Then counterclockwise up to 10.
Starting again with 11 on the top of the inside ring, then counterclockwise to 14.

Memory estimates for Zephyr CDC ACM + DAC on STM32F7 (TODO: more precise estimates with DAC and
STM32F0)
```
┌──────────────────────────────┬───────────────────────────┬──────────────────────────┐
│     fahv3 / dac_loopback     │           Flash           │           RAM            │
├──────────────────────────────┼───────────────────────────┼──────────────────────────┤
│ Without USB (current sample) │ 52,272 B (79.8% of 64 KB) │ 14,080 B                 │
├──────────────────────────────┼───────────────────────────┼──────────────────────────┤
│ DAC + CDC ACM                │ 85,652 B (134% of 64 KB)  │ 25,539 B (13% of 192 KB) │
├──────────────────────────────┼───────────────────────────┼──────────────────────────┤
│ Increase                     │ +33.4 KB                  │ +11.5 KB                 │
└──────────────────────────────┴───────────────────────────┴──────────────────────────┘
```
Verify the chosen STM32 has enough flash and RAM.

Check (2026-11-28): STM32F072CBT6 (128 KB flash, 16 KB RAM) fails, RAM 25.5 KB > 16 KB.
Switched to STM32G0B1CBT6: 128 KB flash (85.6 KB = 65%, ~75% if Cortex-M0+ code is ~15% larger
than M7), 144 KB RAM (25.5 KB = 18%). Same LQFP-48, crystal-less USB, 12-bit ADC + DMA,
USART1/USB DFU bootloader. STM32G0B1CCT6 (256 KB flash) if more flash headroom is needed.
