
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

Manufacturing
* Probably JLCPCB, PCBa (with assembly), 4 layers. Keep the board quite small. Add Mounting holes.
* Find components cheap and available.
