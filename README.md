# ASTM C1609 — Synthetic FRC Properties Generator

Interactive web tool for generating synthetic fiber-reinforced concrete (FRC) flexural properties based on ASTM C1609 test data from Arizona State University's Structural Engineering Lab.

🔗 **Live Demo:** [https://Pleesudjai.github.io/synthetic-frc-astm-c1609/](https://YPleesudjai.github.io/synthetic-frc-astm-c1609/)

---

## Overview

This tool generates **20 synthetic FRC specimens** from a pool of 15 experimentally tested beams (6 groups, 2 fiber types). Synthetic properties are sampled using truncated normal distributions calibrated to each group's mean and standard deviation, with physically correlated parameters.

The original dataset comes from ASTM C1609 third-point bending tests on 6 × 6 × 18 in. beams conducted at ASU.

## Test Groups

| Group | Fiber Type    | Dosage (lb/yd³) | Dosage (kg/m³) | n (original) |
|-------|---------------|-----------------|----------------|--------------|
| A     | Polypropylene | 5               | 2.97           | 3            |
| B     | Polypropylene | 7.5             | 4.45           | 3            |
| C     | Polypropylene | 10              | 5.93           | 3            |
| D     | Polypropylene | 14              | 8.31           | 1            |
| E     | Steel         | 50              | 29.66          | 4            |
| F     | Steel         | 65              | 38.57          | 1            |

## Generated Properties

Each synthetic specimen includes the following ASTM C1609 parameters:

| Parameter | Symbol | Unit | Description |
|-----------|--------|------|-------------|
| First-peak strength | f₁ | psi, MPa | Stress at first crack |
| Residual strength at L/150 | f₁₅₀ | psi, MPa | Post-crack residual capacity |
| Toughness at L/150 | T₁₅₀ | psi·in, kPa·mm | Area under load-deflection curve |
| Equivalent flexural ratio | Re,3 | — | f₁₅₀ / f₁ (ductility index) |
| Young's modulus | E | MPa | Estimated elastic modulus |
| Cracking strain | ε_cr | — | f₁ / E |
| Post-crack strain parameter | μ_ε | — | Constitutive model parameter |
| Tension softening ratio | η | — | Post-crack tension retention |

## Generation Methodology

1. **Group statistics** (μ, σ) computed from original ASTM C1609 test results
2. **Truncated normal sampling** with bounds at ±25% of mean for strengths, ±40% for toughness and Re,3
3. **Correlated parameters:** f₁₅₀ = f₁ × Re,3 + noise (preserving physical relationship)
4. **Young's modulus** estimated by fiber type: ~28 GPa (polypropylene), ~32 GPa (steel) with ±2.5 GPa scatter
5. **Derived parameters** (ε_cr, μ_ε, η) computed from sampled values
6. **Reproducible** via seeded PRNG (Mulberry32); adjustable seed for different realizations

For groups with only 1 specimen (D, F), a coefficient of variation of 8% is assumed.

## Features

- Adjustable random seed for reproducible generation
- Download as CSV (synthetic only or combined with original data)
- Toggle display of original experimental data
- Summary statistics by group with CoV
- Dual-unit display (US customary and SI)

## Usage

### Option 1: Open directly
Download `index.html` and open in any browser. No server or build tools required.

### Option 2: GitHub Pages
1. Fork or clone this repository
2. Go to **Settings → Pages → Source: main / root**
3. Access at `https://Pleesudjai.github.io/synthetic-frc-astm-c1609/`

### Option 3: Any static host
Upload `index.html` to Netlify, Vercel, or any web server.

## Technology

Single-file HTML application using:
- React 18 (CDN)
- Tailwind CSS (CDN)
- Babel standalone (in-browser JSX transpilation)
- No build step, no dependencies to install

## References

- ASTM C1609/C1609M — *Standard Test Method for Flexural Performance of Fiber-Reinforced Concrete (Using Beam With Third-Point Loading)*
- Mobasher, B. — *Mechanics of Fiber and Textile Reinforced Cement Composites*, CRC Press
- ACI 544.4R — *Guide to Design with Fiber-Reinforced Concrete*

## Citation

If you use this tool or generated data in your research, please cite:

```
Pleesudjai, C., & Mobasher, B. (2025). Synthetic FRC Property Generator Based on 
ASTM C1609 Pool Data. Arizona State University, Tempe, AZ.
```

## License

MIT License — free to use, modify, and distribute.

---

*Developed at the Structural Engineering Lab, School of Sustainable Engineering and the Built Environment, Arizona State University.*
