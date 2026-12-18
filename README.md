# 2D Stress & Strain Rosette Workbench

An interactive, browser-based tool for **two-dimensional stress analysis** (Mohr's circle, stress transformation) and **strain rosette analysis** (rectangular and delta rosettes). Built as the practical assignment for **EMT 5203 Experimental Stress Analysis**, BSc Mechatronic Engineering, Dedan Kimathi University of Technology (2026/2027).

**🔗 Live application:** `https://<your-username>.github.io/<repository-name>/`
**📦 Source code:** `https://github.com/<your-username>/<repository-name>`

> Single-file application (HTML + CSS + JavaScript). No build step, no dependencies, no server and no data collection.

---

## Table of contents
1. [Features](#1-features)
2. [Quick start](#2-quick-start)
3. [Theory and equations](#3-theory-and-equations)
4. [Sign conventions](#4-sign-conventions)
5. [Assumptions and limitations](#5-assumptions-and-limitations)
6. [Validation](#6-validation)
7. [Using the application](#7-using-the-application)
8. [Project structure](#8-project-structure)
9. [Deployment on GitHub Pages](#9-deployment-on-github-pages)
10. [Use of AI assistance](#10-use-of-ai-assistance)
11. [References](#11-references)
12. [Author and licence](#12-author-and-licence)

---

## 1. Features

### 2D stress analysis
- Inputs: normal stresses σx, σy, shear stress τxy, and an arbitrary plane angle θ (slider or typed value).
- Outputs: principal stresses σ₁, σ₂; principal directions θp; maximum in-plane shear stress τmax and its plane θs; normal and shear stress (σx′, τx′y′, σy′) on the selected plane.
- **Interactive Mohr's circle** showing points X and Y, the principal points, the τmax points, the selected-plane point and the 2θ arc.
- **Rotated stress element** with x–y and x′–y′ axes and arrows showing the true direction of the normal and shear stresses.

### Strain rosette analysis
- Rectangular (0°, 45°, 90°) and delta (0°, 60°, 120°) rosettes.
- Inputs: three gauge strains (µε), Young's modulus E (GPa) and Poisson's ratio ν.
- Outputs: εx, εy, engineering shear strain γxy; principal strains ε₁, ε₂ and direction θp; maximum in-plane shear strain; principal stresses σ₁, σ₂; and σx, σy, τxy under plane stress.
- **Gauge-layout drawing**, **strain Mohr's circle** and a **principal-stress element**.

### Validation
- A built-in **Validation tab** that runs 4 independent hand-calculated cases (29 checks) and reports PASS/FAIL with the error for each quantity.

---

## 2. Quick start

**Online:** open the live link above.

**Locally:** download or clone the repository and open `index.html` in any modern browser.

```bash
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
# then open index.html in your browser (double-click it)
```

The fonts load from Google Fonts. Offline, the app falls back to system fonts and still works.

---

## 3. Theory and equations

### 3.1 Plane stress transformation

Define the average stress, half-difference and Mohr's circle radius:

$$\sigma_{avg}=\frac{\sigma_x+\sigma_y}{2},\qquad d=\frac{\sigma_x-\sigma_y}{2},\qquad R=\sqrt{d^{2}+\tau_{xy}^{2}}$$

**Principal stresses and maximum shear**

$$\sigma_{1,2}=\sigma_{avg}\pm R,\qquad \tau_{max}=R$$

**Principal directions** (angle from the x-axis to the σ₁ direction, counter-clockwise positive):

$$\theta_p=\tfrac{1}{2}\,\mathrm{atan2}\!\left(2\tau_{xy},\;\sigma_x-\sigma_y\right),\qquad \theta_{p2}=\theta_p+90^\circ,\qquad \theta_s=\theta_p+45^\circ$$

Using `atan2` places θp in the correct quadrant for every sign combination (a plain `arctan` would not).

**Stresses on a plane at angle θ**

$$\sigma_{x'}=\sigma_{avg}+d\cos2\theta+\tau_{xy}\sin2\theta$$

$$\tau_{x'y'}=-d\sin2\theta+\tau_{xy}\cos2\theta$$

$$\sigma_{y'}=\sigma_x+\sigma_y-\sigma_{x'}=\sigma_{avg}-d\cos2\theta-\tau_{xy}\sin2\theta$$

### 3.2 Strain transformation and rosettes

The normal strain in a direction θ from the x-axis is:

$$\varepsilon(\theta)=\varepsilon_x\cos^2\theta+\varepsilon_y\sin^2\theta+\gamma_{xy}\sin\theta\cos\theta$$

Writing this for the three gauge angles gives three equations in the unknowns εx, εy, γxy.

**Rectangular rosette (0°, 45°, 90°)**

$$\varepsilon_x=\varepsilon_0,\qquad \varepsilon_y=\varepsilon_{90},\qquad \gamma_{xy}=2\varepsilon_{45}-\varepsilon_0-\varepsilon_{90}$$

**Delta rosette (0°, 60°, 120°).** From ε₆₀ + ε₁₂₀ = ½εx + (3/2)εy and ε₆₀ − ε₁₂₀ = (√3/2)γxy:

$$\varepsilon_x=\varepsilon_0,\qquad \varepsilon_y=\frac{2(\varepsilon_{60}+\varepsilon_{120})-\varepsilon_0}{3},\qquad \gamma_{xy}=\frac{2(\varepsilon_{60}-\varepsilon_{120})}{\sqrt3}$$

**Principal strains** (same form as stress, with γxy/2 playing the role of τxy):

$$\varepsilon_{1,2}=\frac{\varepsilon_x+\varepsilon_y}{2}\pm\sqrt{\left(\frac{\varepsilon_x-\varepsilon_y}{2}\right)^2+\left(\frac{\gamma_{xy}}{2}\right)^2},\qquad \theta_p=\tfrac12\,\mathrm{atan2}\!\left(\gamma_{xy},\;\varepsilon_x-\varepsilon_y\right)$$

$$\gamma_{max}=\varepsilon_1-\varepsilon_2$$

### 3.3 Stresses from strains (isotropic, linear elastic, plane stress)

$$\sigma_x=\frac{E}{1-\nu^2}(\varepsilon_x+\nu\varepsilon_y),\quad \sigma_y=\frac{E}{1-\nu^2}(\varepsilon_y+\nu\varepsilon_x),\quad \tau_{xy}=G\gamma_{xy},\quad G=\frac{E}{2(1+\nu)}$$

$$\sigma_1=\frac{E}{1-\nu^2}(\varepsilon_1+\nu\varepsilon_2),\qquad \sigma_2=\frac{E}{1-\nu^2}(\varepsilon_2+\nu\varepsilon_1)$$

For an isotropic material the principal stress and principal strain directions coincide. The out-of-plane strain is ε₃ = −ν(εx+εy)/(1−ν) (not needed for the in-plane results). **Unit handling:** strains are entered in microstrain (µε = 10⁻⁶) and multiplied by 10⁻⁶ before applying E in MPa.

---

## 4. Sign conventions

| Item | Convention |
|---|---|
| Normal stress / strain | Tension positive, compression negative |
| Shear stress τxy | Positive when it acts in **+y on the +x face** (and −y on the −x face, +x on the +y face, −x on the −y face) |
| Angles θ | Positive **counter-clockwise** from the +x axis; element rotation θ matches circle rotation 2θ (same sense) |
| Principal angle θp | Measured from the x-axis to the σ₁ (or ε₁) direction |
| Mohr's circle axes | Horizontal: σ (or ε). Vertical: τ (or γ/2) **positive downward** (Beer–Johnston convention) |
| Mohr's circle points | X = (σx, τxy) and Y = (σy, −τxy); the diameter XY is drawn dashed |
| Rosette gauge angles | Measured counter-clockwise from gauge A (0°), which is aligned with the x-axis |
| Shear strain | **Engineering** shear strain γxy (= 2 × tensor shear strain), in µrad |
| Units | Stress in MPa, modulus in GPa, strain in µε, angles in degrees |

---

## 5. Assumptions and limitations

- Linear elastic, isotropic, homogeneous material; small strains and rotations.
- **Plane stress** (σz = τxz = τyz = 0), valid at a free surface where strain gauges are bonded.
- The three gauges measure strain at the same point; gauge transverse sensitivity, thermal output, lead-wire effects and gauge-factor corrections are **not** modelled. Inputs are assumed to be corrected strains.
- The delta rosette is assumed to have gauges at exactly 0°, 60° and 120°; the rectangular rosette at 0°, 45° and 90°.
- Results are displayed to 2–3 decimal places; values within about 10⁻¹⁰ of zero are shown as 0.
- Plane-stress analysis only: no 3D stress state, no failure criteria.

---

## 6. Validation

Each case was solved independently by hand from the equations above, then compared with the application. The **Validation tab** in the app repeats these comparisons live (29 checks in total). Pass criterion: |error| ≤ 0.005 MPa (stress), ≤ 0.01 (strain, stress from strain) or ≤ 0.05° (angles); the tolerances allow for rounding of the hand values.

### Case 1: 2D stress (general state)
**Inputs:** σx = 80, σy = 20, τxy = 30 MPa, θ = 30°

**Hand calculation:** σavg = 50, d = 30, R = √(30²+30²) = 42.426; θp = ½ atan(60/60) = 22.5°; σn = 50 + 30 cos 60° + 30 sin 60° = 90.981; τ = −30 sin 60° + 30 cos 60° = −10.981.

| Quantity | Expected | Application |
|---|---|---|
| σ₁ (MPa) | 92.426 | 92.426 |
| σ₂ (MPa) | 7.574 | 7.574 |
| θp (°) | 22.5 | 22.500 |
| θs (°) | 67.5 | 67.500 |
| τmax (MPa) | 42.426 | 42.426 |
| σx′ at 30° (MPa) | 90.981 | 90.981 |
| τx′y′ at 30° (MPa) | −10.981 | −10.981 |

### Case 2: 2D stress (compression and negative shear, tests quadrant handling)
**Inputs:** σx = −50, σy = 30, τxy = −40 MPa, θ = 45°

**Hand calculation:** σavg = −10, d = −40, R = 56.569; θp = ½ atan2(−80, −80) = ½(−135°) = −67.5°; σn = −10 + (−40)cos 90° + (−40) sin 90° = −50; τ = −(−40) sin 90° + (−40) cos 90° = +40.

| Quantity | Expected | Application |
|---|---|---|
| σ₁ (MPa) | 46.569 | 46.569 |
| σ₂ (MPa) | −66.569 | −66.569 |
| θp (°) | −67.5 | −67.500 |
| τmax (MPa) | 56.569 | 56.569 |
| σx′ at 45° (MPa) | −50 | −50.000 |
| τx′y′ at 45° (MPa) | 40 | 40.000 |

### Case 3: Rectangular rosette
**Inputs:** ε₀ = 800, ε₄₅ = 400, ε₉₀ = −200 µε; E = 200 GPa, ν = 0.3

**Hand calculation:** εx = 800, εy = −200, γxy = 2(400) − 800 + 200 = 200; εavg = 300, R = √(500² + 100²) = 509.902; ε₁,₂ = 809.902, −209.902; θp = ½ atan(200/1000) = 5.655°; σ₁ = (200000/0.91)(809.902 + 0.3(−209.902))×10⁻⁶ = 164.16 MPa; σ₂ = 7.27 MPa.

| Quantity | Expected | Application |
|---|---|---|
| εx (µε) | 800 | 800.000 |
| εy (µε) | −200 | −200.000 |
| γxy (µrad) | 200 | 200.000 |
| ε₁ (µε) | 809.902 | 809.902 |
| ε₂ (µε) | −209.902 | −209.902 |
| θp (°) | 5.655 | 5.655 |
| σ₁ (MPa) | 164.16 | 164.16 |
| σ₂ (MPa) | 7.27 | 7.27 |

### Case 4: Delta rosette (constructed from a known strain state)
The gauge readings were generated forward from εx = 600, εy = 200, γxy = −400 µε using ε(θ), giving ε₆₀ = 126.795 and ε₁₂₀ = 473.205 µε. The app must recover the known state.

**Inputs:** ε₀ = 600, ε₆₀ = 126.795, ε₁₂₀ = 473.205 µε; E = 200 GPa, ν = 0.3

**Hand calculation:** εy = (2(600) − 600)/3 = 200; γxy = 2(126.795 − 473.205)/√3 = −400; εavg = 400, R = √(200² + 200²) = 282.843; ε₁,₂ = 682.843, 117.157; θp = ½ atan2(−400, 400) = −22.5°; σ₁ = 157.80 MPa; σ₂ = 70.77 MPa.

| Quantity | Expected | Application |
|---|---|---|
| εx (µε) | 600 | 600.000 |
| εy (µε) | 200 | 200.000 |
| γxy (µrad) | −400 | −400.000 |
| ε₁ (µε) | 682.843 | 682.843 |
| ε₂ (µε) | 117.157 | 117.157 |
| θp (°) | −22.5 | −22.500 |
| σ₁ (MPa) | 157.80 | 157.80 |
| σ₂ (MPa) | 70.77 | 70.77 |

### Additional sanity checks
- **Uniaxial tension** (σx = 100, σy = 0, τ = 0): σ₁ = 100 MPa at θp = 0°, τmax = 50 MPa.
- **Pure shear** (σx = σy = 0, τxy = 50): σ₁ = 50, σ₂ = −50 MPa at θp = 45°.
- **Invariant:** σx′ + σy′ = σx + σy for any θ.

---

## 7. Using the application

1. **Choose a tab**: *2D Stress Analysis*, *Strain Rosette Solver* or *Validation*.
2. **Enter inputs** by typing, or load a benchmark with the preset buttons. On the stress tab, drag the angle slider to rotate the element and watch the matching point travel round Mohr's circle (2θ).
3. **Read results** from the coloured tiles (key values) and the table below them.
4. **Load a validation case** into the app using the *Load in app →* button on the Validation tab, then compare the plots with your own hand sketches.

---

## 8. Project structure

```
.
├── index.html      # complete application (markup, styles, calculation and drawing code)
├── README.md       # this document
└── docs/           # (optional) screenshots used in the README
```

Main functions in `index.html`: `stress()` (transformation and principal values), `rosette()` (gauge reduction to εx, εy, γxy and principal strains), `rStress()` (plane-stress constitutive law), `mohr()` / `element()` / `gauges()` (SVG drawing) and `validate()` (hand-calculation checks).

---

## 9. Deployment on GitHub Pages

1. Push the files to the `main` branch of a **public** repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source = Deploy from a branch**, **Branch = `main`**, **Folder = `/ (root)`**, then **Save**.
4. After 1–2 minutes the site is live at `https://<your-username>.github.io/<repository-name>/`.

No personal data, API keys or credentials are stored in this repository.

---

## 10. Use of AI assistance

This project was developed with the assistance of an AI tool (Claude, by Anthropic), as permitted by the assignment brief. The author reviewed the implementation, verified every equation against the course material, checked the results against independent hand calculations (Section 6), and is able to explain and defend the code. AI assistance included drafting the code and interface; verification caught and corrected a unit-conversion error (strain in µε versus E in MPa) and an arithmetic error in a hand value, which is why the validation tab is part of the application.

---

## 11. References

- Hibbeler, R. C. *Mechanics of Materials*. Pearson (stress and strain transformation, Mohr's circle).
- Beer, F. P., Johnston, E. R., et al. *Mechanics of Materials*. McGraw-Hill (sign conventions for Mohr's circle).
- Dally, J. W. and Riley, W. F. *Experimental Stress Analysis*. (strain gauge rosettes).
- Vishay Precision Group, *Tech Note TN-515: Strain Gage Rosettes*.
- Course notes, EMT 5203 Experimental Stress Analysis, Dedan Kimathi University of Technology.

---

## 12. Author and licence

**Author:** `<Your name>`, `<Registration number>`
**Course:** EMT 5203 Experimental Stress Analysis, BSc Mechatronic Engineering, DeKUT, 2026/2027
**Licence:** MIT (add a `LICENSE` file if you want to publish under it) or "All rights reserved for assessment purposes", as you prefer.
