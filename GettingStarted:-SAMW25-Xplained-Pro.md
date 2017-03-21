**1. Prerequisites**

To learn how to install this module, see [HowTo - Install this module](https://github.com/AtmelUniversityFrance/atmel-samd21-xpro-boardmanagermodule/wiki/HowTo:-Install-this-module).

**2. Prepare the board**

**2.1. Connect USB cable**

Connect a micro USB cable from host computer to the USB Debug port of the kit, as described below:

<img src="https://raw.githubusercontent.com/AtmelUniversityFrance/atmel-samd21-xpro-boardmanagermodule/master/extras/wiki_images/connect_usb_edbg.png" height="30%" width="30%" alt="Connect board to computer" />

**2.2. Burn bootloader**

![Screenshot of burn bootloader](https://github.com/AtmelUniversityFrance/atmel-samd21-xpro-boardmanagermodule/blob/master/extras/wiki_images/burn_bootloader.png)

**2.3. Compile and upload Blink sketch**

Select blink example coming with SAMW25-XPRO package, this will open a new IDE window.

![Screenshot of open blink sketch](https://github.com/AtmelUniversityFrance/atmel-samd21-xpro-boardmanagermodule/blob/master/extras/wiki_images/select_blink_example.png)

Verify and Upload on board the sketch binary. At this point, you should see the board LED blinking.

**3. SAMW25 Xplained Pro Arduino variant pinout**

The onboard LED (LED0) can be used via various constants:
PIN_LED_13, PIN_LED, PIN_LED0, LED_BUILTIN or D2

The onboard push button (SW0) can be used via various constants:
PIN_BUTTON, PIN_SW0 or D3

![SAMW25 Xplained Pro Arduino variant pinout](https://github.com/AtmelUniversityFrance/atmel-samd21-xpro-boardmanagermodule/blob/master/extras/wiki_images/SAMW25_Xplained_Pro_Arduino_pinout.png)


**4. Moving forward**

You can now either select an example from the ones listed in Examples submenu or create your own sketch/application.
