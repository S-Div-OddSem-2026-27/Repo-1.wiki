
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





<table>
  <!-- Title Row -->
  <tr>
    <th colspan="7" align="center">
      <h3>Activity - 3 : Morphological Chart</h3>
    </th>
  </tr>

  <!-- Header Row -->
  <tr align="center">
    <th>Serial No.</th>
    <th>Subfunctions</th>
    <th>Means 1</th>
    <th>Means 2</th>
    <th>Means 3</th>
    <th>Means 4</th>
    <th>MEANS 5</th>
  </tr>

  <!-- Row 1 -->
  <tr align="center">
    <td>1</td>
    <td>Detects light</td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/5a9f917e73fb97f8da3d0059cff0688312a98b72/LDR.jpeg" width="100"><br>
      LDR
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/5a9f917e73fb97f8da3d0059cff0688312a98b72/photodiode.jpeg" width="100"><br>
      photodiode
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/5a9f917e73fb97f8da3d0059cff0688312a98b72/Phototransistor.jpeg" width="100"><br>
      Phototransistor
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/5a9f917e73fb97f8da3d0059cff0688312a98b72/light%20sensor%20odule.jpeg" width="100"><br>
      Light sensor module
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/5a9f917e73fb97f8da3d0059cff0688312a98b72/BH1750%20light%20sensor.jpeg" width="100"><br>
      BH1750 light sensor
    </td>
  </tr>

  <!-- Row 2 -->
  <tr align="center">
    <td>2</td>
    <td>Processes sensor signal</td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f47deceac83e49a2b835d79e49db2e9fda5de148/Arduino%20uno.jpeg" width="100"><br>
      Arduino uno
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f47deceac83e49a2b835d79e49db2e9fda5de148/Arduino%20nano.jpeg" width="100"><br>
      Arduino nano
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f47deceac83e49a2b835d79e49db2e9fda5de148/ESP32.jpeg" width="100"><br>
      ESP 32
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f47deceac83e49a2b835d79e49db2e9fda5de148/raspberry%20pi%20pico.jpeg" width="100"><br>
      
<img width="1113" height="683" alt="flowchart" src="https://github.com/user-attachments/assets/e5a1fb81-1914-4088-be3c-d17f36925e80" />
[Astronautics proposal format.docx](https://github.com/user-attachments/files/33027782/Astronautics.proposal.format.docx)
Raspberry Pi Pico
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f47deceac83e49a2b835d79e49db2e9fda5de148/MTSM32%20micro%20controller.jpeg" width="100"><br>
      MTSM32 micro controller
    </td>
  </tr>

  <!-- Row 3 -->
  <tr align="center">
    <td>3</td>
    <td>Move the vampire wings</td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/c37bf1e3c1ecc355c3642afabaa603b204107cb3/DC%20generated%20motor.jpeg" width="100"><br>
      DC geared motor
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/c88c1b5c397bcd14cd3126a61d15efe68804450e/servo%20motor.jpeg" width="100"><br>
      Servo motor
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/c37bf1e3c1ecc355c3642afabaa603b204107cb3/Stepper%20motor.jpeg" width="100"><br>
      Stepper motor
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/c37bf1e3c1ecc355c3642afabaa603b204107cb3/Continuous%20rotation%20servo.jpeg" width="100"><br>
      Continuous rotation servo
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/c37bf1e3c1ecc355c3642afabaa603b204107cb3/Linear%20actuator.jpeg" width="100"><br>
      Linear actuator
    </td>
  </tr>

  <!-- Row 4 -->
  <tr align="center">
    <td>4</td>
    <td>Connect wings</td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f8dc91e7997a744391e74b3ba5f495dbf8267a86/pin%20hinge.jpeg" width="100"><br>
      pin hinge
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f8dc91e7997a744391e74b3ba5f495dbf8267a86/ball%20joint.jpeg" width="100"><br>
      Ball joint
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f8dc91e7997a744391e74b3ba5f495dbf8267a86/flexible%20joint.jpeg" width="100"><br>
      Flexible joint
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f8dc91e7997a744391e74b3ba5f495dbf8267a86/metal%20hinge.jpeg" width="100"><br>
      Metal hinge
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/465d5530c94397952fb7c2b5e3ff0a9d1ddaa57b/Magnetic%20joint.jpeg" width="100"><br>
      Magnetic joint
    </td>
  </tr>

  <!-- Row 5 -->
  <tr align="center">
    <td>5</td>
    <td>Give voice response</td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/f8dc91e7997a744391e74b3ba5f495dbf8267a86/DFPlayer%20mimi+speaker.jpeg" width="100"><br>
      DFPlayer mini + speaker
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/d69aea7630dd0f9c2e62c8dfc236e6e31b33e9bc/buzzer.jpeg" width="100"><br>
      Buzzer
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/d69aea7630dd0f9c2e62c8dfc236e6e31b33e9bc/voice%20module.jpeg" width="100"><br>
      Voice module
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/1014b08a4a9c7a3be67d400edc0ac45526993981/MP3%20module.jpeg" width="100"><br>
      MP3 module
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/465d5530c94397952fb7c2b5e3ff0a9d1ddaa57b/LS2audioDAC%20module.jpeg" width="100"><br>
      LS2AUDIODAC Module
    </td>
  
<!-- Row 6 -->
  <tr align="center">
    <td>6</td>
    <td>Power the system</td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/465d5530c94397952fb7c2b5e3ff0a9d1ddaa57b/adapter%205V.jpeg" width="100"><br>
      5V adapter
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/580bd28f58e49d839828dbf3522d0445533609ad/Battery.jpeg" width="100"><br>
      Battery
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/465d5530c94397952fb7c2b5e3ff0a9d1ddaa57b/power%20bank.jpeg" width="100"><br>
      Power bank
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/8a00816c5a7df64e1295088dfbe21669112e25b0/usb%20supply.jpeg" width="100"><br>
      USB supply
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/S-Div-OddSem-2026-27/Repo-1/8a00816c5a7df64e1295088dfbe21669112e25b0/hand%20winding%20dynamo.jpeg" width="100"><br>
      Hand winding dynamo
    </td>
  </tr>
</table>





### CONCEPT DESIGN

| Serial No. | Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 | Concept 5 |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Light detection | LDR sensor | Photodiode | Phototransistor | Light sensor module | BH175O light semsor |
| 1 | Control unit | Arduino Uno | Arduino Nano | ESP32 | ATmega328P | MTSM32 micro controller |
| 3 | Wing mechanism | Direct servo joint | Linkage mechanism | Gear Mechanism | Pully mechanism | actuator mechanism |
| 4 | Wing actuation | SG90 sevo | MG90s servo | MG996R sevo | DC generated motor | Linear actuator |
| 5 | Audio response | Buzzer | mini speaker | DFPlayer mini+speaker | MP3 module | LS2AUDIODAC Module |
| 6 | Power supply | 5V adapter | Power bank | AA battery pack | Rechargeable battery | Hand winding dynamo |