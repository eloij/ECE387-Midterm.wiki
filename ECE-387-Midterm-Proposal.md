## **Proposal**
For my midterm project, I plan to connect two different microcontrollers (one Arduino UNO and one Arduino Mega) using Bluetooth, this should be done in a way that permits the communication on both sides. To show this, the Arduino UNO will use the ADC port to verify the voltage in one potentiometer, and it will transmit this values through the Bluetooth to the Arduino Mega. The second then will display the value received in an LCD screen. A push-button will be connected to the Arduino Mega, and once pressed, a signal will be transmitted through Bluetooth to the Arduino UNO, and this one will cut the energy on the potentiometer using a transistor.


## **Components:**
* Ono HC-05 Wireless Bluetooth Host Serial Transceiver;
* Ono HC-06 Wireless Bluetooth Host Serial Transceiver;
* One SainSmart LCD Module (20x4);
* One Arduino UNO R3 Board Module;
* One Arduino Ximico Mega 2560 R3;
* One Potentiometer of 5k Ohms;
* One Resistor of 300 Ohms;
* One Breadboard;
* Jumpers;

## **Requirements:**
1. Functional:
    a. The Arduino UNO R3 Board should acquire the voltage on the potentiometer.
    b. The Arduino UNO R3 BOard should use the HC-05 Wireless Bluetooth Transceiver to transmit the value of the voltage found;
    c. The Arduino Mega 2560 should use another HC-05 Wireless Bluetooth Transceiver to receive a value;
    d. The Arduino Mega 2560 should print the value received in the SainSmart LDC Module;
    e. The Arduino Mega 2560 should verify the state of one push-button (state LOW means the button is pressed);
    f. The Arduino Mega 2560 should send the state of the push-button through the HC-05 Wireless Bluetooth Transceiver;
    g. The Arduino UNO should receive the state through the HC-05 Wireless Bluetooth Transceiver;
    h. If the state is LOW the Arduino UNO should change the state of one of its digital ports to make the transistor cut the energy of the potentiometer.