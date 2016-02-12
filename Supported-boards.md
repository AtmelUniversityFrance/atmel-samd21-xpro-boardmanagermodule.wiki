This module brings new boards to Arduino IDE:
* Atmel SAMD21-XPRO (with or without WINC1500-XPRO extension)
* Atmel SAMW25-XPRO (this board uses same module as Arduino MKR1000)
* Atmel SAMR21-XPRO (this board allows 802.15.4 communication and mesh network)

Each variant (board definition, in term of Arduino world) provides the according pinmap as close as possible to usual Arduino definitions (Analog, Digital, Serial, Wire, SPI, etc...).

Atmel boards having a user button, named SW0, a specific definition for the pin driving this button has been added to the usual Arduino definitions: PIN_BUTTON, a.k.a. PIN_SW0.