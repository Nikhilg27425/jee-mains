# Dynamics — Flowcharts & Shortcuts (JEE Mains)

---

## FLOWCHART 1: Solving Any Dynamics Problem

```
Read the problem
        |
Identify all forces on each body
        |
Draw Free Body Diagram (FBD) for each body
        |
Choose coordinate system (along motion is best)
        |
Apply ΣF = ma along each axis
        |
Solve equations simultaneously
        |
Check units and sign of answer
```

---

## FLOWCHART 2: Friction Problem

```
Is the body moving?
        |
   _____|_____
  |           |
 YES          NO
  |           |
Use f_k = μ_k N    Is external force applied?
                        |
                   _____|_____
                  |           |
                 YES          NO
                  |           |
          Is F > μ_s N?    f = 0
                  |
             _____|_____
            |           |
           YES          NO
            |           |
     Body slides     f = F (static friction
     f = μ_k N       balances applied force)
```

---

## FLOWCHART 3: Circular Motion — Finding Centripetal Force

```
Identify the circular path
        |
What forces act on the body?
        |
Resolve forces toward center (inward = positive)
        |
Net inward force = mv²/r
        |
Solve for unknown (v, r, T, N, etc.)
```

---

## FLOWCHART 4: Vertical Circle Problem

```
At what point is the question?
        |
   _____|_______|_______
  |             |       |
 TOP          BOTTOM   SIDE
  |             |       |
T + mg = mv²/r  T - mg = mv²/r   T = mv²/r
  |
Minimum speed at top?
  |
T = 0 → mg = mv²/r → v_min = √(gr)
```

---

## FLOWCHART 5: Collision Type

```
Is kinetic energy conserved?
        |
   _____|_____
  |           |
 YES          NO
  |           |
Elastic    Do bodies stick together?
  |             |
e = 1      _____|_____
          |           |
         YES          NO
          |           |
  Perfectly       Partially
  Inelastic       Inelastic
  (e = 0)        (0 < e < 1)
```

---

## FLOWCHART 6: Work-Energy Theorem

```
Find initial and final KE
        |
W_net = KE_f - KE_i
        |
W_net = W_gravity + W_normal + W_friction + W_applied
        |
Note: W_normal = 0 always (perpendicular to motion)
      W_gravity = mgh (h = height drop, positive if going down)
      W_friction = -f × d (always negative)
```

---

## ⚡ SHORTCUTS & TRICKS

### Trick 1: Atwood Machine
> Two masses m₁ and m₂ over a pulley:
> - a = (m₁ − m₂)g/(m₁ + m₂)
> - T = 2m₁m₂g/(m₁ + m₂)

### Trick 2: Block on Block (Friction)
> If F is applied on upper block (mass m) on lower block (mass M) on frictionless floor:
> - Max F without slipping: F = μmg(1 + m/M) ... use FBD carefully
> - Acceleration of system when slipping: a_lower = μmg/M, a_upper = F/m − μg

### Trick 3: Minimum Speed at Top of Vertical Circle
> v_min(top) = √(gr) — memorize this!
> v_min(bottom) = √(5gr) — memorize this!
> These come from energy conservation + centripetal condition

### Trick 4: Elastic Collision — Equal Masses
> Velocities simply exchange!
> m₁ = m₂ → v₁' = v₂(initial), v₂' = v₁(initial)

### Trick 5: Rocket Propulsion
> F_thrust = v_rel × (dm/dt)
> v = u + v_rel × ln(m₀/m) [Tsiolkovsky equation]

### Trick 6: Angle of Repose = Angle of Friction
> tan θ_r = μ_s = tan λ
> So θ_r = λ (angle of repose = angle of friction)

### Trick 7: Conical Pendulum Period
> T = 2π√(L cosθ/g) = 2π√(h/g) where h = L cosθ = vertical height
> Note: T is independent of mass!

### Trick 8: Banking Without Friction
> v_optimal = √(rg tanθ)
> At this speed, no friction needed regardless of μ

### Trick 9: CM Doesn't Move (No External Force)
> m₁Δx₁ + m₂Δx₂ = 0
> If one body moves right by x, other moves left by (m₁/m₂)x

### Trick 10: Impulse Approximation
> During very short collision time, displacement is negligible
> Only impulsive forces (very large, short duration) change momentum significantly
> Gravity and friction are non-impulsive during collision

### Trick 11: Work Done by Normal Force
> Always ZERO (N ⊥ displacement for surfaces)
> Exception: If surface itself moves (e.g., elevator floor)

### Trick 12: Power of Engine on Incline
> P = Fv = (mg sinθ + μmg cosθ) × v (at constant speed)

---

## FREE BODY DIAGRAM TIPS

```
Step 1: Isolate the body
Step 2: Draw ALL forces:
        - Weight (mg) → downward
        - Normal (N) → perpendicular to surface
        - Friction (f) → along surface, opposing motion
        - Tension (T) → along string, away from body
        - Applied force (F) → as given
Step 3: Never draw pseudo forces unless in non-inertial frame
Step 4: Resolve along convenient axes
Step 5: Apply ΣF = ma
```

---

## COMMON MISTAKES

| Mistake | Correction |
|---------|-----------|
| Taking N = mg always | N = mg only on horizontal surface with no vertical forces |
| Centripetal force as extra force | It's the net inward force, not additional |
| Forgetting friction on incline | Always check if μ is given |
| Using wrong e in collision | e = 1 (elastic), e = 0 (perfectly inelastic) |
| Action-reaction canceling | They act on different bodies, never cancel |
| Momentum not conserved | Check if F_ext = 0 before applying conservation |

---

## MEMORY AIDS

| Mnemonic | Meaning |
|----------|---------|
| "FBD First, Always" | Draw free body diagram before any equation |
| "Centripetal = Net Inward" | Don't add extra centripetal force |
| "e=1 Elastic, e=0 Stick" | Coefficient of restitution values |
| "μ_s > μ_k" | Static friction > kinetic friction |
| "Top: v=√gr, Bottom: v=√5gr" | Vertical circle minimum speeds |
