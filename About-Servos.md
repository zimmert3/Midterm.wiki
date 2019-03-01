--- Servo Motors ---
* A servo motor is an actuator that allows for the precise control of angular position, linear position, velocity, and acceleration. It has position feedback to allow for this control and requires some type of controller to use it. 

--- How a Servo motor works ---
* The components that make up a servo motor are a small motor, a potentiometer, and a control circuit. The potentiometer is attatched to the motor through a small system of gears so that as the DC motor spins, the potentiometer spins with it. As the potentiometer spins the resistance changes and the control circuit is able to tell what position the servo is in. 
Signals are sent through the control wire to give the desired position. When the desired position is reached the control circuit cuts power to the servo. 

--- Pulse Width Modulation ---
* More precisely, servos are controlled using pulse width modulation (PWM) sent through the control wire. This includes a minimum pulse, a maximum pulse, and repetition rate. The motor will turn to the desired position through the duration of the pulse sent to the servo. The servo expects a pulse every 20 milliseconds and the length of that pulse determines how far the servo turns. For servos, a 1.5 ms pulse will turn the servo to a 90 degree position. Less that 1.5 ms moves in the counter clockwise position and more than 1.5 ms will move in the clockwise position. 

![pwm](https://user-images.githubusercontent.com/33844817/53308799-0ef6e700-3872-11e9-9692-93e6e0bd071f.JPG)

Image from https://www.servocity.com/how-does-a-servo-work

--- Common Applications of Servo Motors ---
* Robotics
* Auto-focus in cameras
* Robotic vehicles
* Metal forming and metal cutting machines
* Antenna positioning

--- Micro Servo 9g (SG90) --- 
* The main servo motor I used in this assignment was a T/ANKONGRC Micro Servo 9g SG90 Analog (http://www.ee.ic.ac.uk/pcheung/teaching/de1_ee/stores/sg90_datasheet.pdf).
This motor turns 180 degrees (90 in both directions). It has a torque of 1.8 kg-cm, and a speed of .12 sec/60 degrees.
* NOTE: A servo that has 360 degree limits (0 degrees to 360 degrees, or 180 degrees both ways from the center) can be controlled the same way as the 180 degree servo used for this project. It however would have the added functionality of greater rotation limits.  HOWEVER, many 360 degree servos are continuous 360 degree servos, which have different functionality.

--- KOOKYE Micro Servo Motor (continuous 360 degree rotation) ---
* Many 360 degree servos work continuously. These servos are for continuous rotation at set speed, not for turning to precise angles. The KOOKYE EAEC100300 is one such servo that I experimented with for this project. It only takes speed and direction as parameters. When the input pulse is 1000 to 1500 microseconds, the servo rotates clockwise (fastest when it is 1ms, the servo will stop rotating when reaching 1500). When the input pulse is 1500 to 2000 microseconds, the servo rotates counter clockwise(with 2000 being the fastest, stopping when it reaches 1500 microseconds. 
http://kookye.com/2016/02/01/kookye-360-degree-unlimited-rotation-micro-servo-motor-for-telecar-robot-helicopter/
To control this servo, you need to find the speed of the servo you are using. You can then run the servo in the direction you want for a specific amount of time, then stop it. The delay time needed can be calculated given the motor speed and the number of degrees you want the servo to turn. 
