# Central Control Use cases:
## Mapping and Navigation

### 1. Turn ahead

a. Navigation detects a turn some metric ahead

b.	Navigation sends turn status to central control

c.	Central control slows down the car to some speed

d.	Mapping and navigation keeps sending status until turn is cleared

e.	Once cleared Central control increases speed

### 2.	Intersection ahead

a.	Mapping notifies an intersection is some metric ahead sends intersection ahead status

b.	Central control slows down the car

c.	Mapping sends at_intersection status to central control 1 to 2 meters form the intersection

d.	Central control stops the car

e.	Central control checks if there any obstacles in the way

f.	Central control accelerates through the intersection

### 3.	Straight Road

a.	Send okay status

## Lane Keep Assist
### 1.	Both lanes detected

a.	Send okay status

2.	One lane detected on the right

a.	Lane keep assist sends off_right status

b.	Central control slows down the car adjusts steering to the left

c.	Lane keep assist sends new status

d.	Central control maintains off_right status for some interval

e.	Central control updates to new status

### 3.	One lane detected off left

a.	Same as off right but turn right.

### 4.	No lanes detected

a.	Lane keep assists sends no_lanes status notification

b.	Central control significantly slows down the car

c.	Lane keep assist updates with new status

d.	Central control maintains no_lanes status for some interval

e.	Central control updates with new status

## Cruise Control

### 1.	Car ahead
a.	Car detected ahead by cruise control sends car_ahead notification

b.	Central control slows down the car

c.	Cruise control sets speed to create 2m gap send following notification

d.	Central control adjusts speed

## Sign and car recognition

### 2.	Stop sign detected

a.	Sign and car detect a Stop sign and distances estimated, send stop_sign_ahead status to central control.

b.	Central control slows the car

c.	When the distance is between 0 and 2 meters, sign detection sends stop_sign_stop status

d.	Central control stops the car

e.	Central control checks for obstacles

f.	Central control accelerates and continues route.

### 3.	Car detected off to the side of the road
a.	Sign and Car detects a car to the side of the road send central control obstacle_ahead status

b.	Central control slows the car

c.	Sign and car send a recommended steering angle and the obstacle_avoid status

d.	Central control sets the steering angle

e.	Sign and car detect the obstacle has been cleared and sends the okay status 

f.	Central control continues reading in the route


Throughout the entire time central control is reading in data from all the different subsystems. Each subsystem has their own state like system in central control. Obstacle detection has the highest priority and state from that system will override the others. The intersection states from mapping will also have priority over other states. Other states form the system will be applied at the same time stacking their behavior. The default input to the car when all status is okay is the steering input form pure pursuit and default speed from cruise control. States will either override this input entirely like in the case of sign and car recognition, or simply modify is like in the case of lane keep assist.



