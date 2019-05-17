# Overview

There are 3 processors on the primo and primo mini boards: an esp8266 (providing wifi connectivity), a nordic nrf52832 or nrf52840 cortex-m4 (main processor) and an stm32 (debug interface, IR led). Zephyr will run on the nrf52. The goal is 
providing zephyr with a wireless network interface. Physical communication medium is an spi bus where the esp8266 acts as a master and the nrf52 is a slave. Besides the standard spi wires (clock, miso, mosi, cs), an extra line allows the nrf52 to request attention from the esp8266 (an spi slave cannot initiate a transaction).

