This article will cover how to add this board manager module into Arduino IDE v1.6.7 and above.

**1. Prerequisites**

**1.1 Arduino IDE**

To use this module, you need Arduino IDE from [Arduino LLC download page](https://www.arduino.cc/en/Main/Software), either in installer or zip format.

**1.2 Hardware**

Second prerequisite is to own an Atmel Xplained Pro board, ie one of:
* [SAM D21 Xplained Pro](http://www.atmel.com/tools/ATSAMD21-XPRO.aspx)
* [SAM R21 Xplained Pro](http://www.atmel.com/tools/ATSAMR21-XPRO.aspx)
* [SAM W25 Xplained Pro](http://www.atmel.com/tools/atsamw25-xpro.aspx)
* [WINC1500 Xplained Pro Start Kit](http://www.atmel.com/tools/atwinc1500-xstk.aspx)

**1.3 Arduino IDE samd core package**

Third prerequisite is the Arduino SAMD package, which will bring the Atmel SAMD core API, the ATMEL SAM devices information and the associated tools ([ARM GCC toolchain](https://launchpad.net/gcc-arm-embedded), [BOSSA](https://github.com/shumatech/BOSSA), [OpenOCD](http://openocd.org/)).

This operation can be done through the Boards Manager from Tools menu:

![Screenshot of Board Manager start](https://github.com/AtmelUniversityFrance/atmel-avr-xmini-boardmanagermodule/blob/master/extras/wiki_images/screenshot_start_board_manager.png)

**2. Bring module reference to IDE**

At the moment (February, 2016), the installation of the module has to be done manually by adding the module json URL https://github.com/AtmelUniversityFrance/atmel-samd21-xpro-boardmanagermodule/releases/download/v0.2.0/package_atmel-samd21-xpro-boardmanagermodule_0.2.0_index.json into Arduino IDE preferences.

You have to copy the URL (link location) using your Internet Browser and then paste it into the corresponding edit box in Files->Preferences:

![Screenshot of adding package to Arduino IDE](https://github.com/AtmelUniversityFrance/atmel-samd21-xpro-boardmanagermodule/blob/master/extras/wiki_images/screenshot_adding_package_to_arduino_ide.png)


**3. Install Atmel SAMD21 Xplained Pro module via Boards Manager**

Everything should be OK now for Board Manager and you can start from Tools menu:

![Screenshot of Board Manager start](https://github.com/AtmelUniversityFrance/atmel-avr-xmini-boardmanagermodule/blob/master/extras/wiki_images/screenshot_start_board_manager.png)

You should find at the end of the list the Atmel SAMD21 Xplained Pro package. Click on install button and wait for end of package download and installation.

**4. Getting Started**

First action is to connect your board to computer using the USB Debug port (usually at top right of the board for Xplained Pros).
Then open Arduino IDE, select your board in Boards Manager and select Atmel EDBG as programmer.
Finally, burn the bootloader through Tools menu.

You can now either select an example from the ones listed in Examples submenu or create your own sketch/application.

**5. Getting Started with WiFi**


**6. What's next?**

You can now play with your board and all existing Arduino examples, libraries, etc...
Once you will be confident with all the offered possibilities, you will be able to make free all your ideas :fireworks:

If you have the chance to have a [FabLab|MakerSpace|HackerSpace] near your location, I push you to plan a visit there.


You will find the Arduino Getting Started guide [here](https://www.arduino.cc/en/Guide/HomePage), some very good tutorials [here](https://www.arduino.cc/en/Tutorial/HomePage) and the Arduino Reference Manual [here]