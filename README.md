Photoresistor 

This project shows how to use a photoresistor (LDR) with an Arduino Uno to control an LED.

 Purpose :
 
Read the light level using an LDR sensor.  
Turn the LED ON when it is dark.  
Turn the LED OFF when it is bright.  

 Components :
 
Arduino Uno  
LED (connected directly to pin 13, without a resistor)  
LDR (photoresistor)  
10kΩ resistor (used with the LDR as a voltage divider)  
Jumper wires  

Circuit :

The LDR and the 10kΩ resistor form a voltage divider.  
One side of LDR → 5V  
Other side of LDR → A0 and one side of the 10kΩ resistor  
Other side of resistor → GND  
The LED is connected directly to pin 13 and
