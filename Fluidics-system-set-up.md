This protocol consists of steps to assemble the cycler, which consists of two parts: the chip and the pumps. The chip is prepared is prepared by soldering the shield on to an Arduino chip. The pumps are prepared by soldering them to jumper wires. The cycler is then assembled by attaching the pump wires to the terminal blocks on the shield. 
### Materials
|Item	|Source	|Code 
|--|--|--
1x Arduino Uno Rev3	|PiHut	|A000066
1x Adafruit Shield for Arduino v3 Kit	|PiHut	|ADA1438
1x Electric Soldering Iron	|ScrewFix	|40326
1x USB-A to USB-B Cable	|PiHut	|105562
1x 12V 2A Power Supply, 2.1mm Barrel Jack	|PiHut	|106673
4x Peristaltic Liquid Pump 12V DC Power	|PiHut	|ADA1150
Premium Male/Male Jumper Wires	|PiHut	|103192
Tygon® E-3603 Laboratory Tubing	|Cole-Parmer|	

### Shield-Arduino UNO assembly

This section was adapted from [Adafruit](https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/install-headers)

<img width="700" height="700" alt="arduino-uno-rev3" src="https://github.com/user-attachments/assets/9c3bce05-dd59-4eac-9fa4-4748efe56cf4" />

1.	Break apart a 0.1" header from the shield kit (ADA1438) into 6, 8 and 10-pin long pieces.

<img width="600" height="450" alt="sheild kit" src="https://github.com/user-attachments/assets/b839d52e-cead-4f87-a829-0b2a21d16323" />

2.	Slip the long ends of the pins into the headers of the Arduino.

<img width="640" height="480" alt="adafruit_products_headerplace_edited" src="https://github.com/user-attachments/assets/04ca4f4b-6450-41f3-b7c6-a937bc523424" />

3.	Place the assembled shield on top of the Arduino so that all the short parts of the header are sticking through the outer set of pads.
> Picture of the shield here is simplified. The shield from the kit would have all the terminal blocks attached to it.

<img width="640" height="480" alt="2_adafruit_products_shieldplace" src="https://github.com/user-attachments/assets/f7217c25-4498-4576-a0e6-97ffb6e1019c" />

4.	Solder each one of the pins into the shield to make a secure connection.

<img width="640" height="480" alt="3_adafruit_products_solder1_edited" src="https://github.com/user-attachments/assets/2bc5bc88-70d3-4df6-ac48-f72ebf4b7575" />

That's it, you are now ready to add the pumps!

### Pump assembly

1.	Strip one end of two jumper wires to expose the metal centre.
<img width="200" height="200" alt="exposed wire" src="https://github.com/user-attachments/assets/93915243-067d-45e7-859e-3c225f06f7f9" />


2.	Solder the exposed end of each of the wires to one terminal of Pump1. 
<img width="200" height="200" alt="pump" src="https://github.com/user-attachments/assets/6c13bc41-ceb0-4abd-8a16-097c4facb86b" />

<img width="200" height="200" alt="pump_wired" src="https://github.com/user-attachments/assets/d221d176-2854-4984-b20e-6b2c463ddffc" />

3.	Insert the other ends of the wires in the M1 terminal of the shield, noting the polarity of the connections. Using a screwdriver, secure the connection by screwing the wire in place.

<img width="300" height="300" alt="arduino-wired" src="https://github.com/user-attachments/assets/75584159-1fd7-4aff-8e6a-a9ce159071bd" />

4.	Repeat the process for Pump2, Pump3 and Pump4, inserting the wires in the M2, M3 and M4 terminals of the shield, respectively. 
<img width="670" height="450" alt="Final_outline" src="https://github.com/user-attachments/assets/1a282b29-6084-4842-be00-d07dfd2956e0" />

5.	Attach the power jumper, as well as the power and USB-B cables in place, as shown above.
6.	Remove the tubes that come with the pump, and insert an equal length of tube in the white connector of the pump

### Software installation
This section contains code adapted from NanoJ-Fluidics GUI and enables users to install and operate the pump control software from within the NIS software as a macro. For other options please refer to the NanoJ-Fluidics GUI page. 
1.	Install the [Arduino IDE](https://www.arduino.cc/en/Main/Software) 
2.	Install the [Adafruit Motorshield Library](https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/install-software) through the Arduino IDE user interface
3.	To operate the pumps, download the “1_Pump_Control_Software.mac” found [here](https://github.com/alkhalidis/CYCLOPS/tree/main/Cyclic%20Imaging) and place it in the Macro folder of the NIS system. This is commonly located in “C:\Program Files\Nikon\Shared\Macros” but user specific system may be different. Alternatively, open the “1_Pump_Control_Software.mac” file as a text document, select all and copy, then go to the “Macro” tab within the NIS software, select “New”, paste the code and save it as “1_Pump_Control_Software.mac”.
4.	Repeat step 3 for the “2_PreImage.mac and “3_PostImage.mac” files found in the same GitHub directory. 

