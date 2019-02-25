--- Servo Motors ---
A servo motor is an actuator that allows for the precise control of angular position, linear position, velocity, and acceleration. It has position feedback to allow for this control and requires some type of controller to use it. 

--- How a Servo motor works ---
The components that make up a servo motor are a small motor, a potentiometer, and a control circuit. The potentiometer is attatched to the motor through a small system of gears so that as the DC motor spins, the potentiometer spins with it. As the potentiometer spins the resistance changes and the control circuit is able to tell what position the servo is in. 
Signals are sent through the control wire to give the desired position. When the desired position is reached the control circuit cuts power to the servo. 

--- Pulse Width Modulation ---
More precisely, servos are controlled using pulse width modulation (PWM) sent through the control wire. This includes a minimum pulse, a maximum pulse, and repetition rate. The motor will turn to the desired position through the duration of the pulse sent to the servo. The servo expects a pulse every 20 milliseconds and the length of that pulse determines how far the servo turns. For servos, a 1.5 ms pulse will turn the servo to a 90 degree position. Less that 1.5 ms moves in the counter clockwise position and more than 1.5 ms will move in the clockwise position. 

![pwm](https://user-images.githubusercontent.com/33844817/53308799-0ef6e700-3872-11e9-9692-93e6e0bd071f.JPG)

Image from https://www.servocity.com/how-does-a-servo-work
