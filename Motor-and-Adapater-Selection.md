## BO MOTOR (150 RPM) CALCULATIONS

### Given:
Total moving mass  
= 538.31 gms  

Conversion to force (as followed in calculations):  
538.31 × 10 = **5383.1 N**

Coefficient of friction between wheel and surface:  
μ = **0.13**

---

### Net horizontal force required:
F = μ × W  
F = 0.13 × 5383.1  
F = **699.80 N**

---

### Torque required at motor shaft:
Assume wheel radius,  
r = 30 mm = 0.03 m  

T = F × r  
T = 699.80 × 0.03  
T = **20.99 N-m**

---

### Total torque (including F.O.S = 1.5):
T = 20.99 × 1.5  
T = **31.48 N-m**

---

### Motor speed:
N = **150 RPM**

---

### Power required:
P = (2πNT) / 60  

P = (2 × π × 150 × 31.48) / 60  
P ≈ **494.7 W**

---

### THEREFORE:
The motor selected is a **150 RPM BO Motor** capable of producing  
**≥ 31.5 N-m torque** with adequate power rating.

---

## 28BYJ-48 STEPPER MOTOR CALCULATIONS

### Motor specifications:
- Rated voltage: **5V**
- Gear reduction ratio: **64:1**
- Holding torque: **0.03 N-m**
- Rated current: **240 mA**

---

### Required torque (from axis calculation):
T_required = **413 N-mm**  
= **0.413 N-m**

---

### Available torque from motor:
T_available = **0.03 N-m**

---

### Torque comparison:
Safety ratio = T_available / T_required  

= 0.03 / 0.413  
= **0.072**

---

### Result:
Available torque is only **7.2% of the required torque**

---

### THEREFORE:
The **28BYJ-48 stepper motor is NOT suitable** for this application  
as it cannot overcome frictional and back-driving torque.

---

## SERVO MOTOR CALCULATIONS

### Given:
Total mass to be lifted  
= **58.08 gms**

Total force:
58.08 × 9.8 = **569.76 N**

---

### Lever arm length:
r = **40 mm = 0.04 m**

---

### Torque required:
T = F × r  
T = 569.76 × 0.04  
T = **22.79 N-m**

---

### Total torque (including F.O.S = 1.5):
T = 22.79 × 1.5  
T = **34.18 N-m**

---

### Servo torque conversion:
1 kg-cm = 0.098 N-m  

Required torque in kg-cm:
34.18 / 0.098 ≈ **349 kg-cm**

---

### Servo motor specification:
- Typical 9g servo torque: **1–2 kg-cm**
- Current rating: **650 mA**

---

### THEREFORE:
A **9g servo motor is NOT sufficient** for this application.  
A **high-torque servo motor (≥ 350 kg-cm)** is required.

---

## FINAL SUMMARY

| Motor Type | Suitability | Remarks |
|-----------|------------|---------|
| 150 RPM BO Motor | ✔ Suitable | Provides required torque and speed |
| 28BYJ-48 Stepper | ✖ Not Suitable | Very low torque |
| 9g Servo Motor | ✖ Not Suitable | Torque far below requirement |
