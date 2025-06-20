# Top Plate wiring
## Encoders
### Prepare
 - Prepare the encoder mount by installing the heat set inserts into the mount, it is designed so that the M3 screws will screw into the insert opposite the side they are pressed in, this will eliminate the chance that they pull out when we torque down the mount.

- Each encoder will have mounting pins on the bottom, grab a pair of flush or side cutters and bend the pins outwards a little and cut them so that the bottom of the encoder will sit flush against the encoder mount.

- Install 10 encoders into their mounting locations.
  - There are 3 pins on one side of the encoder and 2 on the other, the side with 2 pins should be facing down toward the faders. The 3 pins should be facing the top.

- Insert a M3x25 screw into each location on the top plate and screw the mount down, ensure that all encoders are in the correct orientation.



### Wiring Encoder Pins
***
**Looking from the back with the 3 pins facing up the pins are** **`Pin 2 | GND | Pin 1`**

![encoder_close](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/top_plate/encoder_close_1.jpg)

### Ground Bus bar


1. Cut a section of bare copper wire the length of the 10 encoder mount.
2. Bend each center pin up a little.
3. Use helping hands to hold the Top Plate up.
4. Add flux to each pin and then tin each pin with solder.
5. Measure out where the first GND pin will meet the copper wire and add some flux and tin the copper wire.
6. With a glove on or using another helping hand align the bare copper wire with the encoders, solder the first GND to the copper wire, the copper wire will get very hot very quickly so be careful.
7. Cut some heat shrink the length from GND pin to the next GND pin and slide it on.
8. Repeat this process while keeping the bare wire as straight as possible.
9. Once finished with the bus bar cut excess bare wire if needed.

**Finished bus bar**
![encoder_close_2](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/top_plate/encoder_close_2.jpg)


### Encoder Wiring
[Encoder slave wiring diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/evofaderwing_encoder_slave_wiring.png)

- Starting from the top right of the Top Plate we will wire each 2 pins of the encoder data lines. all encoder wiring should exit the left of the Top Plate so when turned over they are just above the encoder slaves.

- The extra length of wire should be about as long as the height of the top plate for installation, if you didn't mess up like me and use too large of wire with silicone jackets you can get away with using more length than that for even easier installation.

![encoder_wire_length](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/top_plate/top_plate_wire_length.jpg)

- You are going to measure out each run from the encoder pin to the end of the encoder mount and then add the desired extra service length to the wire.
- Solder the wire onto the pin and add heat shrink if you want.

> Tip: Use as many different colors as you can and keep track of the current XH connector you are wiring for, once you have the number of wires to complete a connector, clean the wires up and cut them all at once nice and flush then crimp and add connector, use a sharpie to label the connector. Use the [Encoder slave wiring diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/evofaderwing_encoder_slave_wiring.png) for refrence.

![encoder_top_plate_all](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/top_plate/top_plate_all.jpg)

- Make sure after soldering and routing the wires that all pins and bus bars are as flat against the encoder as possible, this will make closing the top plate easier.
- We are not using the switch on the encoders for this build so you do not have to solder the 2 pin side, keep it as flush against the encoder as you can.


## Faders
- Coming soon...
