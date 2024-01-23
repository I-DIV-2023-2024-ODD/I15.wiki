# 1)Motor Sizing : 
## FOR lead screw
The lead screw will take 14sec to cover the total length roughly 
Lead screw pitch is 2mm double start.
so, in one revolution, the lead of lead screw will travel 4 mm of distance.

Therefore, 300/14 = 21 mm/sec

Hence, 21/4= 5.25 rpm/sec

W.K.T,
 1 min=60sec
therefore RPM of motor needed = 5.25x60 per/min
                               = 315 rpm

Since, these DC motor rpm comes in the market size of 100, 200, 300, 500. We will pick 300 rpm for our project.
# FOR ROLLER
## FORCE
F= m*g

F=1.4 N/m
## torque
torque= f*r
* =1.4 ×2.5 
* =3.5 kg/cm
* Safety factor =1.5
* Total Torque 3.5x1.5=5.25kg/cm

Therefore by comparing the above value to the chart we will use of 30 RPM DC motor

# power calculations
|sl No.| components| unit | voltage |current |total current|
|------|-----------|------|---------|--------|-------------|
|1|Arduino mega2560|1|5V|0.4A|0.4×1.2=0.48A|
|2|DC motor|2|12V|0.3A|0.3×1.2×2=0.72A|

* TOTAL CURRENT = 0.48+0.72
                =1.2A
* POWER= VxI
        =12V×1.2A
        =14.4 watts
* The power is 14.4 watt so we can use 12V,2A × 1 adapters



