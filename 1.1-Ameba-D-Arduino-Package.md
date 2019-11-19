# Ameba D arduino package

## 1. Install board into Arduino IDE
Here is the Github link to install Ameba D board as well as all other necessary tools, example and libraries.

https://github.com/M-ichae-l/Arduino_AmebaD_test/raw/master/Ameba1/release/package_realtek.com_ameba_early_index.json

simply copy this link and paste it to your:

Arduino IDE-> File-> Preference-> Additional Boards Manager URLs

Once done, navigate to your: 

Arduino IDE-> Tools-> Board-> Boards Manager, type in "Ameba" and Enter, select the latest version and install

## 2. Locate your Ameba D package
It is usually located at:

C:\Users\"Your Account Name"\AppData\Local\Arduino15

## 3. The Package
Here you can see three folders,namely "arduino", "builtin", "realtek"
As the original Arduino hardware was developed using the AVR-family of microcontroller made by Atmel back in 1996 and this company was recently acquired by Microchip Technology in 2016, it utilises avr-gcc, a variant of the original gcc toolchain that specialise at compiling C code into bin file for its avr-family microcontrollers, and a variety of other avr developed utilities like avrdude for programming and uploading the bin file into onboard flash.