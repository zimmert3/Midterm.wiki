--- What Arduino functions can be used to control a Servo Motor ---
* servo.attach(pin) --> attaches servo to the given pin (for setup of the servo).
* servo.write(degrees) --> turns servo to value in degrees.
* servo.writeMicroseconds(t) --> Sets the angle of the servo using PWM (standard servo: 1000 is fully CCW, 2000 s fully CW, 1500 is center)
* servo.read() --> returns the current angle of the servo
* servo.attached() --> checks to see if the servo is attached to a pin (returns true or false)
* servo.detach() --> detaches the servo from whatever pin it's attached to.



--- Controlling the speed of a Servo Motor ---
* To control the speed of a servo, you can step the servo one degree at a time and adjust the delay that the servo waits between steps. 
![sweep code](https://user-images.githubusercontent.com/33844817/53309621-e9b8a780-3876-11e9-8c56-25f71e886ee7.JPG)
From https://www.arduino.cc/en/tutorial/sweep

This code illustrates how you can control the speed that a servo controls. If you wanted to go 180 degrees in 6 seconds, take 6/180 to get the delay per degree step (taking the time in milliseconds). 

--- Controlling a 360 degree continuous servo --- 
* For this project, I used a KOOKYE EAEC100300 continuous 360 degree servo to learn how to control a 360 degree servo as opposed to a 180 degree. These servos just run continuously in either direction at a specific speed. From 1000 to 1500 microseconds is clockwise with 1000 being full speed and 1500 being a complete stop. 1500 to 2000 microseconds is counter clockwise with 2000 being full speed and 1500 being a complete stop.  To control this servo, you need to find the speed of the servo you are using. You can then run the servo in the direction you want for a specific amount of time, then stop it. The delay time needed can be calculated given the motor speed and the number of degrees you want the servo to turn. For example, if you servo runs 1000 microseconds / 180 degrees at 5 volts, then you would need to delay for 1000 microseconds at full speed then stop the motor to make a precise 180 degree turn, or 500 microseconds for 90 degrees. 