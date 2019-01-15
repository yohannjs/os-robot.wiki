The robot was designed in compliance with the specifications given in the assignment:
* The measurements of the robots fits in a cube of 35 cm maximum on each dimension at start-up.
* The robot uses four motors and three sensors.
* The robot is fully autonomous, communicating with a server through bluetooth.
The core of the robot is the EV3 Intelligent Brick, built with an architecture consisting of three main parts: **movement**, **claw** and **scan**. 

# Movement
The function of the movement system is to move the robot to the desired positions around the arena.
![Movement](https://user-images.githubusercontent.com/45459897/51189884-4d979a00-18e1-11e9-9abe-46598f90304a.jpg).
The system consists of the following sensors and actuators:
* Two EV3 Large Servo Motors connected to the wheels to drive and turn.
* One EV3 Gyro Sensor thats keeps track of the heading while turning for correction and adjustments.
* One EV3 Color Sensor to detect black lines on the arena used for navigation.

# Claw
The function of the claw system is to grab, hold, throw and drop balls. 
![Claw](https://user-images.githubusercontent.com/45459897/51190001-89cafa80-18e1-11e9-97b1-882d7dd54d29.jpg)
The claw consists of the following actuators:
* One EV3 Large Servo Motor to raise and lower the arm of the claw 
* One EV3 Medium Servo Motor to grab and throw balls.
The claw also include a guard to prevent balls from rolling away after the arm is lowered. The claw grabs the ball by pinning the ball with a rotating part. The ball is put in basket by either throwing it from the distant area or lowering the arm and dropping it in the basket from the front area.

# Scan 
The scan system is used to detect balls placed at random locations around the arena. 
![Scan](https://user-images.githubusercontent.com/45459897/51190423-78ceb900-18e2-11e9-97bc-6d3b06ab8f7b.jpg)
The scan system consists only of one sensor:
* One EV3 Ultrasonic Sensor to detect distance to nearby object.




