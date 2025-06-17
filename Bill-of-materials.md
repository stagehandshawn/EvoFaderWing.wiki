## Bill of Materials (BOM)

You will find most of the BOM here. I will add more when I can. You are probably going to need a decent amount of electronic building gear already, like a soldering iron and solder, wires, and general know-how of Arduino-type projects is a big help.

### Main components

- **Teensy 4.1 + Ethernet Kit**  
  [Amazon Link](https://www.amazon.com/dp/B08RSCFBNF?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Teensy 4.1 Breakout Board**  
  [Amazon Link](https://www.amazon.com/dp/B0BYTHZ6T2?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_4)
- **JST-XH Connector Kit**  
  [Amazon Link](https://www.amazon.com/dp/B09ZTWCZ3K?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **JST-XH Connectors (larger sizes are hard to find, used these and removed wires for 10p connectors)**

  [Amazon Link](https://www.amazon.com/dp/B0DS2GHWRS?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1)
- **OLED 128x64**  
  [Amazon Link](https://www.amazon.com/dp/B09C5K91H7?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Encoder Knobs**  
  [Amazon Link](https://www.amazon.com/dp/B0DZTX96NH?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Power Supply 12v**  
  [Amazon Link](https://www.amazon.com/dp/B01D8FLXJU?ref=ppx_yo2ov_dt_b_fed_asin_title)
  - 1x Female DC barrel connector (don't use cheap plastic ones)
    [Amazon Link](https://www.amazon.com/Threaded-Adapter-Connector-Dustproof-lkelyonewy/dp/B091PS6XQ4/ref=sxin_16_pa_sp_search_thematic_sspa?content-id=amzn1.sym.70fcaece-2dd2-4653-bf00-fb6af1af1b93%3Aamzn1.sym.70fcaece-2dd2-4653-bf00-fb6af1af1b93&crid=Y396DBZFEZIR&cv_ct_cx=dc+barrel+female&keywords=dc+barrel+female&pd_rd_i=B091PS6XQ4&pd_rd_r=65a6d842-3e18-47e6-b340-76715f797b00&pd_rd_w=LZhNI&pd_rd_wg=PFs91&pf_rd_p=70fcaece-2dd2-4653-bf00-fb6af1af1b93&pf_rd_r=SEGVH1FRH4NTFYX33FWZ&qid=1750198945&s=industrial&sbo=RZvfv%2F%2FHxDF%2BO5021pAnSA%3D%3D&sprefix=dc+barrel+femal%2Cindustrial%2C160&sr=1-1-e169343e-09af-4d41-85b1-8335fe8f32d0-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9zZWFyY2hfdGhlbWF0aWM&psc=1)
- **LED Diffusion fits inside channel very well**  
  [Amazon Link](https://www.amazon.com/dp/B07V3QJW1L?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Addressable LEDs 2.7mm (cut to 20 12-pixel strips)**  
  [Amazon Link](https://www.amazon.com/dp/B0DWWTXJBD?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **ATmega328p 3.3V 8MHz MUST BE 3.3v Logic levels, teensy IO is not 5v tolerant**  
  [Amazon Link](https://www.amazon.com/dp/B08LNBYLBT?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Motor Drivers TB6612FNG X5 each drives 2 motors, not sure about these cheep ones but have been working fine for me**  
  [Amazon Link](https://www.amazon.com/dp/B0CBLTFDZ3?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Touch Sensor MPR121**  
  [Amazon Link](https://www.amazon.com/dp/B0DPFZ6TQV?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Motor Faders MF60T 5pk x2**  
  [Amazon Link](https://www.amazon.com/dp/B01DT827IC?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Prototype Boards ElectroCookie**  
  [Amazon Link](https://www.amazon.com/dp/B07ZYNWJ1S?ref=ppx_yo2ov_dt_b_fed_asin_title)
  - 1 3x7cm prototype board for the power input and 12v to 3.3v conversion
  - 1 Fuse holder and 2 amp fuse (2 amps seems to be holding up fine with the default brightness and motor pwm settings)
- **USB-C Breakout Board**  
  [Amazon Link](https://www.amazon.com/dp/B0CB2VFJ54?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Recomened wire for I/O 30awg FEP (including led data line), I used silicon insulated 24 and 26awg and it was a little hard to fit**  
  [Amazon Link](https://www.amazon.com/dp/B08DCXCWCF?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1&th=1)
- **Wire for led power 26awg FEP, I had some lying around and did not use the exact wire**

  [Amazon Link](https://www.amazon.com/Teflon-Temperature-Yellow-Colors-Magnet/dp/B08DCF269Q/ref=sr_1_4?crid=3QR1UBKLZCF4D&dib=eyJ2IjoiMSJ9.75v96qaDGm2FT6cQcs5M57-vFvxEV75RELZGkJAPuZkQsJraJwGvHLnCgadRiGyeGstSvjiY6cSATao5DPgNvUsj5Y8Htls2oKcSM1GS8cb5ymQBqW7UEcUaMcfROrYwJepyZILMfu0Bt-z9V5U4OsbfNsOl1zUMKAh118lB2PtBk_zl2QdmqoSrYZmV7_LyjEA2atk32eYw4tY85zMqlw3B_sxGP30KigruxDNshp8XML4RgRyl72C8fkV04WX8fHnqeRl1cldUEyct4YVpEJZSEQhsv6e52z4sl6TOOAw.cQDaoutFzkcXJIha04XTwSAN4RJbuOfEz8Jj9uMV-t8&dib_tag=se&keywords=26awg%2Bptfe&qid=1750198184&s=industrial&sprefix=26awg%2Bptf%2Cindustrial%2C141&sr=1-4&th=1)
- **Wire I used for power input 22awg I had lying around but you could probably get away with the 26awg, always use caution when picking the correct awg**  
  [Amazon Link](https://www.amazon.com/dp/B07T4SYVYG?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_9&th=1)
- **Encoders 652-PEC12R-4025F-S24 X20, get a few spares**  
  [Digikey Link](https://www.digikey.com/en/products/detail/bourns-inc/PEC12R-4025F-S0024/4499646?gad_source=1&gad_campaignid=20232005509&gbraid=0AAAAADrbLlgqVdBfoRY_hHZgm7QixU3Be&gclid=CjwKCAjwpMTCBhA-EiwA_-MsmTcsG3tqWXfNdT7WlGMK3iA0ZIUw6zOQEMgHIL9SLaQgapfzF7VoLBoCYBIQAvD_BwE&gclsrc=aw.ds)

### Keyboard

- **Gateron G Pro 3.0 Brown Switches**

  [Amazon Link](https://www.amazon.com/dp/B0CF8DWDGF?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1)
- **Keycap of your liking, I used XDA**

  [Amazon Link](https://www.amazon.com/dp/B0BWMNZ2QH?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1)
- **Diodes**  
  [Amazon Link](https://www.amazon.com/dp/B0CKRMK45V?ref=ppx_yo2ov_dt_b_fed_asin_title)
- **Solid copper wire for matrix no insulation**  
  [Amazon Link](https://www.amazon.com/dp/B0CNG84DR6?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_5&th=1)
- **Heatshrink**
  Various sizes used throughout project, but very important for not shorting keyboard matrix

### I2C & Power

- **I2C Breakout DFRobot DFR0759**  
  [Digikey Link](https://www.digikey.com/en/products/detail/dfrobot/DFR0759/13688339?gad_source=1&gad_campaignid=20243136172&gbraid=0AAAAADrbLlgmLn863JaFo9EzBeR3kEUUr&gclid=CjwKCAjwpMTCBhA-EiwA_-MsmWsO3sa-7vPf4Q8vjJtoLFcqpqZPW-klmmYsZ_aPGuwVaY2qr7S44hoC5GIQAvD_BwE&gclsrc=aw.ds)
- **DC to DC Converter DFRobot DFR1015**  
  [Digikey Link](https://www.digikey.com/en/products/detail/dfrobot/DFR1015/18069278?s=N4IgTCBcDaICIDEBKBGADCgrCAugXyA)

### Hardware

- M3 screws, 6mm, 8mm and 12mm, flat or buttonhead
- M3 heatset inserts

### Filament used ABS-GF

[Amazon Link](https://www.amazon.com/dp/B0CSV8XBPV?ref=ppx_yo2ov_dt_b_fed_asin_title)
