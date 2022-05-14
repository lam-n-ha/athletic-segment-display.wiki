# **Welcome to the athletic-segment-display wiki!**

In this wiki page, I will explain what the Athletic Segment Display is and what it does, what it is made of, and how it works. I will also walk you through some of the code and its functionality, talk about some of the issues that propped up while making this project work and how I overcame them.

# **Introduction of the Athletic Segment Display**
![ezgif com-gif-maker](https://user-images.githubusercontent.com/64882818/168406760-af21bccb-43c5-4a6b-a02d-853c8766d18c.gif)

## Background information

The name "Athletic Segment Display" is a combination of "Athletic" and "Seven Segment Display", and the project is a segment display that forms the shape of a person doing exercises.

If you are unfamiliar with the seven-segment display, it is a type of display found in a wide variety of electronic products such as handheld calculators and microwaves that uses a combination of seven segments that can turn on or off to display numbers and sometimes letters.

![7-seg](https://user-images.githubusercontent.com/64882818/168399954-de6f7afd-ad5c-4bfd-a6c7-598cb825ff85.jpg)

A seven segment display

## About the Athletic Segment Display

The Athletic Segment Display works using a mechanical eight segment display in a specific configuration so that it displays a person in various athletic positions. It also includes 3 different modes controllable by a potentiometer, 1024-levels of speed configuration controlled by another potentiometer, and an LCD with information about the current mode and speed.

## About the Mechanical eight segment display

In order to fulfill the specific goals of this project such as being able to configure the position of each segment of the display, A design decision was made to create a mechanical display using eight servo motors.

Each servo shift between 2 positions during operation representing the "ON" and "OFF" of a regular segment, and attach to it is a piece of cardboard that contrast against the background that when faced upward represent "ON" and "OFF" when faced sideway

![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/64882818/168406841-1d82908c-a603-484f-8b36-616ee9fb19aa.gif)

# **Detailed Specification of the project**

This project consists of an Elegoo Mega 2560, 8 servo motors, an LCD, 3 potentiometers (2 if you use an I2C LCD instead, an additional power source (an Arduino Uno connected to a power bank), built on a breadboard with jumper wires and compiled with the Arduino IDE. Note that the diagram below does not include the additional power source or the breadboard.

![image](https://user-images.githubusercontent.com/64882818/168399908-f88d3685-0e3e-4664-8e0d-2af7929d178f.png)
Diagram of the project

## Power design choice and potential improvement:
One of the design challenges of the project is that the Arduino Mega alone does not deliver enough power to reliably power 8 servo motors and an LCD at the same time. When it was attempted, the backlight of the LCD would dim when the Servo motors actuate. A decision was made to connect an Arduino Uno to a power bank and have it power 6 of the 8 servo motors through a different breadboard.
This challenge can also be overcome using a [12V power supply](https://www.amazon.com/gp/product/B07HNL5D56/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B07HNL5D56&linkCode=as2&tag=mklements-20&linkId=f2efb2d09ae9ab22b28717c1f2266038) and a [3-pin supply strip](https://www.amazon.com/gp/product/B00YSYGOHC/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B00YSYGOHC&linkCode=as2&tag=mklements-20&linkId=e676c1a5f4e4999b11b4df998feda1e0) according to [this](https://www.the-diy-life.com/mechanical-7-segment-display-driven-by-an-arduino-mega/) article of a similar project.

## Control design choice
A design choice was made to use 2 potentiometers to control the operation mode and the speed of the device. In particular, the first potentiometer (The one in the middle in the demo, connected to A0) controls the delay in milliseconds between the instances when the servos shift position.
This was made in order to give extensive control to the speed over other options such as buttons, as the analog value of the potentiometer gives 1024 (10 bits) levels of delay with easy control. Two buttons would on the other hand require a press to increment every level.
2 Potentiometers also allow for a much simpler system, as they only require 2 analog inputs. In order to achieve the same functionality using buttons (1 button to cycle between shifts, 2 buttons to change speed) would require one additional pin and the debouncing of the buttons.

# **How the Athletic Segment Display functions**

In principle, during operation, the Athletic Segment Display depending on the mode moves its servo motors to create a certain shape depicting the limbs of a person every 1000 to 2023 milliseconds depending on the speed selected.
Upon plugging in, the position of the Servo motors is reset to "ON", and a "Starting..." text is displayed on the LCD, followed by a countdown from 3. The system begins operating depending on the mode.

## Eight Segment Display
Each servo motor represent 1 bit and shift between 2 positions ON and OFF by rotating 75 degrees back and forth. Two arrays contain the angle number for each servo motor's 2 positions. The content of this array is passed to the servo motors between delay periods

## Mode 1 & 2: Jumping Jack Mode and High Jump Mode
The Jumping Jack Mode mimics real-life jumping jacks mode, where you jump to spread your legs and lift your arms over your head
![image](https://user-images.githubusercontent.com/64882818/168403075-6384ebc4-ec25-4fe6-ae8a-1520b2a31b42.png)
An illustration of jumping jack.

The High Jump mode mimics a person folding their arms down as they jump.

In these modes, an array stores the binary code controlling whether each servo should be turned on or off. As a result, the display oscillate between 2 states.

The two states in Jump Jack mode:
![jack](https://user-images.githubusercontent.com/64882818/168405486-602f772f-0652-41e1-9e47-0899e8059b25.png)

The two states in High Jump mode:
![jump](https://user-images.githubusercontent.com/64882818/168405852-0439c74c-757e-482e-ac47-572faaccb780.png)

## Mode 3: Random Mode
In this mode, the binary code controlling the servo's state is randomized between 0 and 1, leading to the segment display portraying random positions.

However, as the 8 servo motors represent 4 limbs - 2 for each limb - the binary for the 2 servos portraying the same limb adds to 1 so that only 1 of those 2 servos can be on at the same time.

In random mode, 1 & 2, 3 & 4, 5 & 6, 7 & 8 cannot be on at the same time:
![ran](https://user-images.githubusercontent.com/64882818/168406113-3c3f10e1-9af4-49ed-9b8f-fa555570ed60.png)

![image](https://user-images.githubusercontent.com/64882818/168408535-6cf76092-7821-4f6d-a151-af43b191e89f.png)

The code that make sure a limb is not represented by 2 servos at the same time
## Mode Selection
The mode selection is done by reading the analog input of a potentiometer, with 1/3 of the value range dedicated for each mode. The reading is checked and displayed on the LCD after every instance of the loop or every 2 shifts of the servo motors.

## Speed Adjustment
The speed of the display or the delay in milliseconds is calculated by adding the analog value from a potentiometer (0 - 1023) with 1000, leading to a value range between 1000 and 2023 milliseconds.
In order for the input to feel responsive, the speed value is polled and displayed every 10 milliseconds during the delays between servo cycles.

## Special delay function
The abovementioned speed adjustment is done within the delay period through the use of a special delay function, adapted from my [potentiometer calibration library](https://github.com/lam-n-ha/potentiometer_calibration_lib), where the delay value is split into smaller delays of 10 milliseconds, between which code polling the analog value and updating the LCD is executed. While this eliminates the downtime during delay in which no code is run, it adds to the total delay value and a delay function that is not as accurate as the traditional delay() function.

![image](https://user-images.githubusercontent.com/64882818/168408478-15e20fd8-a5e4-41cb-8860-8e974807f3de.png)

The custom delay function takes an integer as argument for delay value in milliseconds

# **Similar Project**
This project is heavily inspired by [this](https://www.the-diy-life.com/mechanical-7-segment-display-driven-by-an-arduino-mega/) project by Michael Klements of a mechanical seven-segment display. I differentiated my project by using the same principle to design a segment display, added user-controllable modes and speed, as well as a random mode.

# **Potential added complexity/improvement**
This project can be improved by adding instructions to rather than simply polling and displaying it, update the speed/delay value inside the delay function and not after every time the servo motors shift. Since the longest possible delay between servo movements is about 2023 milliseconds, I didn't think this was necessary. In addition, even if instructions were added to update the delay value when there is a change to the analog input from the potentiometer, the delay will continue as long as the user turns the potentiometer and might lead to confusion.

The same principle of updating the delay value inside the delay block can be applied to the mode. Even though the mode only changes every 2 servo movements, the mode selected can still be updated and displayed alongside the speed every 10 milliseconds in the delay block so that the user has a better idea of what mode they are choosing, adding to a more responsive experience.

The project can also be expanded by adding more servo motors. Currently, the 4 limbs are represented by 8 bits - 8 servo motors, meaning each limb can only have 1 of 2 positions. If more servo motors were added, each limb will have more flexibility, in addition to other parts of the body such as the neck or waist, leading to the display being able to form more complex human shapes. This will unlock the potential for the Athletic Segment Display to illustrate more complex activities such as running, swimming, yoga, etc...

**[This is a Youtube link to a video of the Athletic Segment Display in action](https://youtu.be/a-q0oREXMFM)**

# **References**
1. https://www.the-diy-life.com/mechanical-7-segment-display-driven-by-an-arduino-mega/
2. https://www.electronics-tutorials.ws/counter/7-segment-display.html
3. https://www.researchgate.net/figure/Sample-of-Jumping-Jacks-Exercise-4_fig1_341734848