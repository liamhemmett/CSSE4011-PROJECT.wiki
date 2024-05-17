# Week 9
- Project topic copper 2 was selected
- MQTT was chosen for m5Core2 to GUI communication
- IR communication protocol decided such that channels are sent in order i.e. Pixels in red channel sent, then green, then blue.
- Created folder for zephyr environment and copied useful files from previous pracs

# Week 10
- nrf4580-dk: fixed build issues and reduced proj.conf settings for faster build times
- nrf4580-dk: device tree set up to enable GPIO pins but still does not work and programming LED no longer works
- nrf4580-dk: completed IR code except for hamming encoding

# Week 11
- nrf4580-dk: fixed GPIO code issue so IR sensor now works
- nrf4580-dk: wrote code for SPI but have not been able to get right outputs on console

# Week 12
- nrf4580-dk: attempting to change from GPIO to PWM for testing to see if PWM is needed

