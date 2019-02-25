--- What Arduino functions can be used to control a Servo Motor ---

... Add info on arduino functions :)


--- Controlling the speed of a Servo Motor ---
To control the speed of a servo, you can step the servo one degree at a time and adjust the delay that the servo waits between steps. 
![sweep code](https://user-images.githubusercontent.com/33844817/53309621-e9b8a780-3876-11e9-8c56-25f71e886ee7.JPG)
From https://www.arduino.cc/en/tutorial/sweep

This code illustrates how you can control the speed that a servo controls. If you wanted to go 180 degrees in 10 seconds, take 10/180 to get the delay per degree step (taking the time in milliseconds). 