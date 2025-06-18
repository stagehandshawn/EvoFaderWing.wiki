# Wiring diagrams (work in progress)

## Considerations before you begin
- Test fit all boards before soldering
- Make sure you leave room for screwing the boards down.
- Some of them will not have the same number of pin holes available on either side, in this case pre place the connectors and see what works best for you.
- It's a good idea to decide early whether all your connectors will face outward or inward. Whichever you choose, stay consistent throughout the build.
- Test fit all of the XH connectors some are going to be tight with the wire runs.
- You can route wires under the prototype boards if you want, this is what I did for the standby input on the motor drivers.
- Placement in the pictures in the guide are approximate.

- [Reference picture of my build](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/00_Connections.jpg)

## Teensy 4.1 pinout table
- [Teensy 4.1 pin assignments (ai generated from code)](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/pin_assignment.png)

## Motor Drivers
- The headers on the motor drivers are soldered on the top (upside-down) so I could see the silkscreen, so pay attention to the orientation especially if you have different versions.
- Pay attention to the pins as the A and B inputs are not in the same order.
- JST-XH connectors match the standard PCB pin spacing, but when two are placed side by side, the center pin between them becomes inaccessible.
- The first 2 motor drivers are installed on one protoboard to leave room for a 10p XH connector for running the analog input wires from the faders to the teensy to help with installation.
- [Motor Drivers diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/evofaderwing_motor_wiring.png)

## Encoder Slaves
- Keep the serial Rx and TX pins available for uploading firmware and serial debugging just in case.
- You may want to use 90 degree dupont connections for top I2c pins (A4, A5).
- You can place power connectors anywhere on the rail you like.
- If you experience issues with I2c you may want to connect another GND from the problem mcu directly to the I2c hub (everything will share a reference ground but more is better than too few.
- [Encoder Slaves diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/evofaderwing_encoder_slave_wiring.png)

## Faders MF60T
- You can and I suggest you remove the plastic cover over the 4 pins opposite the motor.
- Its a lots easier to bend the GND pin one direction and the 3.3v pin the other so you can use the solid copper non insulated wire to create a bus bar the same as you will for the keyboard matrix.
- Use heat shrink on any exposed copper.
- Even with the single bus bar I suggest you wire in more than one contact point to the GND and VCC, you can solder in more XH connectors into the power rails, I think I used 2 points for each bus bar.
- [Faders MF60T diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/fader_MF60T_pinout.png)

## Keyboard matrix I2c slave and MPR121 touch sensor
- Coming soon...

# Top plate
**Top plate wiring considerations**
- Wiring
    - Leave service slack in all wires coming off of the top plate
    - I suggest at least an extra 25cm from the edge of the top plate where you would zip tie them off.
- Diagrams Coming soon...