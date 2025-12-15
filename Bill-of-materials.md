## Bill of Materials (BOM)

> You will find most of the BOM here. I will add more when I can. You are probably going to need a decent amount of electronic building gear already, like a soldering iron and solder, flux, helping hands, zip ties and general know-how of Arduino-type projects is a big help.

### Main components

- **Teensy 4.1 + Ethernet Kit**  
  - [Amazon Link](https://www.amazon.com/dp/B08RSCFBNF)
- **Teensy 4.1 Breakout Board**  
  - [Amazon Link](https://www.amazon.com/dp/B0BYTHZ6T2)
- **OLED 128x64**  
  - [Amazon Link](https://www.amazon.com/dp/B09C5K91H7)
- **Encoder Knobs**  
  - [Amazon Link](https://www.amazon.com/dp/B0DZTX96NH)
- **LED Diffusion fits inside channel very well**  
  - [Amazon Link](https://www.amazon.com/dp/B07V3QJW1L)
- **Addressable LEDs 2.7mm (cut to 20 12-pixel strips)**  
  - [Amazon Link](https://www.amazon.com/dp/B0DWWTXJBD)
- **Pro Mini ATmega328p 3.3V 8MHz MUST BE 3.3v Logic levels, teensy IO is not 5v tolerant**  
  - [Amazon Link](https://www.amazon.com/dp/B08LNBYLBT)
- **USB to TTL - FT232RL FTDI (I recommend this one, its great) - You will need to use this for programming the Pro Mini AtMega328p, they do not have onboard usb to serial chips**  
  - [Amazon Link](https://www.amazon.com/dp/B08PK5723H)
- **Motor Drivers TB6612FNG X5 each drives 2 motors, not sure about these cheap ones but they have been working fine for me**  
  - [Amazon Link](https://www.amazon.com/dp/B0CBLTFDZ3)
- **Touch Sensor MPR121**
  - [Amazon Link](https://www.amazon.com/dp/B0DPFZ6TQV)
- **Motor Faders MF60T 5pk x2 UPDATED: ALPS RS60N11M9AOF (these are the same faders but with t handle that fit the capacitive Touch knobs! THESE WILL NOT FIT THE CURRENT BUILD, I will need to modify the front panel for these to work, I will work on this when I can, if you want to use these email me or modify the front panel yourself (it will need to be thinner for the t bar to extend enough past the panel for knobs to fit) I mention this because they would be the better fader and fit the knob properly but again they will not currently fit and may not work with the leds placed**  
  - [Amazon Link](https://www.amazon.com/dp/B01DT827IC)
- **Fader knobs - Conductive - Cliff CP343612 - I really like these fader knobs they work well with the touch sensor and look better than the X32 knobs, these are the only ones I have found that work well, all of the ones I have got from Aliexpress have not been touch capable even the ones that say they are. I have added a Cad model for an insert to make them fit the faders. If you use the ALPS RS60N11M9AOF these should fit fine without modification**  
  - [Digikey Link](https://www.digikey.com/en/products/detail/cliff-electronic-components-ltd/CP343612/22032797)
- **Prototype Boards**  
  - [ElectroCookie](https://www.amazon.com/dp/B07ZYNWJ1S)
   - 1 3x7cm prototype board for the power input and 12v to 3.3v conversion
- **USB-C Breakout Board**  
  - [Amazon Link](https://www.amazon.com/dp/B0CB2VFJ54)
- **Encoders 652-PEC12R-4025F-S24 X20, get a few spares these are without detents I think for the next version I'll be using detents if I can find some that are smooth, but it's personal preference.**  
  - [Digikey Link](https://www.digikey.com/en/products/detail/bourns-inc/PEC12R-4025F-S0024/4499646)

### Wire and connectors

- **I/O wire 30awg FEP or silicone (including led data line), I used silicon insulated 24 and 26awg and it was a little hard to close the top plate, this is better but fep can be very hard to strip**  
  - [Amazon Link](https://www.amazon.com/dp/B08DCXCWCF)
- **LED Power wire 26awg FEP - Small insulator fits into channel better**  
  - [Amazon Link](https://www.amazon.com/Teflon-Temperature-Yellow-Colors-Magnet/dp/B08DCF269Q)
- **Power Input 22awg - I had these lying around but you could probably get away with the 26awg, always use caution when picking the correct awg**  
  - [Amazon Link](https://www.amazon.com/dp/B07T4SYVYG)
- **JST-XH Connector Kit - Used for prototype board connections**  
  - [Amazon Link](https://www.amazon.com/dp/B09ZTWCZ3K)
- **JST-XH Connectors (larger sizes are hard to find, if you can find just the connectors get them, used these and removed wires for 10p connectors)**  
  - [Amazon Link](https://www.amazon.com/dp/B0DS2GHWRS)
- **Dupont connectors for I2c connections**  
  - [Amazon Link](https://www.amazon.com/dp/B0B152WRSW)
- **JST-SM connectors for key matrix wiring, these are a little big but easier to crimp, you don't have to use them but I like to be able to disconnect everything especially for a first build, easier to install too**  
  - [Amazon Link](https://www.amazon.com/dp/B07CTKD7P4)
- **JST-PH connectors - I used these for connecting the led strips together because they are smaller, it's hard to find 3R housings by themselves but I had this kit, you may want to use JST-SM easier to find but larger**  
  - [Amazon Link](https://www.amazon.com/dp/B0D4VFXPCY)
- **JST-XH and Dupont Crimper - Works ok for JST-XH, and it's ok with Dupont the crimper in the above kit is much nicer though**  
  - [Amazon Link](https://www.amazon.com/dp/B00YGLKBSK)

### Keyboard

- **Gateron G Pro 3.0 Brown Switches**  
  - [Amazon Link](https://www.amazon.com/dp/B0CF8DWDGF)
- **Keycap of your liking, I used XDA**  
  - [Amazon Link](https://www.amazon.com/dp/B0BWMNZ2QH)
- **Diodes**   
  - [Amazon Link](https://www.amazon.com/dp/B0CKRMK45V)
- **Solid copper wire for matrix no insulation**  
  - [Amazon Link](https://www.amazon.com/dp/B0CNG84DR6)
- **Heatshrink**  
  - Various sizes used throughout project, but very important for not shorting keyboard matrix

### I2C & Power

- **I2C Breakout DFRobot DFR0759**  
  - [Digikey Link](https://www.digikey.com/en/products/detail/dfrobot/DFR0759/13688339)
- **DC to DC Converter DFRobot DFR1015**  
  - [Digikey Link](https://www.digikey.com/en/products/detail/dfrobot/DFR1015/18069278)
- **Power Supply 12v** 
  - You don't need a very high amperage psu I've tested with 3A, but I already had this one  
  - [Amazon Link](https://www.amazon.com/dp/B01D8FLXJU)
   - 1x Female DC barrel connector (don't use cheap plastic ones)  
     - [Amazon Link](https://www.amazon.com/Threaded-Adapter-Connector-Dustproof-lkelyonewy/dp/B091PS6XQ4)
    - 1 Fuse holder and 2 amp fuse (2 amps seems to be holding up fine with the default brightness and motor pwm settings)
### Hardware

- M3 screws, 6mm(stand offs), 8mm(fader mount) , 12mm(top plate) , and 20mm(encoder mount) flat or button-head
- M3 heat-set inserts

### Filament used ABS-GF
- Siraya Tech Fibreheart ABS-GF  
  - [Amazon Link](https://www.amazon.com/dp/B0CSV8XBPV)
  - I've noticed this filament seems to be more brittle than standard ABS due to the glass fibers but I still really like it and it's holding up well. 
  - * This filament requires a hardened steel nozzle
