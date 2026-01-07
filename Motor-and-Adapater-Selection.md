## BO MOTOR (150 RPM) CALCULATIONS

### Given:
Total moving mass  
= 2 kg

Weight used directly:  
W = 2 kg

Coefficient of friction between wheel and acrylic sheet:  
μ = 0.13

---

### Net horizontal force required:
F = μ × W  
F = 0.13 × 2  
F = 0.26 kg.m/s^2



### Torque required at motor shaft:
Radius of wheel (acrylic sheet):  
r = 6.5 cm

T = F × r  
T = 0.26 × 6.5  
T = 1.69 kg-cm



### Total torque (including F.O.S = 1.5):
T = 1.69 × 1.5  
T = 2.54 kg-cm



### Motor speed:
N = 150 RPM



### Power required:
P = (2 × π × 150 × 2.54) / 60  
P ≈ 39.9 kg-cm/min



## 28BYJ-48 STEPPER MOTOR CALCULATIONS

### Motor specifications:
- Rated voltage: 5V

### Required torque:
T_required = 1.69 kg-cm



### Available torque from motor:
T_available = 0.306 kg-cm



### Torque comparison:
Safety ratio = T_available / T_required  

= 0.306 / 1.69  
= 0.181



### Result:
Available torque is 18.1% of the required torque**



### Power capability (motor side):
Motor speed ≈ 15 RPM


P = (2 × π × 15 × 0.306) / 60  
P ≈ 0.48 kg-cm/min



## SERVO MOTOR CALCULATIONS

### Given:

Weight used directly:  
W = 2 kg



### Wheel radius:
r = 6.5 cm



### Torque required:
T = W × r  
T = 2 × 6.5  
T = 13 kg-cm



### Total torque (including F.O.S = 1.5):
T = 13 × 1.5  
T = 19.5 kg-cm



### Servo speed (typical):
N ≈ 60 RPM



### Power required:


P = (2 × π × 60 × 19.5) / 60  
P ≈ 122.6 kg-cm/min


##DC Motor(30rpm)
Given Data (DC Motor)

Speed,
N=30 rpm
Diameter of wheel,
𝐷=6.5cm
=0.065m
Radius,
𝑟=𝐷/2
=3.25cm
=0.0325m

Weight,
𝑊=2 kg

Sliding surface: Acrylic sheet
Density of acrylic: 1.185 g/cm³ 
Coefficient of friction 
𝜇=0.3


## Horizontal Force Calculation
𝐹=𝜇×𝑊
=0.3×2
=0.6N


## Torque Calculation (N·m)
𝑇=𝐹×𝑟
=0.6×0.0325
=0.0195N\m


##Torque Conversion to kg·cm

Conversion:

1kgf=9.81N
𝑇(kg\cm)=
=T(N\pm)*9.81*100
=0.0195*100*9.81
​≈0.20kg\cm


##Power Calculation

Given formula:
𝑃=(2𝜋𝑁𝑇)/60
​Substitute values:
𝑃=(2𝜋×30×0.0195)/60
=0.0613W
​

	​
​
	​

	​







