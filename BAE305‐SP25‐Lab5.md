# Laboratory Report for Lab 5 of BAE305 Spring 2024 

# Lab 5– The Brain: Microcontrollers

*By: Chloe Osborne and Emily Mallory*

**Submitted 3/05/2025** 

# Introduction/Summary

In this lab, we will explore the basics of microcontrollers using the Arduino coding platform, specifically the RedBoard from the SparkFun inventor’s kit and the Arduino IDE software. The goal of this lab is to understand how microcontrollers work by interacting with components like LEDs and sensors. We start by making an LED blink, then progress to controlling the LED brightness using different inputs such as a potentiometer and a photoresistor. We also gain experience with key concepts like Pulse Width Modulation (PWM), analog-to-digital signal conversion, and how to read sensor data. By the end of the lab, we should have a deeper understanding of microcontroller programming and how to build simple electronic circuits.



# Materials/Testing Equipment 

• A 330Ω resistor

• An oscilloscope

• A Computer running Arduino IDE

• SparkFun Inventor’s kit

* RedBoard

* Photoresistor 

* An LED

* A 10 kΩ potentiometers

* A momentary button

* Resistors: 10 kΩ

![image](https://github.com/user-attachments/assets/1f74893d-5fb0-4032-b2cf-b4cddf075ef2)

> Picture 1; O-scope

![image](https://github.com/user-attachments/assets/63e056bf-2ae1-460f-bbff-4db061ddb43e)

> Picture 2; Spark's Kit


# Test Procedures

## Part 1- Blinking an LED 

**Step 1:** Open this website that allows you to download and/or access the software Arduino IDE, https://www.arduino.cc/en/software , connecting your computer to Arduino IDE, selecting Arduino UNO by selecting Tools -> Board -> Arduino Uno and the correct COM port Tools -> Port -> COM.

**Step 2:** Use the circuit given from this website (https://docs.arduino.cc/built-in-examples/basics/Blink/) which gives you the code, schematic, and steps to follow. You can access the file to the program to download it to the Arduino by selecting File-> Examples -> Basics -> Blink. 

**Step 3:** This program is made to have the LED as the output, creating a loop that has the LED on HIGH, which is at top of the voltage, then having a 1 second delay and then having LED go LOW, which is off, then again, another 1 second delay. This loop will continue until it is stopped, and this creates the blinking LED. 

![image](https://github.com/user-attachments/assets/3cdd32b1-5131-4868-86ba-c1223a8d841a)

> Picture 3; Circuit 1 built with blinking LED

![image](https://github.com/user-attachments/assets/7f7a547d-5627-4e3b-ba2e-26d6ed277bf9)


> Schematic 1: LED connected in series with 330 ohm resistor. 

## Part 2-Controlling an LED with a potentiometer

**Step 1:** There is a new link- https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/ to follow an additional part to the LED- potentiometer. Keep the same circuit from above, just adding in potentiometer connecting it to 5V, ground, and A0 pin. 

**Step 2:** Using Arduino IDE, you will run this code and then use the Serial Monitor feature by selecting Tools -> Serial Monitor. Make sure your Baud Rate is 9600 bps. This allows you to see the exact numbers the potentiometer is reading, and you will use this number to put in the “set blinking time part” which is: 

Serial.println(sensorValue); 

Note: This number must be between 0-1023 because this is the highest range for Arduino boards at 5V. 

![image](https://github.com/user-attachments/assets/203c130a-7b11-411b-97f2-227a140a4c0f)

> Picture 4; Circuit 2 built with potentiometer with LED


![image](https://github.com/user-attachments/assets/97f4517a-a881-4126-9418-6df643b8c2e7)

> Schematic 2: Potentiometer connected to analog pin 0.



## Part 3-Controlling an LED with a photoresistor

**Step 1:** Using the circuit from part 2, replace the potentiometer with the photoresistor provided. Put a 10 kΩ Ohm resistor in series with this photoresistor connecting 5V to photoresistor, ground to resistor, and A0 to the node between them.  

**Step 2:** To show how the photoresistor reads, use different objects to block it and record the minimum and maximum measurements found.

**Step 3:** Use an if else statement to turn on the LED only when it is at the minimum level you used above. This way it will turn on only when the light is blocked (this showing the lowest value you gathered from step 2), just as a nightlight. You will do this by using Syntaxis: 

if(logic statement){ 

//run if true 

} 

else{ 

//run if false 

} 


![image](https://github.com/user-attachments/assets/e42869e1-5d24-4b98-bf2e-5498f2df5ae6)

> Picture 4; Circuit 3 built with photo resistor to control LED

![image](https://github.com/user-attachments/assets/6506feba-463e-4745-8df2-3db978075ad6)


> Schematic 3: Photoresistor connected in series with a 10 kohm resistor. The photoresistor is connected to 5V and 10 kohm resistor is connected to ground.

## Part 4- LED dimmer using PWM

**Step 1:** Using the circuit created in part 2 with the potentiometer, except adding an LED that is PWN compatible. Just as you did in Step 2, continuously read the voltage reading but this time only from 0-255 and connecting it to the LED. Use these two functions to do so: 

map(value, fromLow, fromHigh, toLow, toHigh)
analogWrite(pin, mappedvalue). 

**Step 2:** Connect the oscilloscope to the LED pin, and observe what happens as the oscilloscope reads the signals of the circuit. 
 
 
![image](https://github.com/user-attachments/assets/3d73901b-c435-4b53-9a4b-dbb1d7f0716c)

> Picture 5; Circuit 2 built with blinking attaching to O-scope

# Results

The following results use many different codes. The codes are setup into 3 different sections: the declarations, setup, and loop. The declarations appear at the top of the sketch, and include constants and object installations. The setup follows the declarations and runs once when the Arduino is powered on or reset. It is mainly used to initialize components. The loop appears after the setup, and runs repeatedly. It contains the main logic that the Arduino follows continuously, such as reading sensor values and making decisions. 

### 1. The results obtained for step 1 of this lab are shown in the code below. 


> 
```cpp
/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the UNO, MEGA and ZERO
  it is attached to digital pin 13, on MKR1000 on pin 6. LED_BUILTIN is set to
  the correct LED pin independent of which board is used.
  If you want to know what pin the on-board LED is connected to on your Arduino
  model, check the Technical Specs of your board at:
  https://www.arduino.cc/en/Main/Products



  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink
*/

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);

}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(10);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(10);                      // wait for a second
}

```

> Code 1: Code above is used to flash an LED which has been wired to our RedBoard with a delay already provided from an example code. This is our first introduction to the delay feature of a code, which pauses the program for a designated amount of time that is specified.


### 2. The results obtained for step 2 of this lab are shown in the code below. 


> 
```cpp
/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/AnalogReadSerial
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability
}

```


> Code 2: This code allowed us to use a potentiometer to read the blinking time values from the LED.


### 3. The results obtained for step 3 of this lab are shown in the code below. 

> 
```cpp
/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/AnalogReadSerial
*/




// the setup routine runs once when you press reset:
void setup() {
   // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() 
 {
  
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability
  delay(sensorValue);

  if(sensorValue<875){digitalWrite(LED_BUILTIN, HIGH);
//run if true
}
else{digitalWrite(LED_BUILTIN, LOW);
//run if false
}

}

```

> Code 3: This code was using a photoresistor to  allow our LED to act as a nightlight. When the value read on the analog from the photoresistor was less than 875, the potentiometer sensed the surrounding area was dark, and the LED turned on, acting as a nightlight.


### 4. The results obtained for step 4 of this lab are shown below. 


> 
```cpp
/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/AnalogReadSerial
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
                        
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  
  int mappedvalue = map(sensorValue, 0, 1023, 0, 255);
  
  map(sensorValue, 0, 1023, 0, 255);
  analogWrite(11, mappedvalue);
  
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability
}

```

> Code 4: This code allowed us to view our results on the oscilloscope when using the potentiometer to affect the LED brightness.
![image](https://github.com/user-attachments/assets/c89fa5d6-fe9c-4bd3-b342-b1217c324d51)

> Picture 6; Oscilloscope showing digital signal of light off and on

### Discussion of Results


Part 1: LED Blinking (Digital Output)
In this part of the lab, we successfully uploaded and ran the Blink program, verifying proper Arduino operation. We learned that decreasing the delay in the Blink program demonstrated longer light times, making the LED appear continuously on at high speeds.

Part 2: Analog Input with Potentiometer
In this part of the lab, we used a potentiometer to control LED blinking by reading analog values and converting them into time delays in code. The serial monitor displayed real-time sensor data, demonstrating how analog signals vary smoothly in comparison to digital signals.

Part 3: Photoresistor for Light Sensing
In this part of the lab, we replaced the potentiometer with a photoresistor, allowing light levels to control LED behavior. We also implemented a true/false statement to turn the LED on in darkness (when the photoresistor read low values) and off in brightness (when the photoresistor read high values), simulating a nightlight.

Part 4: PWM for LED Dimming
In this part of the lab, we used a PWM (Pulse Width Modulation) to control LED brightness based on the potentiometer’s position. We also mapped analog values (0-1023) to PWM output levels (0-255) using the map() function. This allowed us to observe varying duty cycles on an oscilloscope, confirming how PWM replicates analog voltage levels.

# Discussion

### Part 1 Discussion Questions
 
**Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated. What is the value of your delay now? What field may this “persistence of vision” play a greater role in?** 

The value of our delay got down to 12, which was one of the lowest in the class. The "persistence of vision" plays a bigger role by introducing us to the fact that it is still blinking, but just too fast for our eyes to see, leading us to believe it is constantly on.

### Part 2 Discussion Questions

**What is the difference between an analog and a digital signal?** 

Analog signals are infinite and real world, while digital signals are binary between 0 and 1, either on or off, only having one or another form of indicating it is on or off.   

**In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?** 

A few commonly known examples that are analog signals are the sound waves going through phone calls, temperature readings constantly changing, and color- light fractions rather displaying different colors. The two states that can be conveyed by a digital signal are High (1) and Low (0) , which can also dictate on (high, 1) and off (low, 0).

**What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?** 

The SMR, (Serial Monitor Refresh), rate is the of how quickly data will appear on the screen, working directly with the delay number in your code. As you move the potentiometer and increase the resistance (increasing the delay) the SMR rate will be slower. SMR rate will be at a faster rate as you move the potentiometer decreasing the resistance (decreasing the delay number).


### Part 3 Discussion Questions

**Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?** 

The LED does not immediately turn on after blocking and removing the object you are blocking the light from. This is because of that delay in the code making sure the values you have set for the light being on and off are correct. If it did not register that you are in low enough light values from potentiometer values, it would turn on randomly when a hand passes over it, instead of when a dark object is covering it. 

### Part 4 Discussion Questions

**Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.** 

Our observation was that the waves/slope in the oscilloscope would show an increasing digital signal and get to the top, with the LED at its brightest state, then go back to 0 and reset each time you turn this nob.

# Conclusion

In conclusion, this lab provided a hands-on introduction to working with microcontrollers using Arduino. We learned how to program the RedBoard to control basic components like LEDs and how to interact with sensors such as potentiometers and photoresistors. We also experimented with different inputs and techniques like Pulse Width Modulation (PWM). This allowed us to gain a deeper understanding of how microcontrollers process data and control outputs. The lab also helped us understand the importance of both digital and analog signals in electronic systems. Overall, this lab was an important experience in learning how to build and control simple electronic circuits while gaining knowledge of programming microcontrollers.
