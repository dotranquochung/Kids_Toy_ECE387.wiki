# Welcome to the Final Project: Implementing Kids Toy!
### **Course:** ECE 387 - Miami University
### **Author:** Hung Do
## Introduction to the Project
### Project Idea
- By using Arduino Uno Rev 3.0 and various sensors/peripherals, I will implement Google Chrome Dinosaur Game. The difference is that I will implement various ways to play the Chrome Dinosaur Game. By taking used of the sensors/equipment that I current have, I want to make the game much more interesting and interactive.
- I believe Dinosaur Game is attractive and playable for children. It can be implemented in a active way by using EMG Detector (muscle sensor) and Joystick or can be simple using a button.
- **GIF Demo: Dinosaur Game**

![Dino_non-birthday_version](https://user-images.githubusercontent.com/49627097/164121700-14d95ced-508e-4a3d-a9ce-e7057b5c852f.gif)

Source of GIF: [Google Chrome](https://www.blog.google/products/chrome/chrome-dino/)

### Materials and Source
These are the materials needed for the project:
1. x1 Arduino Uno 

![arduino uno](https://user-images.githubusercontent.com/49627097/164114958-17f3f536-48d0-4e21-a120-a3f827a92125.png)
- Price: $22.77
- Source: [Amazon](https://www.amazon.com/Arduino-A000066-ARDUINO-UNO-R3/dp/B008GRTSV6/ref=asc_df_B008GRTSV6/?tag=hyprod-20&linkCode=df0&hvadid=309751315916&hvpos=&hvnetw=g&hvrand=254455390242804977&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-457497319401&psc=1&tag=&ref=&adgrpid=67183599252&hvpone=&hvptwo=&hvadid=309751315916&hvpos=&hvnetw=g&hvrand=254455390242804977&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-457497319401)

2. x1 Bread Board

![breadboard](https://user-images.githubusercontent.com/49627097/164117358-6885c7f4-639b-46b1-8f72-f27ef2c5d14e.png)
- Price: $2.60
- Source: [Amazon](https://www.amazon.com/DEYUE-Solderless-Prototype-Breadboard-Points/dp/B07NVWR495/ref=sr_1_9?crid=SXO5IUNP3FP3&keywords=Breadboard&qid=1650412923&s=electronics&sprefix=breadboard%2Celectronics%2C73&sr=1-9)

3. x1 LCD

![lcd](https://user-images.githubusercontent.com/49627097/164117238-36981466-6940-489b-97d6-698d5ab9f389.png)
- Price: $5.00
- Source: [Amazon](https://www.amazon.com/ALMOCN-Display-Interface-Backlight-MEGA2560/dp/B09999SY3Y/ref=sr_1_13?crid=39ZEQJ08ZZVNF&keywords=LCD%2Bfor%2Barduino&qid=1650413075&s=electronics&sprefix=led%2Bfor%2Barduino%2Celectronics%2C44&sr=1-13&th=1)

4. x1 JoyStick

![joystick](https://user-images.githubusercontent.com/49627097/164116924-5cb9927c-c75b-48d7-8ac6-147217785e34.png)
- Price: $1.30
- Source: [Amazon](https://www.amazon.com/WGCD-Joystick-Breakout-Controller-Arduino/dp/B01N59MK0U/ref=sr_1_3?crid=3INLUKU71U5S6&keywords=Joystick+arduino&qid=1650413133&s=electronics&sprefix=joystick+arduino%2Celectronics%2C47&sr=1-3)

5. x1 Buzzer

![buzzer](https://user-images.githubusercontent.com/49627097/164117145-a8bd5713-f26e-4a73-a235-40091b5fd9c2.png)
- Price: $0.70
- Source: [Amazon](https://www.amazon.com/Cylewet-Electronic-Magnetic-Continuous-Arduino/dp/B01N7NHSY6/ref=sr_1_3?crid=NIACGYZEZCCE&keywords=buzzer+for+arduino&qid=1650413167&s=electronics&sprefix=buzzer+for+arduino%2Celectronics%2C53&sr=1-3)

6. x1 10k Potentiometer

![potentiometer](https://user-images.githubusercontent.com/49627097/164118625-c5cf5b57-c22d-4946-989d-13ad366f15b1.png)
- Price: $0.40
- Source: [Amazon](https://www.amazon.com/HiLetgo-Single-Joint-Potentiometer-Variable-Resistors/dp/B00MCK7JMS/ref=sr_1_2_sspa?crid=T0L90UR30FWG&keywords=Potentiometer%2Bfor%2Barduino&qid=1650413224&sprefix=potentiometer%2Bfor%2Barduino%2Caps%2C52&sr=8-2-spons&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExM0xZUVhGTUEzTzA0JmVuY3J5cHRlZElkPUEwNzkwNDgzMUpUQlQ4SVhKQzdHMyZlbmNyeXB0ZWRBZElkPUEwOTc1NDk1MVZVM1RCUEdPU1VQUiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU&th=1)

7. Jumper Wires

![wires](https://user-images.githubusercontent.com/49627097/164118686-37244095-7e9b-4bb2-826c-bf8e0702eebc.png)
- Price: $6.80
- Source: [Amazon](https://www.amazon.com/EDGELEC-Breadboard-Optional-Assorted-Multicolored/dp/B07GD2BWPY/ref=sr_1_1_sspa?crid=23HZEBH8LH4S2&keywords=Jumper%2Bwires&qid=1650413301&sprefix=jumper%2Bwires%2Caps%2C76&sr=8-1-spons&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzQkkwVFFXNlRWWU9OJmVuY3J5cHRlZElkPUEwMTk1OTc1MTFJSVZPTU03N1RFMyZlbmNyeXB0ZWRBZElkPUEwOTQ1NDM2MUpBN1RMSkJGREFMWiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU&th=1)

8. x1 1k Ohm Resistor

![1kohmresistor](https://user-images.githubusercontent.com/49627097/164119406-506f4698-fd56-4d31-a0b2-399c7be032d5.png)

- Price: $0.1
- Source: [DigiKey](https://www.digikey.com/en/products/detail/tubedepot/293-1K-RC/10487931?utm_adgroup=Resistors&utm_source=google&utm_medium=cpc&utm_campaign=Shopping_DK%2BSupplier_TubeDepot&utm_term=&utm_content=Resistors&gclid=CjwKCAjwu_mSBhAYEiwA5BBmf799cZTmUqB6UgIH5eP2crlnPwB4y5AeX-4zjd1Vej_GQ1da7bLijhoCIKQQAvD_BwE)

9. x1 Grove EMG Detector kit

![emg_detector_kit-removebg-preview](https://user-images.githubusercontent.com/49627097/164119780-7d2d2fee-b2af-4b7a-8deb-f0a471846b3a.png)

- Price: $32.90
- Source: [DigiKey](https://www.digikey.com/catalog/en/partgroup/grove-emg-detector/59501)

10. Button

![button-removebg-preview](https://user-images.githubusercontent.com/49627097/168220635-584132ad-43d5-48e8-ac5d-de67cb720dd4.png)

- Price: $0.01
- Source: [Amazon](https://www.amazon.com/Gikfun-6x6x5mm-Switch-Button-Arduino/dp/B00R17XUFC/ref=sr_1_4?keywords=buttons+arduino&qid=1652421426&sr=8-4)
### Implementation
- All of the version are using LCD as a main display.
- A buzzer serves as a speaker to notify the users when they have failed.
- A random number generator: keep making the objectives different patterns.
- To make the project more interactive, EMG Detector is used. Here is my old project for more details about this sensor: [Github](https://github.com/dotranquochung/Muscle-Sensor/wiki)
 
#### **Version 1: Playing Dinosaur Game with Buttons**
- This version allows users to interact with the Dinosaur using buttons.

#### **Version 2: Playing Dinosaur Game with EMG Detector (Bicep)**
- This version allows users to interact with the Dinosaur using their own muscle to control. 

## Wiring/Circuit Diagram

![diagram](https://user-images.githubusercontent.com/49627097/168221074-7e8acf78-9a0a-457f-bfcf-2a96452d1ad6.jpg)


## Demonstration of the Kid Toy
### Version 1
Youtube link: https://youtube.com/shorts/3o6wf7yPeF0?feature=share

## Problem/Challenging
- Random number generator.
- Wiring problems by using EMG Detector. The bicep transmit the analog signal and the Arduino convert to digital can take time / delay to process. Therefore, the response time is not desired.

## Conclusion and Thoughts
- This project is does not have many peripherals for interactive playing / learning. It is a simple game to understand to play and a little competitive because it has a high score record.
- In the future, this game can be implemented more interactive: optimize the EMG sensor to record the correct response of human muscle. If the simple muscle like bicep can be recorded and output real-time for the character in game to response, the game can be implemented for the human jumping. This can lead to another field: simple exercise game good for human health.
