# KOB-E

This project was carried out in connection with the subject Operating Systems in Eurecom Fall of 2018.
The task was to build and program a robot in C using the LEGO Mindstorm EV3 capable of playing a "basketball" match. A formal description of the basketball game is given below. 
![Team Kob-E](https://github.com/yohannjs/os-robot/blob/feature/add_pictures_for_report/pictures/kob-3_team.jpg)

# Game description

* The "basketball" match takes place in a stadium where two opposing robots try to score the most points in four minutes. Points are won by sending a ball in the basket from either the front area or far area.

* The stadium is 2mx1m20. Each robot has its own 100cmx120cm half in which it is generally supposed to stay. Crossing the field into the other robots half results in a penalty of -1 point.

* If a robot scores from the far-area which is 40 cm or more from the side of the field containing the goal, 3 points is rewarded. If it scores closer to the goal-side than this 1 point is rewarded. 

* Four balls are randomly placed in each half of the field. In addition to this the robot can contain up to two balls when the game starts. If the robot cannot contain these balls its team can place them wherever they want on the stadium.

* There is a game server and each competing robot has to connect to this. This server sends out a message when the game starts and when it is over. The robot also has to send a message to this server when it scores. 

![Field specifications](https://github.com/yohannjs/os-robot/blob/feature/add_pictures_for_report/pictures/field_specs.PNG)

# Robot specifications

* There is to be no communication to the robot during the competition except for that of the game server.

* The robot can be maximum 35x35cm big. 

* The robot must contain a flag with group number clearly visible from at least two sides. 

* The robot can have up to four sensors and four engines.

* The robot can contain and release obstacles but destructive weapons are not allowed.

