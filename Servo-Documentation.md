# Servos!

The servos are [HS-645MG's](https://www.robotshop.com/media/files/pdf/hs645mg.pdf) from HiTec. The hexapod has 18; each node is labelled 1-6, and from center they are designated a, b, and c respectively. 

### A Servos
The top servos. For control:
* 0: Low limit, all the way clockwise.
* 90: Straight out from center. 
* 180: Upper limit.

* pulse limit min for servo shield: 125
* pulse limit max for servo shield: 900

### B Servos
The middle servos. For control:
* 40: Low limit, if the C servo is tucked in to about 110.
* 80: horizontal.
* 90: 10 degrees above horizontal. 
* 170: vertical.
* 180: Upper limit.

### C Servos
The bottom-most servos. For control:
* 0: Lower limit. Stretched straight out. 
* 90: Perpendicular downwards.
* 130: Upper limit. Tucked under robot. 

### PWM Values
The servos require a PWM value of 140 at the minimum angle of 0 degrees, and 520 at the maximum angle of 180 degrees.
* PWM = 1.05556*theta + 140
* Servos B & C on legs 4-6 are reversed, requiring a PWM value of 520 at the minimum angle of 0 degrees, and 140 at the maximum angle of 180 degrees.
* Some servos are slightly offset; the following offsets represent actual angle - desired angle, centered on 90 degrees (such that servo B is horizontal at 90 degrees):

|         | Leg 1 | Leg 2 | Leg 3 | Leg 4 | Leg 5 | Leg 6 |
|---------|-------|-------|-------|-------|-------|-------|
| Servo A |   0   |  10   |  10   |   5   |  11   |   5   |
| Servo B |  -3   |  20   |   5   |   3   |  12   |   2   |
| Servo C |  -1   |  15   |   8   |   2   |   0   |   4   |

## History
9/19/18
Wrote code to test the limits of the servos.

9/26/18
Began testing the servos

9/28/18
Labeled the servos

Finished testing the servos on the hexapod with these results:  


| Servo 1        | Status        |
| ------------- | ------------- |
| 1 - A         | Working       |
| 1 - B         | Working       |
| 1 - C         | Working       | 

| Servo 2        | Status        |
| ------------- | ------------- |
| 2 - A         | Working       |
| 2 - B         | Working       |
| 2 - C         | Working       | 

| Servo 3        | Status        |
| ------------- | ------------- |
| 3 - A         | Working       |
| 3 - B         | Working       |
| 3 - C         | Working       |

| Servo 4        | Status        |
| ------------- | ------------- |
| 4 - A         | Working       |
| 4 - B         | Working       |
| 4 - C         | Working       | 


| Servo 5        | Status        |
| ------------- | ------------- |
| 5 - A         | Working       |
| 5 - B         | Working       |
| 5 - C         | Working       | 


| Servo 6        | Status        |
| ------------- | ------------- |
| 6 - A         | Working       |
| 6 - B         | Working       |
| 6 - C         | Working       | 

Last edited by david tarazi 9/28/18