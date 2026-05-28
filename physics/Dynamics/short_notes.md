# Dynamics — Short Notes (JEE Mains)

> Dynamics = Study of motion AND its causes (forces)
> Covers: Newton's Laws, Friction, Circular Motion, Work-Energy, Momentum

---

## Newton's Laws

### First Law (Law of Inertia)
A body remains at rest or in uniform motion unless acted upon by an external net force.
- Defines **inertia** and **inertial frame of reference**
- No net force → no acceleration (not necessarily no velocity!)

### Second Law
$$\vec{F}_{net} = m\vec{a}$$
- Force is a vector; apply component-wise
- Impulse: J = FΔt = Δp

### Third Law
Every action has an equal and opposite reaction.
- Forces act on **different bodies** (never cancel each other)
- Action-reaction pairs are always of the same type

---

## Friction

### Types
| Type | Formula | When |
|------|---------|------|
| Static | f_s ≤ μ_s N | Body at rest |
| Kinetic | f_k = μ_k N | Body sliding |
| Rolling | f_r = μ_r N | Body rolling |

- μ_s > μ_k > μ_r (always)
- Friction is **independent of contact area** (for flat surfaces)
- Friction depends on **normal force** and **nature of surfaces**

### Angle of Friction (λ)
tan λ = μ → λ = angle of resultant of N and f with normal

### Angle of Repose (θ_r)
tan θ_r = μ_s → minimum angle of incline for sliding to begin

---

## Circular Motion

### Uniform Circular Motion
- Speed constant, direction changes → acceleration exists
- Centripetal acceleration: a_c = v²/r = ω²r (toward center)
- Centripetal force: F_c = mv²/r (not a new force — provided by existing forces)

### Non-Uniform Circular Motion
- Both speed and direction change
- Tangential acceleration: a_t = dv/dt
- Total acceleration: a = √(a_c² + a_t²)

### Banking of Roads
$$\tan\theta = \frac{v^2}{rg}$$
(for ideal banking, no friction needed)

With friction:
$$v_{max} = \sqrt{rg\frac{\mu + \tan\theta}{1 - \mu\tan\theta}}$$

---

## Work, Energy, Power

### Work
W = F·d·cosθ (dot product of force and displacement)
- Positive work: force and displacement in same direction
- Negative work: force and displacement in opposite direction
- Zero work: force ⊥ displacement

### Work-Energy Theorem
$$W_{net} = \Delta KE = \frac{1}{2}mv_f^2 - \frac{1}{2}mv_i^2$$

### Power
P = W/t = F·v·cosθ

---

## Conservation of Energy
- Conservative forces: work done is path-independent (gravity, spring, electrostatic)
- Non-conservative forces: work done is path-dependent (friction, air resistance)
- For conservative forces: KE + PE = constant

---

## Linear Momentum & Collisions

### Conservation of Momentum
If F_ext = 0 → p_total = constant

### Types of Collisions
| Type | e | KE | Momentum |
|------|---|-----|----------|
| Perfectly elastic | 1 | Conserved | Conserved |
| Perfectly inelastic | 0 | Not conserved | Conserved |
| Partially elastic | 0 < e < 1 | Not conserved | Conserved |

**Coefficient of restitution**: e = (relative velocity of separation)/(relative velocity of approach)

---

## Centre of Mass
- r_cm = (m₁r₁ + m₂r₂)/(m₁ + m₂)
- For symmetric bodies: CM is at geometric center
- CM of system moves as if all external forces act on it
- Internal forces don't affect CM motion

---

## Pseudo Force (Non-Inertial Frames)
When observing from an accelerating frame, add pseudo force = −ma (opposite to frame's acceleration) on every object.

---

## Key Concepts to Remember
1. Normal force is not always equal to mg
2. Tension in a string is same throughout (massless, inextensible string)
3. For connected bodies, acceleration is same (if string doesn't break)
4. Centripetal force is not a separate force — it's the net inward force
5. At the top of a vertical circle: minimum speed = √(gr) for maintaining contact
