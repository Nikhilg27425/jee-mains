# SHM — Important Formulas (JEE Mains)

---

## 1. Basic Equations

| Quantity | Formula |
|----------|---------|
| Displacement | x = A sin(ωt + φ) |
| Velocity | v = Aω cos(ωt + φ) |
| Acceleration | a = −Aω² sin(ωt + φ) = −ω²x |
| Angular frequency | ω = √(k/m) |
| Time period | T = 2π/ω |
| Frequency | f = ω/2π |

---

## 2. Velocity at Displacement x

$$v = \omega\sqrt{A^2 - x^2}$$

- At x = 0 (mean): v_max = Aω
- At x = A (extreme): v = 0

---

## 3. Acceleration

$$a = -\omega^2 x$$

- At x = 0: a = 0
- At x = A: |a|_max = Aω²

---

## 4. Energy Formulas

| Energy | Formula |
|--------|---------|
| Kinetic Energy | KE = ½mω²(A² − x²) |
| Potential Energy | PE = ½mω²x² |
| Total Energy | E = ½mω²A² = ½kA² |
| KE at mean position | KE_max = ½mω²A² |

> **KE = PE when x = A/√2**

---

## 5. Spring-Mass System

$$T = 2\pi\sqrt{\frac{m}{k}}$$

$$f = \frac{1}{2\pi}\sqrt{\frac{k}{m}}$$

### Spring Combinations
| Configuration | k_eff |
|--------------|-------|
| Series | k₁k₂/(k₁+k₂) |
| Parallel | k₁ + k₂ |

### Spring Cut into n equal parts
$$k_{each} = nk$$

---

## 6. Simple Pendulum

$$T = 2\pi\sqrt{\frac{L}{g}}$$

$$f = \frac{1}{2\pi}\sqrt{\frac{g}{L}}$$

- For seconds pendulum: T = 2s → L ≈ 1 m (at g = π² ≈ 9.87 m/s²)

---

## 7. Physical Pendulum (Compound Pendulum)

$$T = 2\pi\sqrt{\frac{I}{mgd}}$$

Where:
- I = moment of inertia about pivot
- d = distance from pivot to center of mass

---

## 8. Torsional Pendulum

$$T = 2\pi\sqrt{\frac{I}{C}}$$

Where C = torsional constant (restoring torque per unit angle)

---

## 9. Liquid in U-tube

$$T = 2\pi\sqrt{\frac{L}{2g}}$$

Where L = total length of liquid column

---

## 10. Phase Relationships

| Quantity | Phase lead over displacement |
|----------|------------------------------|
| Velocity | π/2 (90°) |
| Acceleration | π (180°) |

---

## 11. Time to Reach a Position

If x = A sin(ωt):
- Time to go from mean to x = A/2: t = T/12
- Time to go from mean to x = A/√2: t = T/8
- Time to go from mean to x = A√3/2: t = T/6
- Time to go from mean to x = A: t = T/4

---

## 12. Superposition of SHMs (Same Direction, Same ω)

$$A_{net} = \sqrt{A_1^2 + A_2^2 + 2A_1A_2\cos\delta}$$

$$\tan\phi = \frac{A_2\sin\delta}{A_1 + A_2\cos\delta}$$

Where δ = phase difference

---

## 13. Effective g in Pendulum Problems

| Condition | g_eff |
|-----------|-------|
| Lift accelerating up | g + a |
| Lift accelerating down | g − a |
| Free fall | 0 |
| Horizontal acceleration a | √(g² + a²) |
| Inclined plane (angle θ) | g cosθ |
