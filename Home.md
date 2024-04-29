Transmit camera image via Infrared (IR) link.
Marco Day
Liam Hemmett

# Team Roles

## Liam Hemmett (46976868) - m5Core2 & GUI
Primary responsibilities involve handling the m5Core2 device and the GUI. m5Core2 will use an IR receiver to obtain image data to be then sent to the GUI via MQTT to be viewed by a user. Creating the protocol is a collaborative effort between partners.

## Marco Day (46406235) - nrf52DK Board
Primary responsibilities involve the nRF52840-DK board. Operating the serial camera and parsing its data into packets conforming to the protocol to be sent via IR transmitter will be handled on the nRF52840-DK board. Creating the protocol is a collaborative effort between partners.

# Key Performance Indicator
 - Image is transmitted in less than 10 seconds
 - Image retains 90% original pixels
 - Less than 10 packets are lost per image
 - Transmission can occur at 5m minimum
 - Current image is displayed to user

# System Overview
![Block Diagram of System](https://github.com/liamhemmett/CSSE4011-PROJECT/blob/main/images/Block%20Diagram.png)
![Communication Protocol](https://github.com/liamhemmett/CSSE4011-PROJECT/blob/main/images/comms.png)
# Sensors
 - Serial camera
 - IR sender/receiver

# Wireless Network Communications
MQTT will be utilised to send data from the m5Core2 to the PC GUI. Communication between the nrf52DK board and the m5Core2 will be done through one way IR communication where the nrf52DK board is the sender and the m5Core2 is the receiver.

# Algorithms

# DIKW Pyramid

![image](https://github.com/liamhemmett/CSSE4011-PROJECT/assets/84697367/e195f4ac-dcc2-457b-a21d-526d624412b3)
