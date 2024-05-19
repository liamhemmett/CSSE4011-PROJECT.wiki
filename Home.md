Transmit camera image via Infrared (IR) link.
Marco Day
Liam Hemmett

# Team Roles
![Team Photo](https://github.com/liamhemmett/CSSE4011-PROJECT/blob/main/images/WIN_20240518_17_15_16_Pro.jpg)
## Liam Hemmett (46976868) - m5Core2 & GUI
Primary responsibilities involve handling the m5Core2 device and the GUI. m5Core2 will use an IR receiver to obtain image data to be then sent to the GUI via MQTT to be viewed by a user. Creating the protocol is a collaborative effort between partners.

## Marco Day (46406235) - nrf52DK Board
Primary responsibilities involve the nRF52840-DK board. Operating the serial camera and parsing its data into packets conforming to the protocol to be sent via IR transmitter will be handled on the nRF52840-DK board. Creating the protocol is a collaborative effort between partners.

# Key Performance Indicator
 - **Image is transmitted in less than 1 minute** - 
Images should be transmitted in a reasonable amount of time to be viewed by the user.
 - **Image retains 90% original pixels** - 
The quality of the image should not be significantly diminished as to obscure important details of the photo.
 - **Less than 10 packets are lost per image** - 
Transmission from IR devices should be consistent with minimum dropouts to ensure integrity. Lost packets could corrupt data if protocols do not have safety measures for such situations.
 - **Transmission can occur at 5m minimum** - 
The image should be able to be transmitted over a reasonable distance to take advantage of the IR communication method.
 - **Current image is displayed to user** - 
The user should be kept up to date with the newest image to ensure utility and responsiveness. 

# System Overview

Three main nodes are in use in the system; Base node (nrf4580-dk), Communications Node (m5Core2), and PC node (Computer GUI).

### Base Node
![Flowchart of base node](https://github.com/liamhemmett/CSSE4011-PROJECT/blob/main/images/nrf_flow.png)

The purpose of this node is to use the camera to take images and send the data over IR. To take an image, a user push button is pressed.

### Communications Node
This node's only purpose is to receive IR signals, and reformat the data to be sent over MQTT to the GUI.

### PC Node
A user GUI is used to receive the image over MQTT and reconstruct the image. The GUI will not be able to control the camera due to the unidirectional IR transmission.

![Block Diagram of System](https://github.com/liamhemmett/CSSE4011-PROJECT/blob/main/images/Block%20Diagram.png)

For IR communications, a custom protocol will be used in place of protocols like NEC. This is due to the large data payloads required for image transmission. To ensure packets are not corrupted during transmission, error correction will be used through hamming encoding. The timing between pulses is the same as the NEC IR Protocol; however, the format of the packets differs. A logical 1 is denoted by a 562.2us burst at 38kHz followed by a 1687us period of no signal. A logical 0 is denoted by a 562.2us burst at 38kHz followed by a 562.2us period of no signal. 

![Communication Protocol](https://github.com/liamhemmett/CSSE4011-PROJECT/blob/main/images/comms_new.png)
![](https://github.com/liamhemmett/CSSE4011-PROJECT/blob/main/images/IR_MSG_FRAME.jpg)
# Sensors
 - Serial camera: Creates up to a 2592×1944 resolution image that can be in the formats RGB/YUV/JPEG.
 - IR sender/receiver: 38kHz and only allows for one-way communication

# Wireless Network Communications
MQTT will be utilised to send data from the m5Core2 to the PC GUI. Communication between the nrf52DK board and the m5Core2 will be done through one way IR communication where the nrf52DK board is the sender and the m5Core2 is the receiver.

# Algorithms
Hamming Encoding - For error checking and correction, hamming encoding will be applied

Time Synchronisation - Using linear regression, the timing will be synchronised to ensure timestamps are accurate

# Equipment
 list of equipment used.
 - nrf4580-dk
 - m5core2
 - IR Transmitter
 - IR Receiver
 - Breadboard
 - Serial Camera

# Progression:
Week 1:
Initial Setup:
Hardware Acquisition: All required hardware components (nRF52840-DK, m5Core2, IR transmitter and receiver, serial camera) were received.
Basic Configuration: Initial configuration and setup of the nRF52840-DK and m5Core2 devices were completed, including basic tests.

Week 2:
Protocol Development:
Custom Protocol Design: Designed a protocol for IR communication, focusing on packet structure and timing synchronization.
Implementation: Developed communication protocol on both the nRF52840-DK and m5Core2 devices.

Week 3:
Testing:
IR transmission: Tested and found inconsistent. Improvements made, However, remains vulnerable to inaccuracies. 
GUI Development:
Design: Designed the user interface for the PC node, focusing on user experience and ease of use.
Implementation: Developed the GUI to receive image data via MQTT, reconstruct the images, and display them in real-time.

# DIKW Pyramid
![image](https://github.com/liamhemmett/CSSE4011-PROJECT/assets/84697367/51f2bf9d-0262-4006-8088-e1bee667b096)

![image](https://github.com/liamhemmett/CSSE4011-PROJECT/assets/84697367/e195f4ac-dcc2-457b-a21d-526d624412b3)

# Results

The KPIs were unfortunately not met for this project. Difficulties were found during testing of IR communication such as faulty sensors and data unintentionally being bit shifted. It was found that packets were often corrupted during transmission possibly due to obstructions, distance, consistent line of sight, and timing issues. A rate of 800 Bytes per second was achieved which potentially allowed a JPG image of 320x240 pixels to be transferred over 12 seconds. This does not account for lost packets.

The camera was also not able to function possibly due to incorrect SPI configuration on the base node. A logic analyzer could be used to further debug this issue; however, it should be noted that when powered on the camera's CLK and MISO pins were consistently high when measured with a multimeter.

Hamming encoding and time synchronization were not able to be implemented due to the aforementioned issues not being resolved.