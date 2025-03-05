# Laboratory Report for Lab 5 of BAE305 Spring 2024 

# Lab 5– The Brain: Microcontrollers

*By: Chloe Osborne and Emily Mallory*

**Submitted 3/05/2025** 

# Introduction/Summary 
Emily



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

> Picture 1; O-scope

> Picture 2; Spark's Kit


# Test Procedures

## Part 1- Blinking an LED 

### Step 1: 


## Part 2-Controlling an LED with a potentiometer

### Step 1: 


## Part 3-Controlling an LED with a photoresistor

### Step 1: 


## Part 4-LED dimmer using PWM

### Step 1: 
 

# Results- Emily

### 1. The results obtained for step 1 of this lab are shown in the table below. 


> Code for Step 1
> Table 1; 


### 2. The results obtained for step 2 of this lab are shown in the table below. 


> Code for Step 2
> Table 2;  


### 3. The results obtained for step 3 of this lab are shown in the table below. 

> Code for Step 3
> Table 3;  

### 4. The results obtained for step 4 of this lab are shown below. 


> Code for Step 4
> Table 4; 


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

# Conclusion- Emily

