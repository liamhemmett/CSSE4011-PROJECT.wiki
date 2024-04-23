Transmit camera image via Infrared (IR) link.
Marco Day
Liam Hemmett


# Key Performance Indicator
 - Image is transmitted in less than n seconds
 - Image retains n% original pixels
 - Less than n packets are lost per image
 - Transmission can occur at 5m minimum
 - Current image is displayed to user

# System Overview

# Sensors
 - Serial camera
 - IR sender/receiver

# Wireless Network Communications
MQTT will be utilised to send data from the m5Core2 to the PC GUI. Communication between the nrf52DK board and the m5Core2 will be done through one way IR communication where the nrf52DK board is the sender and the m5Core2 is the receiver.

# Algorithms

# DIKW Pyramid

