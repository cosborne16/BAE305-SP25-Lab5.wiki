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

### Step 1: Open this website that allows you to download and/or access the software Arduino IDE, https://www.arduino.cc/en/software , connecting your computer to Arduino IDE, selecting Arduino UNO by selecting (Tools>Board>Arduino Uno) and the correct COM port (Tools>Port>COM?)

### Step 2: Use the circuit given from this website (https://docs.arduino.cc/built-in-examples/basics/Blink/) which gives you the code, schematic, and steps to follow. You can access the file to the program to download it to the Arduino by selecting File-> Examples -> Basics -> Blink. 

This program focuses on the LED . The major sections are setting the LED as the output, then creating a loop 

What does this program do? What are the major sections of the computer program and what does each section do? 

![image](https://github.com/user-attachments/assets/3cdd32b1-5131-4868-86ba-c1223a8d841a)

> Picture 3; Circuit 1 built with blinking LED

![image](https://github.com/user-attachments/assets/7f7a547d-5627-4e3b-ba2e-26d6ed277bf9)


> Schematic 1: LED connected in series with 330 ohm resistor. 

## Part 2-Controlling an LED with a potentiometer

### Step 1: Open the sample program Analog Read Serial (Examples>Basics>AnalogReadSerial) and run it on the Arduino.  Do not take apart your previous circuit and connect your potentiometer to power (5V and Ground) with the variable resistance pin connected to A0. This connection is described in the program, the example page at https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/, http://arduino.cc/en/Tutorial/AnalogReadSerialor in the SparkFun Inventor’s kit book. Demonstrate this program operating properly using the serial monitor (Tools>Serial Monitor). Verify that the Baud Rate on the serial monitor is 9600bps. Include the code to control the LED and set the blinking time to the value read from the potentiometer. 

![image](https://github.com/user-attachments/assets/203c130a-7b11-411b-97f2-227a140a4c0f)

> Picture 4; Circuit 2 built with potentiometer with LED


![image](https://github.com/user-attachments/assets/97f4517a-a881-4126-9418-6df643b8c2e7)

> Schematic 2: Potentiometer connected to analog pin 0.



## Part 3-Controlling an LED with a photoresistor

### Step 1: Use the program from part 2 and replace the potentiometer with a photoresistor in series with a 10 kΩ resistor. Connect the 5V pin to the photoresistor, ground to the resistor, and A0 to the node between them. The analog input should be connected to the node between the photodetector and the resistor. Try different objects to block the light on the photoresistor. What are the minimum and maximum analog values you can detect with this circuit? Use an if else statement as shown in the SparkFun Inventor’s kit book to turn on the LED only when the brightness sensed by the photoresistor is low. As a night light would work. 
Syntaxis:  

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

## Part 4-LED dimmer using PWM

### Step 1: Use the circuit from Part 2 with the potentiometer. Change the LED pin to one that is PWM capable. Read the voltage from the potentiometer and map the voltage value,from 0 to 1023, to a value from 0 to 255 using the function map(value, fromLow, fromHigh, toLow, toHigh). Write the mapped value to the LED pin using the function analogWrite(pin, mappedvalue). 
 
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

### Overall  
The results of all five tables above show that 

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
