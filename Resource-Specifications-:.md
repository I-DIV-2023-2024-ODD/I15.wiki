# 1)Motor Sizing : 
## To Calculate Torque : 
* T=F×r
* So we need to calculate force 
* F=m×µ
* So we need mass of the machine to calculate force 
* Mass of each individual components : 
* M1=2.250 kg(mass of base plate)
* M2=0.060 kg(mass of roller)
* M3=1.412 kg(mass of roller base)
* M4=0.009 kg(mass of link)
* M5=0.182 kg(mass of blade)
* M6=0.068 kg(mass of half circle mechanism)
* M7=0.045 kg(mass of support mechanism)
* M7=0.100 kg(mass of DC motor) 
* Total mass= 4.126 kg

# Force
* F=m×µ
* F= 4.126×0.5
* F= 2.063 N/m

# Torque 
* T=F×r
* T=2.063×2.5
* T= 5.15 kg/cm
* Safety factor =1.5
* Total Torque = 5.1575×1.5= 7.736 kg/cm
* By comparing the above Torque value to the RPM motor chart 
* It is understood that the
## Motor should be of 10 RPM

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



