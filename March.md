# Accomplished #
* Finished soldering of wave shield. 
* We stacked the circuit boards and ensured they worked. 
* Worked on [resume](https://github.com/elisabethpbaca/scotty-repo/blob/master/EmmaNapier.docx) too be submitted to Northrop. 
* analyzed the problems that might occur with stacking the boards. 

# Plan for [[April]] #
* Plan to have speech fully operational with both mic pack and wave shield.  

# To Do Before [[April]] #
* jumper wires. 
* get wave shield operational. 
* finish stacking 

# Needs #
* motor control h bridge
* lighter batter pack
* <strike>SD card</strike>

# Notes #
Arduinos access SD cards using the cards SPI protocol. PCs, Macs, and most consumer devices use the 4-bit parallel SD protocol. A card that functions well on A PC or Mac may not work well on the Arduino.
Most cards have good SPI read performance but cards vary widely in how there SPI hardware interface is implemented. Newer card require very fast rise times for SPI signals. Version 1.0 of the Wave Shield may not work well with these cards. Ladyada's improved Version 1.1 works with almost all SD/SDHC cards.
The default SPI clock rate is 8 Mhz. It may be helpful on Version 1.0 wave shields to reduce this to 4 Mhz. See SdReader::init() for details.
SanDisk cards generally have good performance in the Version 1.0 Wave Shield.
