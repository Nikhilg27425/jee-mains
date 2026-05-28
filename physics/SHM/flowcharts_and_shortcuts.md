# SHM — Flowcharts & Shortcuts (JEE Mains)

---

## FLOWCHART 1: Identifying SHM

```
Is the motion periodic?
        |
       YES
        |
Is there a restoring force?
        |
       YES
        |
Is F proportional to displacement? (F = -kx)
        |
       YES
        |
    ✅ IT IS SHM
        |
       NO → Not SHM (could be periodic but not SHM)
```

---

## FLOWCHART 2: Finding Time Period

```
What type of system?
        |
   _____|_____
  |           |
Spring     Pendulum
  |           |
T=2π√(m/k)  Simple or Physical?
              |
         _____|_____
        |           |
     Simple      Physical
        |           |
  T=2π√(L/g)  T=2π√(I/mgd)
```

---

## FLOWCHART 3: Energy Problem Strategy

```
Given: displacement x, amplitude A, mass m, ω
        |
Find KE?          Find PE?          Find Total E?
   |                  |                   |
½mω²(A²-x²)      ½mω²x²            ½mω²A²
        |
At what x is KE = PE?
        |
    x = A/√2
```

---

## FLOWCHART 4: Spring Combination

```
Springs connected how?
        |
   _____|_____
  |           |
Series     Parallel
  |           |
1/k = 1/k₁  k = k₁+k₂
    + 1/k₂
  |           |
T = 2π√[m(k₁+k₂)/(k₁k₂)]   T = 2π√[m/(k₁+k₂)]
```

---

## FLOWCHART 5: Pendulum with Changing g

```
Is the pendulum in an accelerating frame?
        |
       YES
        |
Direction of acceleration?
        |
   _____|_______|_______
  |             |       |
Upward       Downward  Horizontal
  |             |       |
g+a           g-a    √(g²+a²)
  |
Use T = 2π√(L/g_eff)
```

---

## ⚡ SHORTCUTS & TRICKS

### Trick 1: Spring Cut into Parts
> If a spring of constant k is cut into n equal parts → each part has k' = **nk**
> If cut in ratio m:n → longer part k' = k(m+n)/n, shorter part k' = k(m+n)/m

### Trick 2: KE = PE Condition
> KE = PE when **x = A/√2** and **v = Aω/√2**
> At this point, KE = PE = E/2 = ¼mω²A²

### Trick 3: Time Fractions (x = A sinωt)
```
Mean → A/2    : T/12
Mean → A/√2   : T/8
Mean → A√3/2  : T/6
Mean → A      : T/4
A/2 → A       : T/6 - T/12 = T/12... wait
A/2 → A       : T/4 - T/12 = T/6
```

### Trick 4: Seconds Pendulum
> T = 2s, L ≈ 1 m (at sea level)
> If T changes by ΔT: ΔT/T = ½(ΔL/L) or ΔT/T = −½(Δg/g)

### Trick 5: Two Springs in Series (Horizontal)
> Equivalent spring constant: k_eq = k₁k₂/(k₁+k₂)
> This is same as resistors in parallel formula!

### Trick 6: Amplitude from Initial Conditions
> If at t=0, x = x₀ and v = v₀:
> **A = √(x₀² + v₀²/ω²)**

### Trick 7: Phase Angle
> x = A sin(ωt + φ)
> At t=0: x₀ = A sinφ and v₀ = Aω cosφ
> → tanφ = x₀ω/v₀

### Trick 8: Superposition
> Two SHMs with same ω, same direction:
> - Phase diff = 0° → A_net = A₁ + A₂ (constructive)
> - Phase diff = 180° → A_net = |A₁ − A₂| (destructive)
> - Phase diff = 90° → A_net = √(A₁² + A₂²)

### Trick 9: Vertical Spring
> Equilibrium extension: x₀ = mg/k
> SHM is about new equilibrium, T = 2π√(m/k) — same as horizontal!
> (Gravity only shifts equilibrium, doesn't change T)

### Trick 10: Reduced Mass (Two-body oscillation)
> T = 2π√(μ/k) where μ = m₁m₂/(m₁+m₂) is the reduced mass

---

## MEMORY AIDS

| Mnemonic | Meaning |
|----------|---------|
| "VMAX at MEAN" | Velocity is maximum at mean position |
| "AMAX at EXTREME" | Acceleration is maximum at extreme |
| "KE+PE = Constant" | Energy conservation in SHM |
| "Series → Softer → Slower" | Series springs → smaller k → larger T |
| "Parallel → Stiffer → Faster" | Parallel springs → larger k → smaller T |
