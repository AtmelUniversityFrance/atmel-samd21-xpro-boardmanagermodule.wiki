This module brings new boards to Arduino IDE:
* [SAM D21 Xplained Pro](http://www.atmel.com/tools/ATSAMD21-XPRO.aspx) (with or without WINC1500-XPRO extension)
* [SAM W25 Xplained Pro](http://www.atmel.com/tools/atsamw25-xpro.aspx) (this board uses same module as Arduino MKR1000)
* [SAM R21 Xplained Pro](http://www.atmel.com/tools/ATSAMR21-XPRO.aspx) (this board allows 802.15.4 communication and mesh network)
* [WINC1500 Xplained Pro Starter Kit](http://www.atmel.com/tools/atwinc1500-xstk.aspx) (kit containing a SAMD21-XPRO + WINC1500 extension)

Each variant (board definition, in term of Arduino world) provides the according pinmap as close as possible to usual Arduino definitions (Analog, Digital, Serial, Wire, SPI, etc...).

Atmel boards having a user button, named SW0, a specific definition for the pin driving this button has been added to the usual Arduino definitions: PIN_BUTTON, a.k.a. PIN_SW0.