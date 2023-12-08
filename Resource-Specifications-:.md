# 1)Motor Sizing : 
## To Calculate Torque : 
* T=F×r
* So we need to calculate force 
* F=m×µ
* So we need mass of the machine to calculate force 
* Mass of each individual components : 
## FOR ROLLER
* M2=0.060 kg(mass of roller)
* M3=1.412 kg(mass of roller base)
* Total mass= 1.4 kg(for roller)
## FOR lead screw
* M1=2.250 kg(mass of base plate)
* M4=0.009 kg(mass of link)
* M5=0.182 kg(mass of blade)
* M6=0.068 kg(mass of lead screw)
* M7=0.045 kg(mass of support mechanism)
* Total mass= 2.200 kg(for base/lead screw)
# Force
* F=m×µ
### for roller 
* F=1.4N/m
### for lead screw
* F=2.2x1
* =2.2N/m
# Torque 
###  T=F×r
* for roller
* 1.4x2.5
* =3.5 kg/cm
* Safety factor =1.5
* Total Torque = 3.5x1.5=5.25 kg/cm
### T=F×r
* for lead screw
* 2.2x0.35
* =0.787kg/cm
* Safety factor =1.5
* Total Torque = 0.787x1.5= 1.18 kg/cm
* By comparing the above Torque value to the RPM motor chart 
* It is understood that the
## For roller Motor should be of 30 RPM
## For lead screw Motor should be of 300 RPM

# power calculations
|sl No.| components| unit | voltage |current |total current|
|------|-----------|------|---------|--------|-------------|
|1|Arduino mega2560|1|5V|0.4A|0.4×1.2=0.48A|
|2|DC motor|2|5V|0.3A|0.3×1.2×2=0.72A|

* TOTAL CURRENT = 0.48+0.72
                =1.2A
* POWER= VxI
        =5V×1.2A
        =6 watts
* The power is 6 watt so we can use 5V,2A × 2 adapters



