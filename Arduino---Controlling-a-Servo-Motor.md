--- What Arduino functions can be used to control a Servo Motor ---
* servo.attach(pin) --> attaches servo to the given pin (for setup of the servo).
* servo.write(degrees) --> turns servo to value in degrees.
* servo.WriteMicroseconds(t) --> Sets the angle of the servo using PWM (standard servo: 1000 is fully CCW, 2000 s fully CW, 1500 is center)
* servo.read() --> returns the current angle of the servo
* servo.attached() --> checks to see if the servo is attached to a pin (returns true or false)
* servo.detach() --> detaches the servo from whatever pin it's attached to.



--- Controlling the speed of a Servo Motor ---
* To control the speed of a servo, you can step the servo one degree at a time and adjust the delay that the servo waits between steps. 
![sweep code](https://user-images.githubusercontent.com/33844817/53309621-e9b8a780-3876-11e9-8c56-25f71e886ee7.JPG)
From https://www.arduino.cc/en/tutorial/sweep

This code illustrates how you can control the speed that a servo controls. If you wanted to go 180 degrees in 6 seconds, take 6/180 to get the delay per degree step (taking the time in milliseconds). 