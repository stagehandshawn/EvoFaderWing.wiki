# Wiring diagrams

## Considerations before you begin

- MCUs are soldered directly to the prototype boards, this is not best practice as you can not remove them if you need to replace them, but I did this in the interest of saving vertical space.
- Test fit all components before soldering.
- Make sure you don't cover the screw holes on the prototype boards when soldering on your components.
- Some of the boards will not have the same number of pin holes available on either side of the mcu/motor driver, in this case pre place the XH connectors first and see what works best for you.
- It's a good idea to decide early whether all your connectors will face outward or inward. Whichever you choose, stay consistent throughout the build.
- Test fit all of the XH connectors some are going to be tight with the wire runs.
- You can route wires under the prototype boards if you want, this is what I did for the standby input on the motor drivers.
- Placement in the diagrams are approximate.

[Reference picture of my build](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/finished_electronics_bay.jpg)
![ref_pic](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/finished_electronics_bay.jpg)

## Teensy 4.1 Wiring
- The Teensy 4.1 wiring uses a Breakout board, this make wiring very easy.
- The wire runs from the prototype boards can be completed after all prototype boards have been populated.
- I suggest using ferrules for a nice connection but they are not required.
- Following the below wiring diagram below run each pins wire from the prototype baord to the matching pin on the Teensy 4.1 breakout board.
- There are 2 pins 51, and 52 that are located on the back of the Teensy, these will need to be soldered on and I suggest crimping on a jst-sm connector so you can easily remove the Teensy if needed.

### Teensy 4.1 pin assignment table

### Fader Pin Assignments

| Fader | Analog Input (Position Sensor) | PWM Output (Motor Speed) | Direction Pin 1 (H-Bridge) | Direction Pin 2 (H-Bridge) |
|-------|--------------------------------|--------------------------|----------------------------|----------------------------|
| Fader 1 | 14 | 0 | 26 | 27 |
| Fader 2 | 15 | 1 | 28 | 29 |
| Fader 3 | 16 | 2 | 30 | 31 |
| Fader 4 | 17 | 3 | 32 | 33 |
| Fader 5 | 20 | 4 | 34 | 35 |
| Fader 6 | 21 | 5 | 36 | 37 |
| Fader 7 | 22 | 6 | 38 | 39 |
| Fader 8 | 23 | 7 | 40 | 41(v0.3) 13(v0.3.1+) |
| Fader 9 | 24 | 8 | 10 | 11 |
| Fader 10| 25 | 9 | 51 (back of board) | 52 (back of board) |

### Additional Components

| Component | Pin Number | Function |
|-----------|------------|----------|
| Fader Pixels | 12 | LED Strip Data |
| Executor Pixels | 53 (back of board) | LED Strip Data |
| Touch Interrupt | 13(v0.3) 41(v0.3.1+) | Interrupt Pin |


- [Teensy 4.1 pin assignments Image](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/pin_assignment.png)

## Motor Driver Boards
- The headers on the motor drivers are soldered on the top (upside-down) so I could see the silkscreen, so pay attention to the orientation especially if you have different versions.
- Pay attention to the pins as the A and B inputs are not in the same order.
- JST-XH connectors match the standard PCB pin spacing, but when two are placed side by side, the center pin between them becomes inaccessible.
- The first 2 motor drivers are installed on one protoboard to leave room for a 10p XH connector for running the analog input wires from the faders to the teensy to help with installation.
- The board that only gets 2 motor drivers will be used for analog thru. At the bottom solder in 2 10pin XH connectors, make sure they are on the same side of the protoboard. this will make wiring much cleaner and easier. One side will route directly to the analog in pins of the teensy and the other to the fader analog pins. 
- The direction pins for Fader 10 are located on the back of the Teensy 4.1, you will need to solder these connections, you may want to crimp a jst-sm connector to the end of the wire leads coming off of the Teensy so you can remove the Teensy if needed

> 5v Notice:
>> You can run a 5v system if you replace the 3.3v input on the motor driver with 5v (double check your version is 5v tolerant!)

- [Motor Drivers diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_motor_wiring.png)
![motor_diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_motor_wiring.png)

## Encoder I2c Slave Boards
### Required Firmware Repository: [EvoFaderWing_encoder_i2c](https://github.com/stagehandshawn/EvoFaderWing_encoder_i2c)
- You will need 4 total ProMinis for the Encoders, so you will create 2 total of these prototype boards.
- In the Encoder Slave repo Releases you will find 4 compiled firmwares (encoders 1-5, 6-10, 11-15, 16-20)
- Keep the serial Rx and TX pins available for uploading firmware and serial debugging just in case.
- You may want to use 90 degree dupont connections for top I2c pins (A4, A5).
- You can place power connectors anywhere on the rail you like.
- If you experience issues with I2c you may want to connect another GND from the problem mcu directly to the I2c hub (everything will share a reference ground but more is better than too few.

> 5v Notice:
>> You can run a 5v system if you replace the 3.3v with 5v AND use the RAW input pin instead of vcc
>> If you use 5v on the vcc pin you will fry the ProMini, ONLY the RAW pin is 5v tolerant

- [Encoder I2c Slaves diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_encoder_slave_wiring.png)
![encoder_diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_encoder_slave_wiring.png)

## Keyboard I2c slave and Touch sensor (MPR121) Board
### Required Firmware Repository: [EvoFaderWing_keyboard_i2c](https://github.com/stagehandshawn/EvoFaderWing_keyboard_i2c)
- Same as the other builds some of the connectors and wire will be close together so plan it out before soldering everything.
- I've had good luck with the touch sensor and it will recalibrate if needed but try to keep the touch sense wires from running close to the motors if you can, but again I have yet to have an issue with touch sensing.

> 5v Notice:

> To run 5v system the MPR121 Touch sensor will need to be powered directly from the Teensy 3v3 pin, you can use the I2C hub that you use to power the OLED screen to power the MPR121
>> ProMini: You can run a 5v system if you replace the 3.3v with 5v AND use the RAW input pin instead of vcc If you use 5v on the vcc pin you will fry the ProMini, ONLY the RAW pin is 5v tolerant


- [Keyboard I2c slave and Touch Sensor diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_keyboard_touch_wiring.png)
![key_touch_diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_keyboard_touch_wiring.png)

## Keyboard Matrix key plates
- There are many online resources for building a custom keyboard that will help you through the process
- I wired my key plates using JST-SM connectors so that they would not be permanently attached to each other, this helps for installation but is not necessary if you plan out wire lengths carefully.
- When working with the bottom key plate you will be using bare copper that crosses paths so make sure to use heat shrink.
- The bare copper makes for a great place to zip tie wires off.
- I suggest using smaller gauge wire as it adds up quickly and you will end of with quite the bundle, especially if you use silicone insulated wire.
- [Keyboard Matrix (key plates) diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_keyboard_matrix_wring.png)
![matrix](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_keyboard_matrix_wring.png)
- Completed Matrix
![completematrix](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/keyplate_images/all_keyplates.jpeg)

## Faders MF60T
> If using 5v system you will wire the 3.3v and GND "bus bars" to an open 3v3 and GND pin on the Teensy 4.1 use a jst-sm connector for easier installation, I used a 2pin jst-sm connector connected to Teensy 3v3 and GND pins (GND can connect to any GND connection). also you can wire it directly to the I2c hub if you wish.
- You can and I suggest you remove the plastic cover over the 4 pins opposite the motor.
- Its a lot easier to bend the GND pin one direction and the 3.3v pin the other so you can use the solid copper non insulated wire to create a bus bar the same as you will for the keyboard matrix.
- Use heat shrink on any exposed copper.
- Even with the single bus bar I suggest you wire in more than one contact point to the GND and VCC, you can solder in more XH connectors into the power rails, I think I used 2 points for each bus bar.
- [Faders MF60T diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/fader_MF60T_pinout.png)
![faders](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/fader_MF60T_pinout.png)

# Power Distribution 

**I do not currently have a diagram for power**

> I have made power changes, the teensy can run using 3.3v into the 3v3 rails but this is a non standard way of powering it, I recommend sending 5v to VIN


I have added a second DC-to-DC (12v to 5v) converter located at the top center to power the teensy using its VIN pin which requires 5v. If you power the teensy with 3.3v from the 3v3 pins then you will not be able to use USB HID (see note below). I have not modeled stand offs to mount this yet and may switch over to a full 5v power system and use only 3.3v for logic.

> USB HID is a new feature where you can send native usb keystrokes instead of OSC commands for the executors, using USB you can now store, edit, move, etc. using the hardware keys, before when using OSC you could only execute the action of the key, I highly recommend using USB for the Exec keys, you can find this setting in the OSC Settings page.

## ⚠️ IMPORTANT WARNINGS

**If using 5v power to power the teensy you must make sure you do not connect the teensy 3.3v pins to any other power source.** Those pins should only be used to power the OLED screen and Mpr121 touch sensor and not be connected to the power source on any of the other boards. 

Also to get accurate reading of the faders position you will need to connect the faders 3.3v power to the teensy 3v3 pins, as the teensy will use this as a reference when doing analog reads.

**Never power the teensy from an external power source and USB at the same time**

- Remove the VCC wire from the USB cable/breakout board or you can cut the VBUS and VIN traces on the back side of the teensy. Also you can add some diodes to the traces after cutting them if you wish. You can find a lot of information on how to do this on the [official teensy website](https://www.pjrc.com/teensy/).

## Setup (See wiring diagrams for power input locations)

- Currently all ATmega328p boards are powered from the center DCtoDC (12v to 3.3v) using their VCC pins, also the MRP121 (touch sensor) is also powered using 3.3v, the logic side of the motor drivers are also using 3.3v.  
- Motor power is 12v (the fader motors are rated for 10v, but the motors run at a reduced PWM and handle it well).  
- I used a 7x3cm prototype board for housing the power distribution, the center stand-offs fit this boards but you'll have to hone out the holes in the board as they are made for m2 screws.  
- I used 3 22 awg wires each for 12v and gnd just to be sure, but it's overkill.  
- This is a tough soldering job for as many connectors as we have here but you may want to just route the 12v to one of the motor driver rails and jump out to the next one, same goes for the 12v LEDs. The same can be done for the 3.3v. I like the central location for power but it is not strictly necessary although a star topology is the best way to route your gnd and 3.3v(or 5v) connections, this can help with EMI.
- I highly recommend a fuse, 2a has been working fine at the default led brightness (default levels set at 5 and touch at 40, they get way way too bright) and the short bursts the fader motors need.  

** **
**Using 5v and 12v Power Only**
>   Once the next version is released I will be switching to a 12v and 5v powered system only (logic levels still stay at 3.3v).
- You can run the whole system using 5V and 12v by changing the following
  - Pro Minis must be powered from the RAW pin and they will accept 5v.
  - The MPR121 sensor board I used is 3.3v input only, you can route the I2c power (3.3v from the Teesny) to it for power, remembering to not connect anything else to the i2c hub except the OLED, teensy and Mpr121. Some mpr121 breakout boards will accept 5v,if yours does then you can use the same 5v source instead of the 3.3v rail of the teensy. 
  - The motor drivers will be wired the same as they are for 3.3v.
  - The faders must be connected to the teensy 3.3v pin for accurate readings.

# I2c Hub
**No diagram needed for I2c**
> You may want to add a Pullup resistor to both SDA and SCL pins(18,19) for the I2c bus, the Teensy has internal pullups but for piece of mind adding a 4.7kohm resistor can help with stability. This is easy with the Teensy 4.1 breakout board, there are 2 extra pin headers for each pin, you can take the resistor and connect 3.3v to the pins directly (the resistor is between 3.3v and sda and scl one resistor for each) , see the completed build for reference, you will see the resistors on the top right of the breakout board.

- All I2c device wiring is ran together in parallel.
- The I2c hub can be placed in a central location, I used VHB tape to attach it next to the OLED mount, I was not sure which HUB I was going to use so I did not model stand offs for this board.
- The I2c hub will be fed from the Teensy from Pins 18(SDA), 19(SCL), 3v3, and GND.
- The only devices that will use the I2c HUB for power is the Oled (and MRP121 if you're going to use 12v and 5v only sources), do not connect power from any other sources to the HUB.
- All I2c devices need to have a strong ground reference. If you experience issues with I2c you can opt to run more GND connections from any board you like to the HUB (you'll notice in my reference photo I added a second GND run from my bottom right GND rail when having strange data arriving on the I2c bus, this turned out to be software related though)


# Top plate
  - [Wiring Guide](https://github.com/stagehandshawn/EvoFaderWing/wiki/Top-Plate-Wiring)