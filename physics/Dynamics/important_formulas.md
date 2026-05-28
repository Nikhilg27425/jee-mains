# Dynamics — Important Formulas (JEE Mains)

---

## 1. Newton's Laws

| Formula | Meaning |
|---------|---------|
| F = ma | Net force = mass × acceleration |
| J = FΔt = Δp | Impulse = change in momentum |
| p = mv | Linear momentum |
| W = F·d·cosθ | Work done by a force |

---

## 2. Friction

| Formula | Meaning |
|---------|---------|
| f_s(max) = μ_s N | Maximum static friction |
| f_k = μ_k N | Kinetic friction |
| tan λ = μ | Angle of friction |
| tan θ_r = μ_s | Angle of repose |

### On an Inclined Plane (angle θ)
- Normal force: N = mg cosθ
- Component along plane: mg sinθ
- Friction (opposing motion): f = μ mg cosθ
- Net force down the plane: F = mg sinθ − μ mg cosθ = mg(sinθ − μcosθ)
- Acceleration: a = g(sinθ − μcosθ)

---

## 3. Circular Motion

| Formula | Meaning |
|---------|---------|
| v = rω | Linear and angular velocity |
| a_c = v²/r = ω²r | Centripetal acceleration |
| F_c = mv²/r = mω²r | Centripetal force |
| a_t = rα | Tangential acceleration |
| a_total = √(a_c² + a_t²) | Total acceleration |

### Vertical Circle (radius r)
| Position | Minimum Speed | Tension |
|----------|--------------|---------|
| Top | v_top = √(gr) | T = 0 (minimum) |
| Bottom | v_bottom = √(5gr) | T = 6mg (maximum) |
| Side (horizontal) | v = √(3gr) | T = 3mg |

**Relation**: v_bottom² = v_top² + 4gr

### Banking of Roads
$$\tan\theta = \frac{v^2}{rg}$$ (frictionless)

$$v_{max} = \sqrt{rg\cdot\frac{\mu_s + \tan\theta}{1 - \mu_s\tan\theta}}$$

$$v_{min} = \sqrt{rg\cdot\frac{\tan\theta - \mu_s}{1 + \mu_s\tan\theta}}$$

---

## 4. Work, Energy, Power

| Formula | Meaning |
|---------|---------|
| W = Fd cosθ | Work by constant force |
| W = ∫F·dx | Work by variable force |
| KE = ½mv² | Kinetic energy |
| PE (gravity) = mgh | Gravitational PE |
| PE (spring) = ½kx² | Spring PE |
| W_net = ΔKE | Work-energy theorem |
| P = W/t = Fv cosθ | Power |
| P_avg = ΔW/Δt | Average power |

### Work Done by Friction
$$W_f = -\mu mg \cos\theta \cdot d$$

---

## 5. Conservation of Energy

$$KE_i + PE_i = KE_f + PE_f$$ (conservative forces only)

$$KE_i + PE_i = KE_f + PE_f + W_{friction}$$ (with friction)

---

## 6. Momentum & Impulse

| Formula | Meaning |
|---------|---------|
| p = mv | Momentum |
| J = Δp = FΔt | Impulse |
| p_total = constant | Conservation (F_ext = 0) |

---

## 7. Collisions

### Elastic Collision (1D, m₁ hits stationary m₂)
$$v_1' = \frac{m_1 - m_2}{m_1 + m_2}v_1$$

$$v_2' = \frac{2m_1}{m_1 + m_2}v_1$$

### Special Cases (Elastic)
| Condition | Result |
|-----------|--------|
| m₁ = m₂ | v₁' = 0, v₂' = v₁ (velocities exchange) |
| m₁ >> m₂ | v₁' ≈ v₁, v₂' ≈ 2v₁ |
| m₁ << m₂ | v₁' ≈ −v₁, v₂' ≈ 0 |

### Perfectly Inelastic Collision
$$v_{common} = \frac{m_1v_1 + m_2v_2}{m_1 + m_2}$$

$$\Delta KE = \frac{m_1m_2(v_1-v_2)^2}{2(m_1+m_2)}$$ (energy lost)

### Coefficient of Restitution
$$e = \frac{v_2' - v_1'}{v_1 - v_2}$$

---

## 8. Centre of Mass

$$x_{cm} = \frac{m_1x_1 + m_2x_2 + ...}{m_1 + m_2 + ...}$$

$$v_{cm} = \frac{m_1v_1 + m_2v_2}{m_1 + m_2}$$

$$a_{cm} = \frac{F_{ext}}{M_{total}}$$

### CM of Common Bodies
| Body | CM Location |
|------|------------|
| Uniform rod | Midpoint |
| Triangle | 1/3 from base (centroid) |
| Semicircle (radius R) | 4R/3π from center |
| Hemisphere (radius R) | 3R/8 from flat face |
| Cone (height h) | h/4 from base |

---

## 9. Pseudo Force (Non-Inertial Frame)

$$F_{pseudo} = -ma_0$$

Where a₀ = acceleration of the reference frame

---

## 10. Conical Pendulum

$$T = 2\pi\sqrt{\frac{L\cos\theta}{g}}$$

$$\tan\theta = \frac{\omega^2 r}{g} = \frac{v^2}{rg}$$

---

## 11. Motion on Rough Incline

| Condition | Formula |
|-----------|---------|
| Sliding down | a = g(sinθ − μcosθ) |
| Sliding up | a = g(sinθ + μcosθ) [deceleration] |
| Just about to slide | tanθ = μ |
| Pushed up with force F | F = mg(sinθ + μcosθ) |
