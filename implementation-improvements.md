### Implementation improvements

Apart from the various todo comments embedded in the current software, there are a few more global developments that are discussed here.



**_RS485 as static class variable of HardwareSerialRS485_** (private development notes): Currently the HardwareSerialRS485 class subclasses the RS485serial class that is passed as a template parameter. On the one hand, this makes the public methods of the RS485serial class readily available to the users of the HardwareSerialRS485 class, most notably, the method to control the RS communication mode. On the other hand, the RS485serial object is, in this configuration, an instance field and not a class (aka static) field. Because of this the interrupt handlers of the HardwareSerialRS485 need to be instance methods and not class methods.

In case RS485serial class is implemented as a static field in the HardwareSerialRS485 class, then the later should provide ‘relay’ methods to give access to the control method of the RS485serial class.

Related to this, the linking of interrupt vectors and friendship declarations may become simpler. To be investigated: the option to dynamically link the interrupt handlers to the interrupt vectors. Should the interrupt vectors be hooked to interrupt handlers in the USART classes, which can be relayed to the static methods of HardwareSerialRS485. Option to use the now available static pointer to the instantiated *singleton* object. Should this pointer be moved to the USART class?

**_USART class definitions:_** Test for completeness of all hardware configurations.

### New developments

This subsection describes new development in relation to this project.

**_Non-blocking endTransaction() method:_** A non-blocking version of endTransaction() that can be polled to check for the message completion. A simple version will do one retry attempt per call of this method. A deluxe version will do some timer interrupt scheduling.

**_Improvement of collision avoidance:_** Currently, bus occupancy is detected after the transmission of the first character is completed. Using a level change interrupt, the bus occupancy can be detected as soon as the start bit of the first data item is transmitted onto the bus. To avoid excessive resource usage, the level change interrupt will be activated only for a short period (i.e. the duration of frame transmission) prior to the message transmission.
Such an option will reduce the likelihood for collisions; Furthermore, this opens the option to reduce the enforced priority based idle time (factor 2 or 4) as this idle time may then be based on fractional frame transmissions.

Note: if pin IPC1 is unused, one could connect IPC1 with RD and produce a snapshot of timer1 each time a level change occurs without the use of an interrupt handler.

**_Hardware implemented address filter:_** The current implementation reads all character transmitted on the bus to filter the messages that correspond to its addresses. In case of high bus occupancy, this implies a loss of processing resources for this filtering. A future implementation will (by option) use the capability of the Atmega to recognize special 9-bit address frames on the bus. However, this option can only be used if all devices on the RS485 bus, including the host devices, implement this protocol. Bus idle detection will become more complex to implement as all transmissions are filtered out. However, this may be solved by using an end message address frame. In this case the address frames can simultaneously take the function of start- and end-message delimiters.

**_Implementation of collision and filter inside RS485 – USB device:_** The current RS485 host interfaces (FTDI chip, Sparkfun), provides poor support for collision detection and collision avoidance. In essence, the host application does not have immediate knowledge of the bus occupancy, which makes collision avoidance at the character level impossible. The FTDIchip converter provides some options for collision detection as the chip can be configures in local read back mode. The host software can check whether the messages read back, match the expected echo of the messages sent. The Sparkfun BOB-09822 breakout board (based on the same FT232 chip from FTDIchip), however, does not provide individual control of the enable lines TE and RE* as these two lines are connected together in hardware. This makes collision detection impossible without modification of the hardware.

An adaptation of the local firmware in the FTDI interface could be considered. However, FTDI does not provide off-hand support for modifying the local firmware. Moreover, the adaptation of this firmware is most likely not an easy task.

The preferred solution is to make a new interface/gateway based on an Arduino Micro (which deploys the Atmega32U4 chip) in conjunction with an RS485 transceiver. The current software can be used to implement a USB - RS485 converter with collision detection and collision avoidance. A second option is to use the Atmega16U2 chip. The same chip is also used on the Arduino boards for the USB interface. The source of the firmware is available; however, the adaptation of this software is most likely more complex. Also the hardware implementation will be more complex to realize.

**_Supervisor communication application:_** A host supervisor communication application, running on Android, which can interact with the slaves and record the full network traffic, will be published as an independent project. **_A first version is available in the example sketch RS485_USB_**
