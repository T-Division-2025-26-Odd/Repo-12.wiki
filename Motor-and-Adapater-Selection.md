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






