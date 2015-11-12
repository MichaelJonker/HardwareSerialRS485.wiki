With version V2.0 support has been added for the Atmega32u4 based Leonardo and Micro boards.
In this case RS485 communications is controlled by the Serial1 object. The possibility to switch Serial1 between RS232 or RS485 mode still exists. However, as the Leonardo and Micro do not connect the Rx/Tx pins to an on-board RS232/USB converter, there is no real usage for this switching capability, unless you want to hook up an external RS232/USB interface (e.g. https://store.arduino.cc/product/A000059).

With the Atmega32u4, host communication is provided by an on-chip USB interface. To allow the RS485CommandResponse demo sketch to function identically in an Atmega32u4 environment as in the Atmega328p (UNO) environment, a small HardwareSerialRS485 compatible wrapper class is used that allows switching the Serial communication between RS485 (Serial1, which uses USART1) and the on-board USB interface (using the Serial_ class).

In case reading over RS232 is not required, one IO pin can be spared by leaving the RS485 Receive Enable always active (i.e. connecting RE* with a resistor to ground instead of connecting it to an output pin). In this case you are advised to instantiate the TRxControl template class with the same values for the TxEnable and the RxDisable template parameters. Example: if bit 6 of Port B is used to control the Transmit Enable, then parametrize the TRxControl template class as `TRxControl<'B', 6, 6 >`.


* next: [Message Oriented Transmission](message-oriented-transmission)
