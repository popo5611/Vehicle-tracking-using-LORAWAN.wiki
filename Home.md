# Welcome to the Vehicle tracking using LOAWAN 

Over here we have given detailed information about our project. All this information is in the form of tasks. Following are the tasks of our project.

#  Task 1

In task 1 we 1st ordered the required components for setting up the project. The order included - 

**2 Assembled Adafruit Feather M0 RFM9x - with Stacking Headers**

**1 ultimate GPS breakout**

**2 lithium-ion batteries**

**1 Multicolored Dupont Wire 40pin Male to Female, 40pin Male to Male, 40pin Female to Female Breadboard Jumper Wires**

# Task 2 

After receiving the order we started setting up the hardware. The Adafruit Feather M0 RFM95 LoRa Radio is a Long-range packet radio transceiver with built-in USB and battery charging. It is powered by the ATSAMD21G18 ARM Cortex M0 processor, clocked at 48 MHz. This chip has 256K of FLASH and 32K of RAM built in it. This chip comes with a built-in USB so it has a USB-to-Serial program & debug capability. ![](https://cdn-learn.adafruit.com/assets/assets/000/032/894/large1024/feather_3178_top_ORIG.jpg?1465414028)

This Feather M0 LoRa Radio uses RFM9x LoRa 868/915 MHz radio module. These radios are not good for transmitting audio or video, but they do work quite well for small data packet transmission when you need more range than 2.4 GHz (BT, BLE, WiFi, ZigBee).

**SX1276 LoRa® based module with SPI interface**

**Packet radio with ready-to-go Arduino libraries**

**Uses the license-free ISM bands (ITU "Europe" @ 433MHz and ITU "Americas" @ 900MHz)**

**+5 to +20 dBm up to 100 mW Power Output Capability (power output selectable in software)** 

**~300uA during full sleep, ~120mA peak during +20dBm transmit, ~40mA during active radio listening.** 

**Simple wire antenna or spot for uFL connector**

![](https://cdn-shop.adafruit.com/970x728/746-11.jpg)

The ultimate GPS breakout is built upon the MTK3339 chipset, a high-quality GPS module that can track up to 22 satellites on 66 channels, has an excellent high-sensitivity receiver (-165 dBm tracking!), and a built-in antenna. It can do up to 10 location updates a second for high speed, high sensitivity logging, or tracking. Power usage is incredibly low, only 20 mA during navigation.

If you want to know more about Adafruit Feather M0 RFM95 LoRa Radio click on the link below 

https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/overview9

If you want to know mnor4e about ultimate GPS breakout click the link below

https://www.adafruit.com/product/746?__hstc%5Cu003d200028081.1bb630f9cde2cb5f07430159d50a3c91.1523836800081.1523836800082.1523836800083.1%5Cu0026__hssc%5Cu003d200028081.1.1523836800084%5Cu0026__hsfp%5Cu003d1773666937&gclid=Cj0KCQjwyZmEBhCpARIsALIzmnJ_HMJp7TFWU9fMHOjym4nu4RJ9Bthb9EUUHSkh5EQHVyUA5Z-saJcaAodxEALw_wcB

# Task 3

In this task, we are going to talk about the coding involved in this project. Before starting the coding part of the project we need to install the Circuit-python mu ide. We have chosen circuit-python mu ide because this IDE supports circuit python and also it is very easy to use. 

Below are the resources which includes sample code and all the libraries which are used in this project. All of these are straightforward approach so that there won't be any difficulty or confusion in completing this project.

Feather M0 RFM9x - More detail documentation around device:- https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/pinouts

Ultimate GPS breakout:- https://learn.adafruit.com/adafruit-ultimate-gps-featherwing/circuitpython-library

Python Code to connect the device to TTN:- https://learn.adafruit.com/using-lorawan-and-the-things-network-with-circuitpython?view=all

An in-depth look into m0 RFM9x page 66,67 for communication in python:- https://www.mouser.com/datasheet/2/737/adafruit-feather-m0-radio-with-lora-radio-module-1395898.pdf

Setting up the MO RFM9x - note this shouldn’t need to be done if version 6.1.0 is still
the latest version out- https://learn.adafruit.com/welcome-to-circuitpython/installing-mu-editor