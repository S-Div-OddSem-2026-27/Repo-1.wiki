
| TEAM 1 | FUNCTIONS FROM USER PERSPECTIVE | FUNCTIONS FROM ENGINEER PERSPECTIVE |
| :--- | :--- | :--- |
| 1 | Bot react when light shines on it | Sense light intensity using LDR/light sensor |
| 2 | Act by itself, with no button pressed | Read analog LDR voltage signals into Arduino Uno input pins |
| 3 | Closes when the light gets bright | Drive SG90 servos to rotate wings |
| 4 | Wings open again when it gets dark | Reverse servo positions using Arduino signal |
| 5 | | Send simultaneous PWM signals to servos |
| 6 | | 3D print body wings and base |
| 7 | | Route wiring inside base compartment board |
| 8 | | Mount servos on internal body frames |
| 9 | | Supply regulated 5v to the board |
| 10 | | Filter noisy sensor signals using code |
| 11 | | Connect hinges between body and wings |
| 12 | | Enclose Arduino inside base compartment housing |
| 13 | | Compare LDR1 and LDR2 sensor values |
| 14 | | Connect Arduino USB port to computer |
| 15 | | Connect power rails through breadboard PCB |
| 16 | | Set motor angle limits in code |
| 17 | | Balance component weight over base center |
| 18 | | Write main loop code for microcontroller |
| 19 | | Print parts with strong material |



| Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 | MEANS 5 |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1** | Detects light | ![LDR](URL_HERE)<br>LDR | ![photodiode](https://github.com/user-attachments/assets/8bb60df8-9dd2-4d43-863a-3b31a31c28a0" />
)![alt](url)<br>photodiode | ![Phototransistor](URL_HERE)<br>Phototransistor | ![Light sensor module](URL_HERE)<br>Light sensor module | ![BH1750](URL_HERE)<br>BH1750 light sensor |
| **2** | Processes sensor signal | ![Arduino uno](URL_HERE)<br>Arduino uno | ![Arduino nano](URL_HERE)<br>Arduino nano | ![ESP 32](URL_HERE)<br>ESP 32 | ![Raspberry Pi Pico](URL_HERE)<br>Raspberry Pi Pico | ![MTSM32](URL_HERE)<br>MTSM32 micro contr |
| **3** | Move the vampire wings | ![DC generated motor](URL_HERE)<br>DC generated motor | ![Servo motor](URL_HERE)<br>Servo motor | ![Stepper motor](URL_HERE)<br>Stepper motor | ![Continuous rotation](URL_HERE)<br>Continuous rotation servo | ![Linear actuator](URL_HERE)<br>Linear actuator |
| **4** | Connect wings | ![pin hinge](URL_HERE)<br>pin hinge | ![Ball joint](URL_HERE)<br>Ball joint | ![Flexible joint](URL_HERE)<br>Flexible joint | ![Metal hinge](URL_HERE)<br>Metal hinge | ![Magnetic joint](URL_HERE)<br>Magnetic joint |
| **5** | Give voice response | ![DFPlayer](URL_HERE)<br>DFPlayer mini + speaker | ![Buzzer](URL_HERE)<br>Buzzer | ![Voice module](URL_HERE)<br>Voice module | ![MP3 module](URL_HERE)<br>MP3 module | ![LS2AUDIODAC](URL_HERE)<br>LS2AUDIODAC Mod |



| Serial No. | Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 | Concept 5 |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Light detection | LDR sensor | <img src="https://github.com" width="100"><br>Photodiode | Phototransistor | Light sensor module | BH1750 light sensor |
| **2** | Control unit | Arduino Uno | Arduino Nano | ESP32 | ATmega328P | MTSM32 micro controller |
| **3** | Wing mechanism | Direct servo joint | Linkage mechanism | Gear Mechanism | Pully mechanism | actuator mechanism |
| **4** | Wing actuation | SG90 servo | MG90S servo | MG996R servo | DC generated motor | Linear actuator |
| **5** | Audio response | Buzzer | mini speaker | DFPlayer mini+speaker | MP3 module | LS2AUDIODAC Module |
| **6** | Power supply | 5V adapter | Power bank | AA battery pack | Rechargeable battery | Hand winding dynamo |





<img width="1113" height="683" alt="flowchart" src="https://github.com/user-attachments/assets/213079f8-a8c2-4de3-b7a6-82694463e146" />

<img width="535" height="257" alt="photodiode" src="https://github.com/user-attachments/assets/8bb60df8-9dd2-4d43-863a-3b31a31c28a0" )
