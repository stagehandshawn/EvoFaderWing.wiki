# Welcome to the EvoFaderWing wiki!

This is a work in progress, I will be working on a build guide as I have time, below you will find the bill of materials.

[[Bill of materials]]

## Some caution to beginners that want to build this before full instructions are avaliabe
  - When the teensy 4.1 is powered externally and you want to plug in the usbc for serial output and uploading **you MUST NOT connect the power (vcc) connection on the usbc breakout board**. This can/will back-feed the usb and you will not have a good time. Common GND is critical though.
  - Always use caution when working with power even at low voltages, if you don't know look it up.

I am not responsible for any damage that may occur from incorrect wiring.

## Debugging
  - Serial debugging is available by uncommenting `-DDEBUG` in the `platformio.ini`, serial debug is slow and it will cause jitter in the fader movement, the debug output will display on the OLED but it is near impossible to read, and is mainly there to report current IP.
  - Use a serial monitor for verbose output processing/setup of systems.
  - Not all debug output is enabled extremely verbose outputs have been commented out but are still available.

## Web GUI
  - There is a web gui available for network and system settings.
  - Fader PWM and fader precision can be changed from Fader Settings.
  - Fader calibration is important as not all will report the same Max and Min values, if fader calibration is not complete it will default to full range, it is important to calibrate faders, and recalibrate after any changes.
  - Touch calibration will reset on boot up and during fader calibration, do not touch faders when calibrating, the current default settings have worked well for me.
  - The stats page can be useful when wanting to know if your faders are working/wired correctly it will display current, scaled, max and min values.