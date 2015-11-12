The software is implemented on top of a rewritten `HardwareSerial` class that makes use of several included helper classes to extend its capabilities. This class is almost fully compatible with the classical HardwareSerial version provided by the Arduino distribution and hence methods like the `Serial.print()` can be used unchanged.
N.B., the qualifier 'almost' have been added in the previous sentence as the HardwareSerialRS485 class does not support internal buffers larger than 256 bytes. However, the need for a large buffers in a RS485 concurrent multi-drop environment has yet to be demonstrated.

RS485 capabilities are provided by the helper class `RS485serial` allowing one to switch between RS232 and various RS485 based operational modes (full details are given below).

- Collision avoidance is implemented through the assignment of a message priority.
A node will not start transmission before the bus has been idle for a time determined by the priority. Note that the highest priority is given to messages with the lowest priority number.

- Collision detection is implemented by read-verified-write, i.e. all data written is checked on the fly for proper echo-back.
If the software detects a frame error or a data mismatch when the echo character is received, it will disable the RS485 transmission and flag the collision status. The included transaction management will resend the message after the bus is idle again.

The helper class, `MessageFilter`, provides message recognition and address filtering at the interrupt level.
Due to a possible large data traffic between various nodes on the half duplex multi-drop RS485 bus, and given the limited capacity of the internal message buffer of the HardwareSerialRS485 class, there is a risk of message loss due to buffer flooding. This real-time filtering capability reduces this risk by pruning data not intended for the node, leaving the internal message buffer of the HardwareSerialRS485 class fully available for messages that are destined to the node.

It should be noted that message filtering in the presence of high bus occupancy will consume (real time) processing resources of the Atmega/Arduino.
In a future version may, as an option, exploit the hardware addressing capabilities of the Atmega chip (see also future developments).

Finally, a helper class Transaction provides support for message oriented transmission. Under control of this class, a message that fails during transmission, (bus occupancy, collision) will be retried after idle conditions are met. A call to endTransaction() will, if needed wait until the message is transmitted (not including acknowledgment) and report to the caller on the completion status.


* next: [Example Code](example-code)