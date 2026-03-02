## Encoders
### Prepare
 - Prepare the encoder mount by installing the heat set inserts into the mount, it is designed so that the M3 screws will screw into the insert opposite the side they are pressed in, this will eliminate the chance that they pull out when we torque down the mount.

- Each encoder will have mounting pins on the bottom, grab a pair of flush or side cutters and bend the pins outwards a little and cut them so that the bottom of the encoder will sit flush against the encoder mount.

- Install 10 encoders into their mounting locations.
  - There are 3 pins on one side of the encoder and 2 on the other, the side with 2 pins should be facing down toward the faders. The 3 pins should be facing the top.

- Insert a M3x20 screw into each location on the top plate and screw the mount down, ensure that all encoders are in the correct orientation.



### Wiring Encoder Pins
***
**Looking from the back with the 3 pins facing up the pins are** **`Pin 2 | GND | Pin 1`**

![encoder_close](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/top_plate/encoder_close_1.jpg)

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
![encoder_close_2](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/top_plate/encoder_close_2.jpg)


### Encoder Wiring
[Encoder slave wiring diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_encoder_slave_wiring.png)

- Starting from the top right of the Top Plate we will wire each 2 pins of the encoder data lines. all encoder wiring should exit the left of the Top Plate so when turned over they are just above the encoder slaves.

- The extra length of wire should be about as long as the height of the top plate for installation, if you didn't mess up like me and use too large of wire with silicone jackets you can get away with using more length than that for even easier installation.

![encoder_wire_length](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/top_plate/top_plate_wire_length.jpg)

- You are going to measure out each run from the encoder pin to the end of the encoder mount and then add the desired extra service length to the wire.
- Solder the wire onto the pin and add heat shrink if you want.

> Tip: Use as many different colors as you can and keep track of the current XH connector you are wiring for, once you have the number of wires to complete a connector, clean the wires up and cut them all at once nice and flush then crimp and add connector, use a sharpie to label the connector. Use the [Encoder slave wiring diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_encoder_slave_wiring.png) for refrence.

![encoder_top_plate_all](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/top_plate/top_plate_all.jpg)

- Make sure after soldering and routing the wires that all pins and bus bars are as flat against the encoder as possible, this will make closing the top plate easier.
- We are not using the switch on the encoders for this build so you do not have to solder the 2 pin side, keep it as flush against the encoder as you can.

## Key plates 
- There are 3 separate key plates, Top, Middle, and Bottom.  
- You can hardwire them all together without connectors if you want but having connectors makes installation and changes much easier.  
- Refer to the [Keyplate Wiring Diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/evofaderwing_keyboard_matrix_wring.png) diagram for wiring in key switches.  

- Completed Top and Middle Key Plates
![keyplate_top](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/keyplate_images/key_plates_top_middle.jpeg)

- Completed Bottom Key Plate
![keyplate_bottom](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/keyplate_images/key_plates_bottom.jpeg)

- All Key Plates Completed
![keyplate_all](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/keyplate_images/all_keyplates.jpeg)

## LEDS
### Diffusion strips
- The diffusion strips should be cut a little longer than the opening they will be placed in, they will compress a little bit and fit better and fill in any gaps.
- The opening on the top for the light to pass through is more narrow than the opening so you can press it hard to the top and it will not pop out.
- Work the diffusion in and keep track of the other side and make sure it looks uniform.

![led_diffusion](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/led_images/led_diffusion.jpg)

### LED Strips
- The led strips need to be cut into 12 led sections, there are spots to cut them every 2 pixels
- Be careful when cutting them that you leave enough of a pad on each side for soldering, the leads are very small so you need a accurate center cut
![led_strips](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/led_images/led_strips.jpg)
   - We will be adding 3 pin connectors between each strip (this is time consuming and a lot of crimps but I could not get the strips to behave while soldered together directly)
- If you have not solder led strips before I suggest looking up best practices on youtube or practicing on some other larger strips, these strips are very small and can be difficult but these tips should help:
    - Use the smallest tip you can that still has enough thermal mass to quickly heat the pad and solder
    - Use leaded solder for an easier time soldering
    - Use thin solder wire (.4mm - .6mm)

- Use tape or puddy to hold the strip to your working surface led side up first (data) then flip and solder the bottom (12v, gnd)
  - Add a small amount of flux on the pad and heat the pad while touching your solder to both the pad and iron at the same time
  - Once the pad is tinned then you should tin the wire (the wire should be stripped about the same length as the pad)
  - Hold the wire flat on your working surface touching the pad and just touch the iron tip quickly and you should have a good bond

- Be careful to keep the wire inside the profile of the LED strip so it will fit into the channel

- Use enough wire so that you will be able to crimp your connectors and tuck them behind the fader motors to keep them out of the way
![led_tucked](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/led_images/led_connectors_tuckedin.jpg)


#### LED Power and data input
-  The first pixel starts at the top of Fader 1, which is the top right location looking from the back. Keep track of the data direction especially when crimping on connectors, the signal flows in one direction only. The led strips are marked with an arrow showing the direction. 
![led_input](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/led_images/led_power_data_in2.jpg)

- I used power injection on the last led strip to keep from any voltage drop causing colors to not mix well, I believe this is overkill especially with 12v LEDS but there are a lot of solder joints and places for voltage drop to take place so better to just inject power at the end
![led_input](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/led_images/led_power_injection.jpg)

#### LED Placment
- ⚠️ WARNING - Add e-tape over the solder connections after placing them so they do not short on the fader bodies, heatshrink is too bulky here, the e-tape will hold them in place while you screw the faders into the body as well
![led_placed](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/led_images/led_strip_placed.jpg)


## Faders
### Fader power and ground rails
> [!NOTE]
> When wiring from the back the fader order will be reversed.
> The left most fader will be fader 10, and the right most fader will be fader 1.

- Refer to the [Fader Wiring Diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/fader_MF60T_pinout.png) for the pinout.
- Remove plastic clip that is surrounding the fader pins.
- You will bend the Faders 3.3v power pins down, and the GND pins up, this will allow you to solder the non insulated copper wire to each pin.
  - Remember to use heat shrink between each solder joint to keep from shorting anything to the power or ground.
- See below
![fader_rail](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/fader_images/fader_power_rail.jpeg)

### Fader Touch and Analog read pins
- Refer to the [Fader Wiring Diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/fader_MF60T_pinout.png) for the pinout.
   - I suggest starting with one jst-xh connector at a time, and completing it, crimping the female pins and inserting them into the connector before moving to the next one, use a sharpie to keep track of which is which as you go.
   - Before crimping the wires you should be pulling them tight enough they are all the same length and cutting the ends off at the shortest wire run so your wires can be properly cleaned.

#### Touch pins
- Touch pin wires need to run from each faders touch pin to the left of the top plate (looking from the back) so that it will line up with the touch sensor board.
- Like all the other runs make sure you allow enough wire for installation and service, each run should be measured from the pin to the edge of the board and add the extra length you will need to make it to the pin headers on the board.
#### Analog Read pins
- The analog read pins will be ran the same way as the touch pins but will exit the right of the top plate (looking from the back) so it will line up with where the analog through pin headers are, on the first motor board.

### Fader motor wiring
- Refer to the [Fader Wiring Diagram](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/fader_MF60T_pinout.png) for the pinout.
   - The fader motor wires will run the same direction as the analog read wires to the right of the top plate (looking from the back)

- See below from complete Top Plate wiring
![complete_top](https://github.com/stagehandshawn/EvoFaderWing/blob/main/docs/images/fader_images/faders_full.jpeg)