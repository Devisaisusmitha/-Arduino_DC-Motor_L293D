# Interfacing DC Motor with Arduino using L293D

A motor control system that uses an L293D motor driver IC to control the direction of a DC motor. A slide switch toggles the motor between clockwise and anti-clockwise rotation.

### **Circuit Diagram**
![Circuit Diagram](circuit.png)


### **How It Works**
The L293D is a dual H-Bridge motor driver that allows bidirectional control of DC motors.

1. Arduino sends HIGH/LOW signals to L293D input pins via D10 and D11
2. The slide switch connected to D2 gives input to Arduino using `digitalRead()`
3. If switch is `HIGH`: Arduino sets motorPin1 HIGH, motorPin2 LOW → Motor rotates clockwise
4. If switch is `LOW`: Arduino sets motorPin1 LOW, motorPin2 HIGH → Motor rotates anti-clockwise
5. L293D handles the high current needed by the motor, protecting Arduino pins
6. `delay(1000)` adds 1 second pause between direction checks

This demonstrates motor drivers, H-Bridge concept, and digital input/output control.


### ** Working Demo**
![Demo](demo.gif)

> **Note**: GIF shows Tinkercad simulation. When the slide switch is toggled, the DC motor changes direction from clockwise to anti-clockwise.


### **Components Required**
| Component | Quantity |
| --- | --- |
| Arduino Uno R3 | 1 |
| L293D Motor Driver IC | 1 |
| DC Motor | 1 |
| Slide Switch | 1 |
| 220Ω Resistor | 1 |
| Breadboard + Jumper Wires | - |

### **Circuit Connections**
| Component | Arduino Pin / L293D Pin |
| --- | --- |
| L293D Pin 1, 9, 16 | 5V |
| L293D Pin 4, 5, 12, 13 | GND |
| L293D Pin 2 | Arduino D11 |
| L293D Pin 7 | Arduino D10 |
| L293D Pin 3, 6 | DC Motor terminals |
| Slide Switch Pin 1 | 5V |
| Slide Switch Pin 2 | Arduino D2 + 220Ω to GND |
| Arduino GND | Breadboard GND |

### **Code**
File: `dc_motor_with_arduino.ino`

### **How to Use**
1. Clone or download this repository.
2. Open DC_Motor_L293D.ino in Arduino IDE.
3. Build the circuit as per the diagram.
4. **Note:** L293D pinout carefully.
5. **Select Board:** Arduino Uno and correct COM Port.
6. **Click UploadIn Tinkercad:** Click slide switch to toggle motor direction.
7. **Physical circuit:** Move slide switch left/right to change rotation.
   

### **Key Concepts Learned**
1. **Motor Drivers:** L293D isolates Arduino from high motor current.
2. **H-Bridge:** Circuit that allows voltage to be applied in either direction for bidirectional control.
3. **Digital Input:** Reading switch state using digitalRead() and pull-down resistor.
4. **Digital Output:** Controlling motor direction with digitalWrite() combinations.
5. **Direction Control Logic:** HIGH-LOW = Clockwise, LOW-HIGH = Anti-clockwise, LOW-LOW = StopIC .
6. **Pinouts:** Understanding VCC, GND, Input, Output, Enable pins on L293D.
   

### **Important Notes**
1. **L293D Pinout:** Pin 1 = Enable1, Pin 2,7 = Inputs, Pin 3,6 = Outputs, Pin 8 = Motor VCC, Pin 16 = Logic VCC.
2. **External Power:** For real motors >250mA, connect 9V battery to L293D Pin 8. Tinkercad uses 5V only.
3. **Heat Dissipation:** L293D gets hot with heavy motors. Add heatsink for continuous use.
4. **Back EMF:** DC motors generate voltage spikes. L293D has built-in protection diodes.
5. **Stop Motor:** Set both motorPin1 and motorPin2 to LOW to stop motor.

