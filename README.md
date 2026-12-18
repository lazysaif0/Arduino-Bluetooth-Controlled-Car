# 🚗 Arduino Bluetooth-Controlled Car

A phone-controlled robotic car built using an **Arduino Uno**, **HC-05
Bluetooth module**, **L298N motor driver**, and four DC motors.

The car receives movement commands wirelessly from a smartphone over
Bluetooth. The Arduino processes these commands and controls the motors
through the L298N motor driver.

This project explores **embedded systems, wireless communication, motor
control, and robotics**.

## ✨ Features

-   Wireless control using an Android phone and HC-05 Bluetooth module.
-   Forward, backward, left, right, and stop movement commands.
-   Four DC motor drive system.
-   Arduino-based command processing.
-   L298N dual H-bridge motor driver.

## 🛠️ Hardware Components

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  Arduino Uno                         Main microcontroller; receives
                                      commands and controls the car.

  HC-05 Bluetooth module              Provides serial Bluetooth
                                      communication with the phone.

  L298N motor driver                  Controls the direction and speed of
                                      the DC motors.

  4 × DC motors                       Provide movement.

  Robot chassis and wheels            Form the physical vehicle.

  Battery pack                        Supplies power to the system.

  Power switch                        Turns the car's power on and off.

  Jumper wires                        Electrical connections.
  -----------------------------------------------------------------------

## ⚙️ How It Works

1.  The HC-05 module establishes a Bluetooth serial connection with the
    smartphone.
2.  The phone sends a command when a movement control is pressed.
3.  The Arduino receives and interprets the command.
4.  The Arduino sets the L298N motor-driver input signals.
5.  The L298N controls the motors to move the car in the requested
    direction.

## 🎮 Control Commands

The following is a common command mapping. Confirm that it matches your
Arduino sketch.

  Command   Action
  --------- ----------
  `F`       Forward
  `B`       Backward
  `L`       Left
  `R`       Right
  `S`       Stop

## 🔌 Circuit Connections

```{=html}
<!-- Add your actual wiring diagram here. -->
```
![Circuit Diagram](images/circuit-diagram.png)

### Pin Connections

Fill in this table using your actual wiring and Arduino sketch before
publishing.

  -----------------------------------------------------------------------
  Component                           Arduino connection
  ----------------------------------- -----------------------------------
  HC-05 TXD                           Arduino Bluetooth RX --- confirm
                                      pin

  HC-05 RXD                           Arduino Bluetooth TX through a
                                      voltage divider --- confirm pin

  L298N IN1                           TBD

  L298N IN2                           TBD

  L298N IN3                           TBD

  L298N IN4                           TBD

  L298N ENA                           TBD

  L298N ENB                           TBD
  -----------------------------------------------------------------------

**Wiring note:** The HC-05 RX input is designed for approximately 3.3 V
logic. When connecting an Arduino Uno 5 V TX signal to HC-05 RXD, use an
appropriate voltage divider or level shifter. Check the exact L298N
board and power arrangement before connecting the battery.

## 💻 Software Requirements

-   Arduino IDE
-   Arduino Uno board support
-   Bluetooth serial controller app for Android
-   Any libraries required by the project code

### Libraries

Add the exact library names and versions used by your final Arduino
sketch here. If the sketch uses only built-in Arduino functionality,
state that no additional library is required.

## 🚀 Getting Started

1.  Clone or download this repository:

    ``` bash
    git clone YOUR_REPOSITORY_URL
    ```

2.  Open the `.ino` file in Arduino IDE.

3.  Check that the pin definitions in the code match the actual wiring.

4.  Install any libraries required by the sketch.

5.  Connect the Arduino Uno to your computer.

6.  Select **Arduino Uno** and the correct port in Arduino IDE.

7.  Upload the sketch.

8.  Pair your phone with the HC-05 module. Use the pairing code
    configured for your module if prompted.

9.  Open a Bluetooth serial controller app and connect to the HC-05.

10. Test the movement controls with the car safely supported so its
    wheels can move freely, then test it on a clear floor.

## 📂 Repository Structure

``` text
Arduino-Bluetooth-Controlled-Car/
│
├── README.md
│
├── src/
│   └── bluetooth_controlled_car.ino
│
└── images/
    ├── car-front.jpg
    ├── car-side.jpg
    ├── car-top.jpg
    └── circuit-diagram.png
```

## 🔮 Possible Future Improvements

-   Add adjustable speed control.
-   Build a custom mobile controller interface.
-   Add battery-level monitoring.
-   Improve the chassis and cable management.
-   Add a failsafe that stops the motors if Bluetooth commands are no
    longer received.

## 📚 Learning Outcomes

-   Arduino programming and microcontroller interfacing.
-   Bluetooth serial communication.
-   DC motor direction and speed control.
-   H-bridge motor-driver operation.
-   Integration of software and physical hardware.
-   Basic robotics and troubleshooting.

## 🔗 Related Project

Previously developed: **Arduino Obstacle Avoiding Car** --- an
autonomous robot using an ultrasonic sensor and servo motor to detect
and avoid obstacles.

Add the link to that repository here: `ORIGINAL_REPOSITORY_URL`

## 👨‍💻 Author

Computer Engineering Student

**Project Category:** Embedded Systems \| Robotics \| Wireless
Communication\
**Microcontroller:** Arduino Uno\
**Programming Language:** Arduino C/C++
