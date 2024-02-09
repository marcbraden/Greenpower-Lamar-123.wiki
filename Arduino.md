# Speedometer Coding

The following code will all work to some extent to measure the time between magnet detections.  The main problem is finding a way to not count a detection until after the magnet comes around again.  Without taking care of this problem, the detect keeps detecting the magnet multiple times until it has completely gone by.
* Using [hardware interrupt](https://github.com/marcbraden/Greenpower-Lamar-123/tree/main/Speedometer_code)
* Using [readDigital and logic](https://github.com/marcbraden/Greenpower-Lamar-123/tree/main/Speedometer_no_interrupt_no_delay)
* Using [readDigital and delay](https://github.com/marcbraden/Greenpower-Lamar-123/tree/main/Speedometer_no_interrupt)
* Using [a countdown timer](https://github.com/marcbraden/Greenpower-Lamar-123/tree/main/speedometer_no_interrupt_using_timer)


# Battery Voltage Measurement


# Battery Current Measurement

# Neopixel Control

# LCD Display