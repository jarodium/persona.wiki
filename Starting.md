A Persona system can be provided by a small scale computing platform, like two Raspberry Pi's.

The first Raspberry, therefore known as PiWorld, is responsible for interfacing the system to the world.
PiWorld will require all family members to enter their Citizen's e-card ( Cartão do Cidadão ) when:

1. A new family member appears living in the house
2. A family members leave their home to start a new one
3. All family moves into a new address

The above triggers data updates about the family members.

PiWorld will connect to utility services ( power, water, etc ) in order to provide reports of usage, invoices and keep comsumption data. Also, Tax Information for each family members, spending, healthcare information, School and Education facilities, Police and Legal issues. It can also monitor favorite shops for price changes on their products, and could even provide a platform for ordering food delivery, medicine presciptions and delivery from pharmacies nearby. There is too much of applications that this documentation can handle, but the reader will get the gist of it.

The second Pi, therefore know as PiHome, is intented to taking care of the house's internals.
Security sensors, as in movement, smoke, alarm sensors and triple reductant systems to communicate the proper authorities by the flick of a switch, by voice stress recognition or even unkown voice patterns. To avoid false positives on voice pattern recognition, the family should be able to temporary register guests or preset a time when no one other than the family should be asleep. This must have a careful planning.
Home appliances should also communicate with PiHome, but should be able to report any malfunction, so I'm guessing the appliances would have to be developed that way. PiHome should make some tasks automatic like many home automation projects already done, but the communication to PiHome should never come from outside the World. PiWorld is the only one to send requests to PiHome. Securing PiWorld is, therefore, a priority.