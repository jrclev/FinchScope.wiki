# Welcome to the active commutator assembly guide.

![](https://i.postimg.cc/dtMmJwzb/Updated-Comm-Schematic-1.jpg)

The ActiveComm is a simple low noise active(driven by a motor and sensor) commutator designed for ABA electrophysiology and optophysiology.

[Parts List](https://docs.google.com/a/bu.edu/spreadsheets/d/18mCksBi6qS9Ah4pYq2-t6xsRfTHRStpMuj2Iyy4ihCQ/edit?usp=sharing)

### 3D Printed Components
![](https://i.postimg.cc/g0znLnvQ/COMM-PRINTS.jpg) 

Image of all three 3D printed components.

[Design Files](https://github.com/gardner-lab/FinchScope/tree/master/ActiveComm/DesignFiles/ActiveCommutator)

### Hall Sensor
![](https://i.postimg.cc/3rXdKs0d/hall-sensor.png) 

Compatible with both the A1324-LUA and A1301-LUAT Hall sensors. 

### Continuous Servo
![](https://i.postimg.cc/XJhQ0FbF/SERVO.jpg)

HSR-1425CR Continuous Rotation Servo

### Assembly
![](https://i.postimg.cc/6p3r4WCH/COMM-ASSEM-1.jpg) 

Remove the drive plate from the drive shaft of the Servo and sandwich the base between the flat gear and Servo. The drive shaft should fit snugly in the hole that extends above the base. Secure the gear to Servo using Loctite or another strong adhesive, taking care to ensure that the motor can still turn. 

![](https://i.postimg.cc/GtDc5y0M/COMM-ASSEM-2.jpg)

Attach the second gear and slip ring using Loctite.
Glue the PCB to the mounting plate on the extension.
Position gears and secure the Servo to the base (we use hot glue). 
**For wiring info, see below.**

![](https://i.postimg.cc/4xLrpxqn/COMM-ASSEM-3.jpg)

Glue the Arduino to the Servo and base, then wire according to the diagrams below.

![](https://i.postimg.cc/FsqmnC8s/Commutator-Wiring-Diagram.jpg)

![](https://i.postimg.cc/sxngSrrz/Active-Comm-ckt.png)

[Get the code for the Arduino Uno here](https://github.com/gardner-lab/FinchScope/tree/master/ActiveComm/Software)

### Testing your commutator

To test your commutator, run the serial monitor in the Arduino IDE. This will read the values from the hall sensor. It should read 512, in the absence of a magnet. It will fluctuate +/- 30 depending on the displacement of a magnetic field. If the gears turn when the magnet is in the neutral position, adjust the setpoint position slightly. 

### Modifications for electrophysiology

To modify the commutator for electrophysiology, use a 16+ channel slip ring, and 12+ channel connectors and PCB. There are no other modifications to the design. 

![](https://i.postimg.cc/vHyS8rnL/EPHYS-COMM-CLOSEUP.jpg)![](https://i.postimg.cc/fyfCSPd7/EPHYS-COMM-PCB-CLOSEUP.jpg)
***


***
