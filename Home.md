The Crowtail- UV Sensor ML8511 is an easy to use ultraviolet light sensor. The MP8511 UV (ultraviolet) Sensor works by outputting an analog signal in relation to amount of UV index as it relates to weather conditions.

![](https://www.elecrow.com/wiki/images/thumb/c/c3/Crowtail-_UV_Sensor.JPG/400px-Crowtail-_UV_Sensor.JPG)

Usage:

The ML8511 sensor is very easy to use. It outputs a analog voltage that is linearly related to the measured UV intensity (mw/cm2). If your microcontroller can do an analog to voltage conversion, then you can detect the level of UV.

1.Hardware connection 

The Crowtail-UV sensor connected to the I port(A4 and A5)of Crowtail-based shield.

![](https://www.elecrow.com/wiki/images/thumb/4/47/UVsensor.jpg/800px-UVsensor.jpg)

2.Grab the following example:

/* 
MP8511 UV Sensor Read Example
The MP8511 UV Sensor outputs an analog signal in relation to the amount of UV light it detects.
This sensor detects 280-390nm light most effectively. This is categorized as part of the UVB (burning rays)
spectrum and most of the UVA (tanning rays) spectrum.
There's lots of good UV radiation reading out there: 
*/
//Hardware pin definitions
int UVOUT = A5; //Output from the sensor
int REF_3V3 = A4; //3.3V power on the Arduino board
void setup()
{
 Serial.begin(9600);
 pinMode(UVOUT, INPUT);
 pinMode(REF_3V3, INPUT);
 Serial.println("MP8511 example");
}
void loop()
{
 int uvLevel = averageAnalogRead(UVOUT);
 int refLevel = averageAnalogRead(REF_3V3);
 //Use the 3.3V power pin as a reference to get a very accurate output value from sensor
 float outputVoltage = 3.3 / refLevel * uvLevel;  
 float uvIntensity = mapfloat(outputVoltage, 0.99, 2.9, 0.0, 15.0);
 Serial.print("MP8511 output: ");
 Serial.print(uvLevel);
 Serial.print(" MP8511 voltage: ");
 Serial.print(outputVoltage);
 Serial.print(" UV Intensity (mW/cm^2): ");
 Serial.print(uvIntensity);  
 Serial.println();  
 delay(100);
}
//Takes an average of readings on a given pin
//Returns the average
int averageAnalogRead(int pinToRead)
{
  byte numberOfReadings = 8;
  unsigned int runningValue = 0; 
  for(int x = 0 ; x < numberOfReadings ; x++)
    runningValue += analogRead(pinToRead);
  runningValue /= numberOfReadings;
  return(runningValue);  
}
//The Arduino Map function but for floats
float mapfloat(float x, float in_min, float in_max, float out_min, float out_max)
{
  return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min;
}

3.Open the Serial Monitor to read the data.

![](https://www.elecrow.com/wiki/images/d/d6/Result1.jpg)
