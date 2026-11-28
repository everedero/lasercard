
I want a USB interface for the optoNCDC 1700 laser.
* The male connector will be a bunch of holes with vertical posts, as a cheap PCB option.
* An STM32 will be used for ADC and USB connection (CDC-ACM). The ADC should have 12 bits
and have a DMA peripheral and compatible with audio rate (48kHz).
* Board powered by standard 12V barrel jack connector
* DCDC to make the 3V3 for STM32 from 12V. Preferably a buck, the drop is high for LDO. Coil filter for the 3V3ANA.
* STM will have a STLink connector for SWD.
* Depending on the STM32 chosen, plan for a probe-less way to flash, preferably through UART.
Make a BOOT0 button and add a CP1202 UART-USB and another USB connector if necessary.
* Cheap USB-C connectors
* LED for power on 12V and 3V3 lines
* Laser pin 5 connected to 12V
* Laser pin 6 and 16 connected to GND
* Laser pin 8 (SO1 / Error) connected to (interrupt) GPIO with a 3V3 pull-up (pulled down when error)
* Same with the pin 7, pull-up to GND then GPIO
* Laser pin 9 is on/off, use a Mosfet so an STM32 GPIO sets it to GND to start the laser.
Add an open jumper in parallel to force it on.
* Laser pin 13 is measurement. We want 2 options.
  * Default option is 0-20mA. First it goes through a closed jumper. Then it goes through a one-time
32mA fuse in case we set it to 10V. Then it has a 150R to GND to make it a voltage. Then a second
closed jumper.
  * Second option (with 2 open jumpers): 0-10V. It goes through a resistor divider bridge.
  * After the second jumper set,p put 2 schottky diodes to clamp to 0-3V3.
  * Then go to STM32 ADC.
* I want an option to interact with differential, full duplex RS422. Use 120ohms termination.
Voltage levels are undetermined. Connect them to a set of STM32 UART pins (not the main debug ones)
via open jumpers.

Fuse F1 (32mA) suggestions
* If the sensor is set to 10V by mistake, 150R draws 10V / 150R = 66mA and dissipates 0.67W.
The fuse must blow below that, and the 150R must survive until it does.
* There is no 32mA SMD fuse on the market that we could find. SMD thin-film fuses stop
at 125mA (Littelfuse 466, 1206) or 375mA (Littelfuse 467, Eaton TR/0603FA, 0603).
Those never blow at 66mA, so they protect nothing here.
* Option A (keeps the one-time fuse): Littelfuse 0217.032, 32mA fast-acting 5x20mm, in 2 PCB
fuse clips. THT, hand soldered, about 25 x 8mm of board.
* Option B (CHOSEN, no fuse): F1 removed. The 150R is a 2512 1W (Yageo RC2512FK-7W150RL, LCSC C5721133),
0.67W in 10V mode is within rating. The two closed jumpers stay. No 0.1% 150R 2512 was found,
so it is 1%: calibrate the gain in firmware.
* Option C: a PTC instead of the fuse. Not recommended: the smallest hold currents (~50mA)
are too close to 20mA nominal.

Manufacturing
* Probably JLCPCB, PCBa (with assembly), 4 layers. Keep the board quite small. Add Mounting holes.
* Find components cheap and available.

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
