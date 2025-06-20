# Wiring diagrams (work in progress)

## Considerations before you begin

- Test fit all components before soldering.  
- Make sure you don't cover the screw holes for mounting the boards.   
- Some of the boards will not have the same number of pin holes available on either side of the mcu/motor driver, in this case pre place the XH connectors first and see what works best for you.  
- It's a good idea to decide early whether all your connectors will face outward or inward. Whichever you choose, stay consistent throughout the build.  
- Test fit all of the XH connectors some are going to be tight with the wire runs.  
- You can route wires under the prototype boards if you want, this is what I did for the standby input on the motor drivers.  
- Placement in the diagrams are approximate.  

- [Reference picture of my build](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/00_Connections.jpg)

## Teensy 4.1 pin assignment table
- [Teensy 4.1 pin assignments (ai generated from code)](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/pin_assignment.png)

## Motor Driver Boards
- The headers on the motor drivers are soldered on the top (upside-down) so I could see the silkscreen, so pay attention to the orientation especially if you have different versions.
- Pay attention to the pins as the A and B inputs are not in the same order.
- JST-XH connectors match the standard PCB pin spacing, but when two are placed side by side, the center pin between them becomes inaccessible.
- The first 2 motor drivers are installed on one protoboard to leave room for a 10p XH connector for running the analog input wires from the faders to the teensy to help with installation.
- The board that only gets 2 motor drivers will be used for analog thru. At the bottom solder in 2 10pin XH connectors, make sure they are on the same side of the protoboard. this will make wiring much cleaner and easier. One side will route directly to the analog in pins of the teensy and the other to the touch pins on the faders.
- [Motor Drivers diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/evofaderwing_motor_wiring.png)

## Encoder I2c Slave Boards
- Keep the serial Rx and TX pins available for uploading firmware and serial debugging just in case.
- You may want to use 90 degree dupont connections for top I2c pins (A4, A5).
- You can place power connectors anywhere on the rail you like.
- If you experience issues with I2c you may want to connect another GND from the problem mcu directly to the I2c hub (everything will share a reference ground but more is better than too few.
- [Encoder I2c Slaves diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/evofaderwing_encoder_slave_wiring.png)

## Keyboard I2c slave and Touch sensor (MPR121) Board
- Same as the other builds some of the connectors and wire will be close together so plan it out before soldering everything.
- I've had good luck with the touch sensor and it will recalibrate if needed but try to keep the touch sense wires from running close to the motors if you can, but again I have yet to have an issue with touch sensing.
- [Keyboard I2c slave and Touch Sensor diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/evofaderwing_keyboard_touch_wiring.png)

## Keyboard Matrix key plates
- There are many online resources for building a custom keyboard that will help you through the process
- I wired my key plates so that they would not be permanently attached using JST-SM connectors, this helps for installation but is not necessary if you plan out wire lengths carefully.
- When working with the bottom key plate you will be using bare copper that crosses paths so make sure to use heat shrink.
- The bare copper makes for a great place to zip tie wires off.
- I suggest using smaller gauge wire as it adds up quickly and you will end of with quite the bundle, especially if you use silicone insulated wire.
- [Keyboard Matrix (key plates) diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/evofaderwing_keyboard_matrix_wring.png)

## Faders MF60T
- You can and I suggest you remove the plastic cover over the 4 pins opposite the motor.
- Its a lot easier to bend the GND pin one direction and the 3.3v pin the other so you can use the solid copper non insulated wire to create a bus bar the same as you will for the keyboard matrix.
- Use heat shrink on any exposed copper.
- Even with the single bus bar I suggest you wire in more than one contact point to the GND and VCC, you can solder in more XH connectors into the power rails, I think I used 2 points for each bus bar.
- [Faders MF60T diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/fader_MF60T_pinout.png)


# Top plate
**Top plate wiring considerations**
- Wiring
    - Leave service slack in all wires coming off of the top plate
    - I suggest at least an extra 25cm from the edge of the top plate where you would zip tie them off.
- Diagrams Coming soon...

# Power distribution 
**I do not currently have a diagram for power**
- The center stand offs are spaced to fit the smaller electro cookie prototype board, this was my plan originally but opted to use the below mentioned board to have some more space for connectors and a fuse, you may want to use the electro cookie board for the input and DCtoDC and opt for less connectors on the power board and just run the power to the rails and jump from there, I should have done this.
- I used a 7x3cm prototype board for housing the power distribution
- I used 3 22 awg wires each for 12v and gnd just to be sure, but it's overkill.
- This is a tough soldering job for as many connectors as we have here but you may want to just route the 12v to one of the motor driver rails and jump out to the next one, same goes for the 12v LEDs. The same can be done for the 3.3v. I like the central location for power but it is not necessary.
- I highly recommend a fuse, 2a has been working fine at the default led brightness (default levels set at 5 and touch at 40, they get way way too bright) and the short bursts the fader motors need.
- I wish I had modeled in a switch on the back, not really sure why I left this out, but feel free to add one, although embedded systems do well with sudden power loss.

# I2c Hub
**No diagram needed for I2c**
- All I2c device wiring is ran together in parallel.
- The I2c hub can be placed in a central location, I used VHB tape to attach it next to the OLED mount, I was not sure which HUB I was going to use so I did not model stand offs for this board.
- The I2c hub will be fed from the Teensy from Pins 18(SDA), 19(SCL), 3v3, and GND.
- The only device that will use the I2c HUB for power is the OLED.
- All I2c devices need to have a strong ground reference. If you experience issues with I2c you can opt to run more GND connections from any board you like to the HUB (you'll notice in my reference photo I added a second GND run from my bottom right GND rail when having strange data arriving on the I2c bus, this turned out to be software related though)