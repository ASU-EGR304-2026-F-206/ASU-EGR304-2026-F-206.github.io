---
title: Team Block Diagram
---

## Introduction
As Team 206, we designed an automated pet feeder that not only dispenses food but also monitors the food level and alerts the user with LEDs and a speaker. Our system is split into three subsystems controlled by their own microchips

**Justin Gonzalez - Sensors and User Input:** _Uses three photoresistors which detect food level, two buttons for user input, and three status LEDs._,

**AJ Bowers - Motor control:** _Drives the motor that will rotate the part that dispenses the food._,

**Donovan Belt - Audio:** _Uses an audio amplifier driving the speaker to play a chime for feeding._

The boards are connected so that AJ's board is the main hub in the middle, allowing Justin and Donovan boards to connect through an 8-pin ribbon cable, while reserving all pin 8s for ground. Each ribbon cable pin connects to the microcontroller, so all subsystem communication goes through it instead of being wired directly to the sensors or actuators.

## Team Block Diagram

<img width="1992" height="760" alt="image" src="https://github.com/user-attachments/assets/f011937a-c2a7-43e9-889e-0ae1b3341cdd" />


Figure 1: Image of the team's block diagram

[Link to Team Block Diagram .drawio](https://drive.google.com/file/d/1Mx9VroMIKU4P2QoKEfkzI6bq_MwS5psE/view?usp=sharing)

[Team Block Diagram Zip](Appendix/Team_Block_Diagram_304.zip.zip)

## Block Diagram Decision-Making Process

Our team decided to split the block diagram into three subsystems based on the main function of our automated pet feeder: sensors and user input, motor control and audio. This allowed each team member to focus on designing and testing their own subsystem before connecting all three boards together. We decided to use AJ's board as the main hub because the motor control subsystem is responsible for dispensing food and communicating with the audio subsystem. This structure supports our product requirements by incorporating food-level detection, food dispensing, and audible notification. Each subsystem has its own microcontroller, allowing communication between the boards through dedicated digital signals. 

## Team Connection

### Connector between Justin and AJ

|**Pin**   |**From**  | **To**   | **Type** |**Description**|
|----------|----------|----------|----------|----------|
|1|-|-|-|not used|
|2|-|-|-|not used|
|3|Justin (RB2)|AJ (RF5)|0V / 5V Digital| Spare digital signal |
|4|Justin (RC2)|AJ (RF4)|0V / 5V Digital|Send fill signal from when empty is exposed until top sensor is covered |
|5|Justin (RC3)|AJ (RF6)|0V / 5V Digital| Spare digital signal|
|6|-|-|-|not used|
|7|-|-|-|not used|
|8|Ground|Ground|Ground|Ground|

### Connector between AJ and Donovan

| Pin | From | To | Type | Description |
|-----|------|----|------|-------------|
| 1 | AJ (RC1) | Donovan (RB0) | 0V / 5V Digital | Play feeding chime |
| 2 | AJ (RD3) | Donovan (RB1) | 0V / 5V Digital | Play alert tone |
| 3 | - | - | - | not used |
| 4 | - | - | - | not used |
| 5 | - | - | - | not used |
| 6 | - | - | - | not used |
| 7 | - | - | - | not used |
| 8 | Ground | Ground | Ground | Ground |

## Message Structure

Our team decided to use 0 V and 5 V digital signals to communicate between the three subsystems. We chose this method because it simplified communication and allowed each microcontroller to recognize specific commands through dedicated pins. We also designated pin 8 of each connector as a shared ground to provide a common voltage reference between the boards. In our final prototype, a button presses initiates signal transmission rather than an automated feeding schedule. Justin's subsystem communicates with AJ's motor control subsystem, while AJ's subsystem communicates with Donovan's audio subsystem to trigger the appropriate sound. This message structure allows the three subsystems to work together while keeping communication simple.
<!-- 
![showcase](../image/innovation_showcase_Sp-2025.jpg)  
**Figure 3:** Innovation Showcase Spring '25, where the products were a STEM-themed display demonstrating a single scientific/engineering concept for K-12 students interested in learning about science, technology, engineering, or math. -->

## UML Diagrams

### Activity Diagram

<img width="609" height="1040" alt="image" src="https://github.com/user-attachments/assets/a04077db-8654-4e88-b903-e4ae52b58f98" />

Figure 2: UML activity diagram showing the software operation of the automated pet feeder.

### Sequence Diagram

<img width="500" height="432" alt="image" src="https://github.com/user-attachments/assets/35686f01-4cfb-4cb8-9810-8d7d6e0da921" />

Figure 3: UML sequence diagram showing signal transmission between the three subsystems.

## Top 5 Software Design Changes 

1. Change from automated scheduling to button-controlled feeding: Our original software proposal included an automated feeding schedule. However, we used button-controlled feeding in our final prototype because it let us demonstrate signal transmission and food dispensing more quickly. This also reduced software complexity by eliminating the need for additional buttons and time-setting functions. As shown in Figures 2 and 3, pressing the button initiates the fill signal that activates the motor.

2. Implementation of sensor-controlled motor operation: Rather than programming the motor to dispense a custom amount of food, we decided to focus on communication between the sensor board and the motor control board. We implemented two predetermined food levels using sensors positioned at different heights. This allowed the user to select a desired food level using a button, and the motor would continue dispensing food until the selected sensor was covered. Figure 2 shows how sensor feedback determines when the motor stops dispensing food.

3. Continuous fill signal until the upper sensor is covered: The fill signal remains active while the motor dispenses food. Once the selected upper sensor is covered, the sensor board deactivates the fill signal, notifying the motor control board to stop the motor. Figure 2 shows this process.

4. Communication through dedicated digital signals between microcontrollers: Our team simplified communication between the three subsystems by using dedicated 0 V and 5 V digital signals. This allowed each microcontroller to recognize specific commands without requiring a more complex communication protocol. Each signal was assigned to a specific pin, allowing the sensor readings to be taken locally and digital commands to be transmitted rather than analog signals. Figure 3 shows the communication between the three subsystems.

5. Coordination of the feeding chime with motor operation: Our team connected the audio board directly to the motor control board rather than the sensor board. We made this decision to prevent the feeding chime from playing immediately when the selected upper sensor is covered, since the motor may still be dispensing food. Instead, the motor control board sends a digital signal to the audio board after the motor stops. This ensures the feeding chime plays only after food dispensing is complete, as shown in Figure 3.

