# ATMEGA328MiniMax
<picture><img src="img/ProMini_MiniMax000_pinOut.png" style="border: 4px solid grey"></picture>   
## General information about the module.   
* Each unit has its ADC reference voltage measured and stored in the last two bytes of the EEPROM as an integer value representing millivolts. Measurement performed using a Picotest M3500A.
* The module has the Arduino bootloader `optiboot_m328pb` installed.
* Having the pins along one edge of the module allows for vertical mounting on the target project board.
* This results in significant space savings on the target board.
* It is also very convenient if you need to quickly test something on a breadboard.
<picture><img src="img/DimensionsCompare.png" style="border: 4px solid grey"></picture>   

* Connect a capacitor between the reset pin and ground.   
<picture><img src="img/capacitorToReset.PNG" style="border: 4px solid grey"></picture> 
<picture><img src="img/proMini_MiniMax000.png" style="border: 4px solid grey"></picture>   

## Kicad library.
[KicadLibrary](https://github.com/krzychoooo/KicadLibrary)  
Kicad symbol:   
<picture><img src="img/ATMEGA328MiniMax_KiCad_Sym.PNG" style="border: 4px solid grey"></picture>   

