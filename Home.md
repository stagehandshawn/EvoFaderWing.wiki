# Welcome to the EvoFaderWing wiki!

<table width="100%">
  <tr>
    <td width="70%">
      <table width="100%">
        <tr>
          <td align="left">
            <strong>Author:</strong> ShawnR
          </td>
          <td align="right">
            <strong>Contact:</strong> <a href="mailto:stagehandshawn@gmail.com">stagehandshawn@gmail.com</a>
          </td>
        </tr>
      </table>
<br><blockquote>
        <strong>Note:</strong> This Guide is a work in progress but EvoFaderWing is fully functional. I continue to work on the repo as time permits.
      </blockquote>
    </td>
    <td width="30%" align="right" valign="top">
      <img src="https://raw.githubusercontent.com/stagehandshawn/EvoFaderWing/main/docs/gallery/faderwing_top1.png" alt="faderwing" width="350">
    </td>
  </tr>
</table>


- ### [[Bill of materials]]
- ### [[Wiring Diagrams]]
- ### [[Top Plate Wiring]]
- ### [[Assembly]]

---

## Some caution to beginners that want to build this before full instructions are avaliabe
  - When the teensy 4.1 is powered externally and you want to plug in the usbc for serial output and uploading **you MUST NOT connect the power (vcc) connection on the usbc breakout board**. This can/will back-feed the usb and you will not have a good time. Common GND is critical though.
  - Always use caution when working with power even at low voltages, if you don't know look it up.
  - Teensy IO is NOT 5v tolerant you must use 3.3v logic levels, most
I am not responsible for any damage that may occur from incorrect wiring.

## Uploading to Teensy
 - To upload a release to the Teensy 4.1 you will need the [Teensy Loader](https://www.pjrc.com/teensy/loader.html) program 
 - You will need to press the bootloader button to get into the halfkey bootloader to upload the firmware.
    - Note: once the EvoFaderWing firmware is uploaded for the first time you can use the `teensy_auto_upload.py` script (there is also a multi version, you should use this version anytime you have more than one teensy plugged in at the same time, this script will query each teensy for their project name and version and allow you to select the target) to upload compiled binaries to the Teensy without pressing the bootloader button. This is currently only tested on MacOS, there will be a portable version uploaded in the future that will work on windows and I have plans for a platform agnostic version as well, for now if you need assistance open a discussion and I will try to get it released sooner. This script is not required but makes updates a breeze. 
 - [Full instructions on the Teensy can be found here](https://www.pjrc.com/teensy/first_use.html)

## Uploading to Pro Mini ATMega328p 3.3v 8Mhz
 - The version of Pro Mini we are using does not come with a USB to serial chip, to upload firmware to it you will need a USB to TTL device, I recommend the FT232RL which has a genuine FTDI chip.
 - Like the Teensy you will need to press the bootloader button before uploading the firmware, the timing with the Pro Mini is a bit tricker though, you may need to try a few times to get the timing right for the upload to take.

## Debugging
  - Serial debugging is available and can be enabled in the web gui, there are several debug channels you can select for more granular output, serial debug is slow and should be disabled unless actively debugging issues you may have. 
  - Use a serial monitor for verbose output processing/setup of systems.
  - Not all debug output is enabled extremely verbose outputs have been commented out but are still available if you uncomment them and compile.
  - If you have issues with saved settings in the EEPROM you can just modify the `*_EEPROM_SIGNATURE` in `EEPROM.h` and it will not read from EEPROM for those specified settings until defaults are saved.

## Network defaults
  - Pressing key `401` rapidly 5 times after complete boot (after fader chase effect) but before 5 seconds have passed will reset the network to default `DHCP=true` you will see all faders flash red. After a network reset you will need to power cycle for it to take affect.
## System defaults
  - You can reset system settings in the Web Gui.

## Web GUI
  - There is a web gui available for network and system settings.
  - Fader PWM and fader precision can be changed from Fader Settings.
  - Fader calibration is important as not all will report the same Max and Min values, if fader calibration is not complete it will default to full range, it is important to calibrate faders, and recalibrate after any changes.
  - Touch calibration will reset on boot up and during fader calibration, do not touch faders when calibrating, the current default settings have worked well for me.
  - The stats page can be useful when wanting to know if your faders are working/wired correctly it will display current, scaled, max and min values. It will also report any faders that have been disabled from repeatedly failing to reach their setpoint, you can enable them again from this page. 