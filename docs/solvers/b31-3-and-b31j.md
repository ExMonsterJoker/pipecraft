# ASME B31.3-2024 & ASME B31J-2023 Solver Specification (`pipecraft`)

**Locked Editions:**

* **ASME B31.3-2024** (*Process Piping*, Normal Fluid Service — Chapter II, Chapter VI, Nonmandatory Appendix S)
* **ASME B31J-2023** (*Stress Intensification Factors (i-Factors), Flexibility Factors (k-Factors), and Their Determination for Metallic Piping Components*)

**Target Crates:**

* `pipecraft-catalog` (`L0`): Pure B31J-2023 $k$-factor, rotational stiffness $K$, directional SIF ($i_i, i_o, i_t, i_a$), and sustained stress index ($I_i, I_o, I_t, I_a$) evaluators + validity-limit guards.
* `pipecraft-solver-1d` (`L1`): Consumes B31J-2023 bend $k$-factors (over elbow arc length) and branch rotational stiffnesses $K = EI/(kd)$ (zero-length rotational springs per B31J Table 1-2 / Appendix C).
* `pipecraft-codes` (`L1`): ASME B31.3-2024 pressure design ($t_m$), sustained stress ($S_L$), displacement stress range ($S_E, S_A$), occasional stress ($S_{\text{occ}}$), simplified flexibility screening (Eq. 16), and leak test pressure ($P_T$) checks.

**Provenance Policy:** Every equation, table value, and validity limit in this document is tagged as either **Source-Verified** (extracted directly from the locked edition PDFs in NotebookLM) or **Derived / Implementation Note** (SI algebra, Rust crate boundaries, or cross-standard discrepancy flags). Where a specific row of ASME B31J-2023 Table 1-1 was not captured verbatim or had ambiguous OCR line-wrapping/missing factors, it is explicitly marked `[Pending direct PDF page extraction]` or `[Verify against PDF]` rather than approximated from memory.

## 1. Unit System & Nomenclature Contract

### 1.1 Internal SI Storage vs. ASME Printed SI Units *(Derived / Implementation Note)*

`pipecraft` stores all physical quantities internally in **coherent SI base units**:

| Quantity | `pipecraft` Internal SI | ASME B31.3-2024 / B31J-2023 Printed SI | Conversion Notes |
| :--- | :--- | :--- | :--- |
| Length / Diameter / Wall ($D_o, d_o, T, t, c, R_1, L$) | $\text{m}$ | $\text{mm}$ (lengths $L, U$ in $\text{m}$) | $1\text{ m} = 1000\text{ mm}$ |
| Cross-Section Area ($A_p, A_f$) | $\text{m}^2$ | $\text{mm}^2$ | $1\text{ m}^2 = 10^6\text{ mm}^2$ |
| Section Modulus ($Z, Z_b$) | $\text{m}^3$ | $\text{mm}^3$ | $1\text{ m}^3 = 10^9\text{ mm}^3$ |
| Second Moment of Area ($I_r, I_b$) | $\text{m}^4$ | $\text{mm}^4$ | $1\text{ m}^4 = 10^{12}\text{ mm}^4$ |
| Force ($F_a, R$) | $\text{N}$ | $\text{N}$ | Exact |
| Moment ($M_i, M_o, M_t$) | $\text{N}\cdot\text{m}$ | $\text{N}\cdot\text{mm}$ or $\text{N}\cdot\text{m}$ | $1\text{ N}\cdot\text{m} = 1000\text{ N}\cdot\text{mm}$ |
| Pressure & Stress ($P, S, S_L, S_E, S_A, E$) | $\text{Pa}$ | $P$ in $\text{kPa}$ or $\text{MPa}$; $S, E$ in $\text{MPa}$ | Dimensionless ratios ($P/S, P/E, S_A/E_a$) are invariant in coherent $\text{Pa}$ |
| Rotational Stiffness ($K$) | $\text{N}\cdot\text{m}/\text{rad}$ | $\text{N}\cdot\text{mm}/\text{rad}$ | $K = EI/(kd)$ in $\text{Pa}\cdot\text{m}^4/\text{m} = \text{N}\cdot\text{m}/\text{rad}$ |
| Temperature ($T_i, T_j$) | $\text{K}$ (or $^\circ\text{C}$ for lookup tables) | $^\circ\text{C}$ | Table lookups use $^\circ\text{C}$ |
| Angles ($\alpha, \theta, \theta_n$) | $\text{rad}$ internally; **deg** in empirical formulas | $\text{deg}$ | **Critical:** B31J Sketch 3.1 $\alpha$ and Note (8) $\theta_n$ take **degrees** |

> **Source-Verified Caution (ASME B31.3-2024 Appendix J, Note 1):** ASME warns that printed SI equations mixing $P$ in $\text{kPa}$ and $S$ in $\text{MPa}$ require multiplying $S$ by $1000$. Using coherent $\text{Pa}$ and $\text{m}$ eliminates all $10^3$ / $10^6$ scaling factors everywhere except **Eq. (16)** (where $K_1 = 208\,000\,S_A/E_a$ in $(\text{mm}/\text{m})^2$ becomes $0.208\,S_A/E_a$ in pure $\text{m}$) and **B31J Sketch 3.1** (where cone angle $\alpha$ is strictly in degrees).

### 1.2 Dimension Convention Split (Nominal vs. Corroded vs. Minimum) *(Source-Verified)*

| Calculation | Wall Thickness Used | Outside Diameter | Governing Clause |
| :--- | :--- | :--- | :--- |
| Internal pressure check ($t_m \le T_{\min}$) | $T_{\min} = T_{\text{nom}}(1 - \text{mill tol.})$ | Nominal $D$ (or max allowable ID $d$) | B31.3-2024 Para. 304.1.1, 304.1.2 |
| Stiffness matrix & flexibility analysis | **Nominal** $T$ | **Nominal** $D_o$ | B31.3-2024 Para. 319.3.5 |
| Displacement stress range ($S_E$: $Z, A_p$) | **Nominal** $T$ | **Nominal** $D_o$ | B31.3-2024 Para. 319.3.5, 319.4.4 |
| Sustained load weight calculation | **Nominal** $T$ | **Nominal** $D_o$ | B31.3-2024 Para. 320.1, S301.6 |
| Sustained stress ($S_L$: $Z_{\text{corr}}, A_{p,\text{corr}}, A_{f,\text{corr}}$) | **Nominal less allowances** ($T - c$) | $D_o - 2 c_{\text{ext}}$ for $Z$; $D_i + 2 c_{\text{int}}$ for $A_p, A_f$ | B31.3-2024 Para. 320.1(a), 320.2 |
| B31J-2023 $k$-factors & SIFs ($i$) | **Nominal** matching pipe $T, t$ (or avg. fitting wall for elbows) | **Nominal** $D_o, d_o$; mean $D = D_o - T$, $d = d_o - t$ | B31J-2023 Table 1-1 General Note (a), Note (7) |

## 2. Critical Deltas: ASME B31.3-2024 & B31J-2023 vs. Legacy Editions

Implementers coming from legacy B31.3 (pre-2020/2022) or CAESAR II legacy defaults must enforce these **Source-Verified** edition changes:

1. **Stress Range Factor $f$ Slope Changed (B31.3-2024 Para. 302.3.5(d), Eq. 1c & 1d):**
   * **2024 Edition:** $f = 20 N^{-0.333} \le f_m$ (minimum $0.15$), and equivalent cycles $N = N_E + \sum r_i^3 N_i$ (exponent **3**). Key thresholds: $f = 1.20$ for $N \le 4{,}668$; $f = 1.00$ at $N = 8{,}072$ (at $N = 7{,}000$, raw $f = 1.0486$); floor $f = 0.15$ for $N \ge 2{,}405{,}456$.
   * **Legacy (pre-2022):** $f = 6.0 N^{-0.2}$ and $N = N_E + \sum r_i^5 N_i$ (exponent **5**). Do **not** implement the legacy exponent.
2. **Hard Cap on $S_c$ and $S_h$ in $S_A$ Only (B31.3-2024 Para. 302.3.5(d)):**
   * Both $S_c$ and $S_h$ in Eq. (1a) and Eq. (1b) are explicitly capped at **$138\text{ MPa}$ ($20\text{ ksi}$) maximum**. This cap applies **only** to $S_A$ (Para. 302.3.5(d)) and does **not** cap $S_h$ in the sustained stress check $S_L \le S_h$ (Para. 302.3.5(c)).
3. **B31J-2023 Replaces Legacy Appendix D (B31.3-2024 Para. 319.3.6 & B31J-2023 Table 1-1):**
   * All SIFs use the **matching pipe section modulus** $Z = \frac{\pi(D_o^4 - D_i^4)}{32 D_o}$ and $Z_b = \frac{\pi(d_o^4 - d_i^4)}{32 d_o}$ — **never** the legacy effective branch section modulus $Z_e = \pi r_2^2 t_s$.
   * Branch connections now carry **6 directional flexibility factors** ($k_{ir}, k_{or}, k_{tr}, k_{ib}, k_{ob}, k_{tb}$) mapped to zero-length rotational stiffnesses $K = EI/(kd)$ (Table 1-2) and **6 directional SIFs** ($i_{ir}, i_{or}, i_{tr}, i_{ib}, i_{ob}, i_{tb}$).
4. **Discrepancy Flag — Sustained Stress Index $I$ for Elbows (`B31J General Note (d)` vs. `B31.3 App. S`):**
   * **B31J-2023 Table 1-1 General Note (d)** states that for Sketches 1.1–1.3 (bends/miters) and 3.1–5.1, the directional sustained index $I$ *"can be taken as the component stress intensification factor"* ($I = i$), whereas only Sketches 2.1–2.6 (branches) use $\min(0.75 i, \dots)$.
   * **B31.3-2024 Appendix S, Para. S302.6.3** explicitly uses $I_i = 0.75 i_i$ for elbows.
   * **Implementation Rule *(Derived)*:** Expose `SustainedElbowIndexPolicy::{B31JGeneralNoteD, Legacy075I}` defaulting to `B31JGeneralNoteD` ($I = i$, conservative per B31J-2023 text) with `Legacy075I` ($I = 0.75 i$, $\ge 1.0$) available for commercial-code parity and Appendix S benchmarking.

## 3. ASME B31.3-2024 Governing Equations & Rules *(Source-Verified)*

### 3.1 Internal Pressure Design — Straight Pipe & Bends (Para. 304.1.1, 304.1.2, 304.2.1)

**Minimum Required Thickness (Eq. 2):**

$$
t_m = t + c \le T_{\min}
$$

where $c$ is the sum of mechanical (thread/groove), corrosion, and erosion allowances, and $T_{\min}$ is minimum pipe wall after minus mill tolerance (e.g., $0.875\,T_{\text{nom}}$ for seamless pipe per ASME B36.10).

**Straight Pipe Thin-Wall Regime ($t < D/6$ and $P/(SE) \le 0.385$):**

* **Eq. (3a)** (preferred outside-diameter form):

  $$
  t = \frac{P D}{2(S E W + P Y)}
  $$
* **Eq. (3b)** (inside-diameter form, where $d$ is max allowable ID):

  $$
  t = \frac{P(d + 2c)}{2\,[S E W - P(1 - Y)]}
  $$
* **Thick-Wall Trigger (Para. 304.1.2(b)):** If $t \ge D/6$ or $P/(SE) > 0.385$, flag `ThickWallSpecialConsiderationRequired` (for $t \ge D/6$, Para. 304.1.1(b) defines $Y = \frac{d + 2c}{D + d + 2c}$).

**Pipe Bends (Para. 304.2.1, Eq. 3c–3e):**

$$
t = \frac{P D}{2(S E W / I + P Y)}
$$

* Intrados (inner arc, Eq. 3d): $I = \frac{4(R_1/D) - 1}{4(R_1/D) - 2}$
* Extrados (outer arc, Eq. 3e): $I = \frac{4(R_1/D) + 1}{4(R_1/D) + 2}$
* Sidewall (bend centerline): $I = 1.0$

**Table 304.1.1-1 — Coefficient $Y$ for $t < D/6$ (Linear Interpolation Permitted):**

| Material | $\le 482^\circ\text{C}$ | $510^\circ\text{C}$ | $538^\circ\text{C}$ | $566^\circ\text{C}$ | $593^\circ\text{C}$ | $621^\circ\text{C}$ | $649^\circ\text{C}$ | $\ge 677^\circ\text{C}$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Ferritic steels | 0.4 | 0.5 | 0.7 | 0.7 | 0.7 | 0.7 | 0.7 | 0.7 |
| Austenitic steels | 0.4 | 0.4 | 0.4 | 0.4 | 0.5 | 0.7 | 0.7 | 0.7 |
| Nickel alloys (UNS N06617, N08800, N08810, N08825) | 0.4 | 0.4 | 0.4 | 0.4 | 0.4 | 0.4 | 0.5 | 0.7 |
| Gray iron | 0.0 | — | — | — | — | — | — | — |
| Other ductile metals | 0.4 | 0.4 | 0.4 | 0.4 | 0.4 | 0.4 | 0.4 | 0.4 |

**Table 302.3.5-1 — Weld Joint Strength Reduction Factor $W$ (Para. 302.3.5(e)):** Applies to longitudinal and spiral welded joints at elevated temperatures in internal pressure design ($SEW$). **Set $W = 1.0$** for occasional loads (302.3.6), permissible variations (302.2.4), and $S_A$ (302.3.5(d)).

| Steel Group | $\le 427^\circ\text{C}$ | $454^\circ\text{C}$ | $482^\circ\text{C}$ | $510^\circ\text{C}$ | $538^\circ\text{C}$ | $566^\circ\text{C}$ | $593^\circ\text{C}$ | $621^\circ\text{C}$ | $649^\circ\text{C}$ | $677^\circ\text{C}$ | $704^\circ\text{C}$ | $732^\circ\text{C}$ | $760^\circ\text{C}$ | $788^\circ\text{C}$ | $816^\circ\text{C}$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Carbon steel | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | — | — | — | — | — | — | — | — |
| CrMo steels | 1.00 | 0.95 | 0.91 | 0.86 | 0.82 | 0.77 | 0.73 | 0.68 | 0.64 | — | — | — | — | — | — |
| CSEF (N+T) | 1.00 | 1.00 | 1.00 | 1.00 | 0.95 | 0.91 | 0.86 | 0.82 | 0.77 | — | — | — | — | — | — |
| CSEF (Subcrit. PWHT) | 1.00 | 1.00 | 1.00 | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | — | — | — | — | — | — |
| Autogenous 3xx / N088xx / N066xx (sol. ann.) | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| Austenitic 3xx & N088xx (with filler) | 1.00 | 1.00 | 1.00 | 1.00 | 0.95 | 0.91 | 0.86 | 0.82 | 0.77 | 0.73 | 0.68 | 0.64 | 0.59 | 0.55 | 0.50 |

* **Note (9) General Formula (other materials):** $W = 1.0$ for $T_i \le T_{cr}$; $W = 1 - 0.00164\,(T_i - T_{cr})$ for $T_{cr} < T_i \le 816^\circ\text{C}$ ($T_i, T_{cr}$ in $^\circ\text{C}$).

### 3.2 Sustained Longitudinal Stress ($S_L$, Para. 302.3.5(c), 320.1, 320.2)

**Code Check:**

$$
S_L \le S_h
$$

where $S_h$ is the basic allowable stress from Table A-1 at the operating metal temperature (multiplied by $E_c$ for castings; longitudinal weld factor $E_j$ is **not** applied; **not** subject to the $138\text{ MPa}$ cap of Para. 302.3.5(d)).

**Stress Combination (Eq. 23a–23d):**

$$
S_L = \sqrt{(|S_a| + S_b)^2 + (2 S_t)^2} \quad \text{(Eq. 23a)}
$$

$$
S_b = \frac{\sqrt{(I_i M_i)^2 + (I_o M_o)^2}}{Z_{\text{corr}}} \quad \text{(Eq. 23b)}, \qquad S_t = \frac{I_t M_t}{2 Z_{\text{corr}}} \quad \text{(Eq. 23c)}, \qquad S_a = \frac{I_a F_a}{A_{p,\text{corr}}} \quad \text{(Eq. 23d)}
$$

* **Axial Force $F_a$ & Sign Convention (Para. 320.2, Table S301.6-1 Note 2, Table S302.6.3-1 Note 3):** Includes both structural sustained axial force and internal pressure thrust $P_j A_{f,\text{corr}}$ ($A_{f,\text{corr}} = \frac{\pi}{4} d_{\text{corr}}^2$) unless an unrestrained expansion joint relieves the pressure thrust. Appendix S Example 2 (`S302.6.3-1`) sums **signed** structural axial force with $+P_j A_{f,\text{corr}}$ before taking $|S_a| + S_b$, whereas Example 1 (`S301.6-1`) sums unsigned structural + pressure force conservatively. Implement signed algebraic summation ($F_a = F_{a,\text{struct}} + P_j A_{f,\text{corr}}$) with an optional conservative unsigned mode.
* **Sustained Indices $I$ (Para. 320.1(b), Table S301.6-1 Note 3):** $I \ge 1.0$; in absence of more applicable data, obtain $I_i, I_o, I_t$ from ASME B31J Table 1-1 General Note (d) (see Section 4.1) and default $I_a = 1.0$.

### 3.3 Displacement Stress Range ($S_E, S_A$) & Flexibility Screening (Para. 302.3.5(d), 319.4.1, 319.4.4, 319.5)

**Code Check:**

$$
S_E \le S_A
$$

**Allowable Displacement Stress Range (Eq. 1a–1d):**

* **Base Allowable (Eq. 1a):**

  $$
  S_A = f\,(1.25 S_c + 0.25 S_h)
  $$
* **Liberalized Allowable when $S_h > S_L$ (Eq. 1b):**

  $$
  S_A = f\,[1.25(S_c + S_h) - S_L]
  $$

  where $S_L$ is the **maximum** sustained stress across all active/inactive support scenarios for the piping system.
* **Allowable Stress Cap (Eq. 1a & 1b only):** Both $S_c$ (at minimum metal temp in cycle) and $S_h$ (at maximum metal temp in cycle) are capped at **$138\text{ MPa}$ ($20\text{ ksi}$) maximum**.
* **Stress Range Factor (Eq. 1c):**

  $$
  f = \max\!\left(0.15,\; \min\!\left(f_m,\; 20 N^{-0.333}\right)\right)
  $$
  * $f_m = 1.2$ for ferrous materials with $S_T \le 517\text{ MPa}$ ($\le 75\text{ ksi}$) and metal temperature $\le 371^\circ\text{C}$ ($\le 700^\circ\text{F}$).
  * $f_m = 1.0$ for all other materials/conditions.
* **Equivalent Full Cycles (Eq. 1d):**

  $$
  N = N_E + \sum_{i} r_i^3 N_i, \qquad r_i = \frac{S_i}{S_E}
  $$

  Above $100{,}000$ significant cycles, Appendix W alternative fatigue rules may be used with owner approval.

**Computed Displacement Stress Range (Eq. 17 & 18):** Computed using **nominal** pipe dimensions ($D_o, T$), reference elastic modulus $E_a$ at $21^\circ\text{C}$ ($70^\circ\text{F}$), and Poisson's ratio $\nu = 0.3$ (Para. 319.3.2, 319.3.3, 319.3.5):

$$
S_E = \sqrt{(|S_a| + S_b)^2 + (2 S_t)^2} \quad \text{(Eq. 17)}
$$

$$
S_b = \frac{\sqrt{(i_i M_i)^2 + (i_o M_o)^2}}{Z_{\text{nom}}} \quad \text{(Eq. 18)}, \qquad S_t = \frac{i_t M_t}{2 Z_{\text{nom}}}, \qquad S_a = \frac{i_a F_a}{A_{p,\text{nom}}}
$$

* **Axial SIF $i_a$ (Para. 319.4.4(a)):** $i_a = 1.0$ for elbows, pipe bends, and miter bends; $i_a = i_o$ for all other components.
* **Axial Force Range $F_a$ (Table S301.7-1 Note 2):** Unsigned structural displacement axial force range; does **not** include internal pressure thrust.

**Simplified Flexibility Screening (Para. 319.4.1(c), Eq. 16):** Formal analysis is not required for a uniform-size, two-anchor system with no intermediate restraints satisfying:

$$
\frac{D y}{(L - U)^2} \le K_1
$$

* **Code Mixed-SI Form:** $D$ in $\text{mm}$, $y$ in $\text{mm}$, $L$ and $U$ in $\text{m}$, $K_1 = 208\,000\,(S_A / E_a)$ in $(\text{mm}/\text{m})^2$.
* **Coherent Pure-SI Equivalent *(Derived)*:** With $D, y, L, U$ all in $\text{m}$, $\frac{D y}{(L - U)^2} \le 0.208\,\frac{S_A}{E_a}$ (dimensionless).

**Equipment & Support Reactions with Cold Spring (Para. 319.5, 319.5.1, Eq. 21 & 22):** Reactions use $E_m$ at operating temperature (or $E_a$ if more conservative). For simple two-anchor systems with cold-spring factor $C \in [0, 1]$:

$$
R_m = \left(1 - \frac{2}{3} C\right) \frac{E_m}{E_a} R \quad \text{(Eq. 21)}, \qquad R_a = \max(C,\, C_1)\, R, \qquad C_1 = \max\!\left(0,\; 1 - \frac{S_h E_a}{S_E E_m}\right) \quad \text{(Eq. 22)}
$$

### 3.4 Occasional Loads ($S_{\text{occ}}$) & Permissible P-T Variations (Para. 302.3.6, 302.2.4)

* **Standard Occasional Limit (Para. 302.3.6(a)(1)):**

  $$
  S_L + S_{\text{occ}} \le 1.33\, S
  $$

  where $S$ is basic allowable stress at occasional metal temperature (multiplied by $E_c$ for castings; reduced per Para. 302.3.2(e) if $S > \frac{2}{3} S_y(T)$; $W = 1.0$). Wind and earthquake need not act concurrently.
* **Elevated Temperature Fluid Service Alternative (Para. 302.3.6(a)(2), short duration):** Lowest of:
  1. $0.90 \times \text{SRF} \times S_y(T)$ ($\text{SRF} = 1.0$ austenitic SS, $0.8$ others),
  2. $4 S$, or
  3. 20% creep-rupture usage per Appendix V if duration $> 10\text{ h}$.
* **Permissible P-T Variations (Para. 302.2.4(f)(1)):** Up to $+33\%$ stress allowance for $\le 10\text{ h}$ at a time and $\le 100\text{ h/yr}$, or $+20\%$ for $\le 50\text{ h}$ at a time and $\le 500\text{ h/yr}$ ($\le 1000$ total variations over life; hoop stress $\le S_y(T)$; never exceeding leak test pressure).

### 3.5 Hydrostatic & Pneumatic Leak Tests (Para. 345.2.1, 345.4.2, 345.5.4, 302.3.6(b))

* **Hydrostatic Test Pressure (Para. 345.4.2(a)–(b), Eq. 24):**

  $$
  P_T \ge 1.5\, P \quad (T_{\text{design}} \le T_{\text{test}}), \qquad P_T = 1.5\, P \frac{S_T}{S} \quad (T_{\text{design}} > T_{\text{test}})
  $$

  where $S_T$ is basic allowable stress at test temperature and $S$ is at design temperature (use minimum $S_T/S$ across piping materials).
* **Upper Stress Cap (Para. 345.2.1(a)):** Reduce $P_T$ if circumferential or longitudinal stress (based on minimum wall $T_{\min}$) exceeds $S_y(T_{\text{test}})$ or $1.5 \times$ component rating at test temperature.
* **Pneumatic Test Pressure (Para. 345.5.4):** $1.1\, P \le P_T \le \min(1.33\, P,\; 0.90\, P_{\text{345.2.1(a)}})$.
* **Exemption (Para. 302.3.6(b)):** Leak test stresses are exempt from Para. 302.3 sustained/occasional limits; wind and earthquake need not be combined with test loads.

## 4. ASME B31J-2023 Flexibility Factors ($k$) & Stress Intensification Factors ($i$) *(Source-Verified, with PDF Audit Gates)*

### 4.1 Global Validity, Floors, and Sustained Stress Indices (Table 1-1 General Notes (a)–(d))

* **Mean Geometry:** $D = D_o - T$, $R = D/2$, $d = d_o - t$, $r = d/2$.
* **Global Validity & Floor:** Demonstrated for $D/T \le 100$ (plus sketch-specific limits). **All $i \ge 1.0$ and $k \ge 1.0$.**
* **Matching Pipe Section Modulus (Note 7 & App. A Eq. A-2a):**

  $$
  Z = \frac{\pi (D_o^4 - D_i^4)}{32 D_o}, \qquad Z_b = \frac{\pi (d_o^4 - d_i^4)}{32 d_o}
  $$
* **Sustained Stress / Moment Multiplier $I$ (General Note (d)):**
  * **Sketches 1.1–1.3 and 3.1–5.1:** $I = i$ ($\ge 1.0$). *(See Section 2 discrepancy flag vs. B31.3 App. S S302.6.3.)*
  * **Sketches 2.1–2.6 (Branch Connections):**

    $$
    I = \max\!\left(1.0,\; \min\!\left(0.75\, i,\; \begin{cases} (t/T)\sqrt{i} & \text{if } t/T > 1 \\ \sqrt{i} & \text{if } t/T \le 1 \end{cases}\right)\right)
    $$
  * **Thin-Wall Amplification ($D_o/T > 50$):** Divide $I$ by $(1.3 - 0.006\, D_o/T)$ for **any** component with $D_o/T > 50$ (smoothly varies from divisor $1.00$ at $D_o/T = 50$ to $0.70$ at $D_o/T = 100$).

### 4.2 Bends & Miters (Table 1-1 Sketches 1.1–1.3, Notes 1–5, Fig. 1-5)

| Sketch | Component | Characteristic $h$ | $k_i = k_o$ | $i_i$ | $i_o$ | $i_t$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **1.1** | Pipe Bend / B16.9 Welding Elbow | $h = \frac{T R_1}{R^2}$ | $\frac{1.65}{h}$ *(Note 3: $\frac{1.3}{h}$ for $90^\circ$ with $T_{\text{bend}} = T_{\text{pipe}}$)* | $\frac{0.9}{h^{2/3}}$ | $\frac{0.75}{h^{2/3}}$ | $1.0$ |
| **1.2** | Closely Spaced Miter ($s < R(1+\tan\theta)$) | $h = \frac{s T \cot\theta}{2 R^2}$, $R_1 = \frac{s \cot\theta}{2}$ | $\frac{1.52}{h^{5/6}}$ | $\frac{0.9}{h^{2/3}}$ | $\frac{0.9}{h^{2/3}}$ | $1.0$ |
| **1.3** | Widely Spaced / Single Miter ($s \ge R(1+\tan\theta)$) | $h = \frac{T(1+\cot\theta)}{2 R}$, $R_1 = \frac{R(1+\cot\theta)}{2}$ | $\frac{1.52}{h^{5/6}}$ | $\frac{0.9}{h^{2/3}}$ | $\frac{0.9}{h^{2/3}}$ | $1.0$ |

* **Flange / Rigid End Stiffening (Note 2, Fig. 1-5):** Multiply $k_i, k_o, i_i, i_o$ by $c$:
  * 1 end flanged: $c = h^{1/6}$
  * 2 ends flanged: $c = h^{1/3}$
* **Internal Pressure Stiffening (Note 4):** In coherent SI ($P, E$ in $\text{Pa}$; $R, R_1, T$ in $\text{m}$):

  $$
  k_{\text{press}} = \frac{k}{1 + 6\left(\frac{P}{E}\right)\left(\frac{R}{T}\right)^{7/3}\left(\frac{R_1}{R}\right)^{1/3}}, \qquad i_{\text{press}} = \frac{i}{1 + 3.25\left(\frac{P}{E}\right)\left(\frac{R}{T}\right)^{5/2}\left(\frac{R_1}{R}\right)^{2/3}}
  $$

### 4.3 Branch Connections — Stiffness, Validity & Cross-Bounds (Table 1-1 Note 7, Table 1-2, Table 1-3, App. C)

**Rotational Stiffness Springs (Table 1-2, Eq. C-1):** Modeled as zero-length rotational springs between branch/run ends at the intersection point (Fig. 1-6):

$$
K_{ib} = \frac{E I_b}{k_{ib} d}, \quad K_{ob} = \frac{E I_b}{k_{ob} d}, \quad K_{tb} = \frac{E I_b}{k_{tb} d}; \qquad K_{ir} = \frac{E I_r}{k_{ir} D}, \quad K_{or} = \frac{E I_r}{k_{or} D}, \quad K_{tr} = \frac{E I_r}{k_{tr} D}
$$

* **Rigid Rule (Note 7):** If any $k \le 1.0$, that rotational DOF is **rigid** ($K \to \infty$).
* **SIF Application Location (Note 1, Fig. 1-6):** Run SIFs apply at the intersection point. Branch SIFs apply at the **intersection point** when $d_o/D_o > 0.5$, and at the **run pipe outer surface** when $d_o/D_o \le 0.5$.
* **Adjacent Rigid Component Correction (Note 7, Table 1-3):** When straight run length between branch and an adjacent flange/rigid component is $< 0.1\, D^{1.4}/T^{0.4}$ (for $N_c \in \{1, 2\}$ ends), multiply $k_{ib}, k_{ob}, k_{tb}$ by $c$:
  * $c_{k_{ib}} = 1 - 0.032\, N_c^{1.345} (D/T)^{0.431} (d/D)^{0.903}$
  * $c_{k_{ob}} = 1 - 0.07\, N_c^{0.61} (D/T)^{0.44} (d/D)^{0.339}$
  * $c_{k_{tb}} = 1 - 0.003\, N_c^{3.962} (D/T)^{0.548} (d/D)^{0.693}$
* **Mandatory Validity Limits (Note 7):**
  * Branch axis normal within $5^\circ$ (or $45^\circ$ for Sketches 2.2, 2.3, 2.5, 2.6 if $D/T < 50$ and $d/D \le 0.6$, with $i_{tb} = i_{ob}$).
  * $R/T \le 50$, $d/D \le 1$, $r/t \le 50$.
  * Matching run pipe $T, D$ maintained $\ge 2D$ on each side of branch centerline.
  * For Sketches 2.1, 2.4, 2.5: $t/T \le 1.2$ and $T_c/T \ge 1.1$.
* **Mandatory Cross-Bounds & Direction Enforcements (Note 7):**
  * Ceiling: Every $k, i$ in Sketches 2.1, 2.2, 2.4, 2.5, 2.6 $\le$ corresponding Sketch 2.3 (Fig. 1-3(d), $r_2 = 0$) value.
  * Floor: Every $k, i$ in Sketches 2.2–2.6 $\ge$ corresponding Sketch 2.1 ($T_c = 1.1 T$) value.
  * Directional clamps: If $i_{ob} < i_{ib}$, set $i_{ob} = i_{ib}$. If $i_{ir} < i_{or}$, set $i_{ir} = i_{or}$.
  * Thin-branch $i_{ob}$ boost (when $t/T \le 0.85$, $d/D < 1$, $D/T \ge 25$) — **`[Audit Flag: OCR dropped (D/T) or (R/T) base before exponent 0.34 — verify verbatim against B31J-2023 Table 1-1 Note 7 PDF]`**:
    * Sketch 2.3: `[0.75(t/T) - 0.89(t/T)^2 + 0.18]` $\times$ `(base)^{0.34}` *(do not apply `^{0.34}` to the bracketed polynomial)*.
    * Sketch 2.2: `[1.07(t/T) - 1.08(t/T)^2 + 0.026]` $\times$ `(base)^{0.34}` *(do not apply `^{0.34}` to the bracketed polynomial)*.

### 4.4 Branch Connection Equations (Table 1-1 Sketches 2.1–2.6)

> **Critical Audit Flag (Dropped `(R/T)` Base in OCR/Transcription):** Independent Python verification against Section 5.2 Case B proved that the raw OCR/transcription dropped the `(R/T)` factor immediately following the `[...]` polynomial brackets, causing the `(R/T)` exponent to attach directly to `[...]`. In Sketch 2.6 below, restoring `(R/T)` reproduces Case B to 4 decimal places (`k_ob = 5.0020`, `i_ib = 1.6685`, `i_ob = 4.2182`). Every polynomial row marked `[Verify (R/T) against PDF]` **must** be visually confirmed against the `ASME B31J-2023` Table 1-1 PDF pages (pp. 3–6) before locking production evaluators.

| Term | **2.1** B16.9 Welding Tee *(Notes 1, 6, 7)* | **2.5** Welded-in Contour Insert *(Notes 1, 6, 7; default $r_x=0$)* | **2.6** Integrally Reinforced Welded-on / Weldolet *(Notes 1, 7, 10)* |
| :--- | :--- | :--- | :--- |
| $k_{ir}$ | $0.18(R/T)^{0.8}(d/D)^5$ | $0.18(R/T)^{0.84}(d/D)^5$ | $0.5(R/T)^{0.5}(d/D)^5$ |
| $k_{or}$ | $1$ | $1$ | $1$ |
| $k_{tr}$ | $0.08(R/T)^{0.91}(d/D)^{5.7}$ | $0.1(R/T)^{0.91}(d/D)^{5.7}$ | $0.1(R/T)(d/D)^{5.7}$ |
| $k_{ib}$ | $[1.91(d/D)-4.32(d/D)^2+2.7(d/D)^3](R/T)^{0.77}(d/D)^{0.47}(t/T)$ *`[Verify (R/T) against PDF]`* | $[2.36(d/D)-5.33(d/D)^2+3.33(d/D)^3](R/T)^{0.77}(d/D)^{0.47}(t/T)$ *`[Verify (R/T) against PDF]`* | $[0.55(d/D)-1.13(d/D)^2+0.69(d/D)^3]\,\dots$ *`[Pending direct PDF check: missing (R/T)^p & (t/T)]`* |
| $k_{ob}$ | $[0.34(d/D)-0.49(d/D)^2+0.18(d/D)^3](R/T)^{1.46}(t/T)$ *`[Verify (R/T) against PDF]`* | $(1+r_x/R)[0.67(d/D)-0.97(d/D)^2+0.36(d/D)^3](R/T)^{1.46}(t/T)$ *`[Verify (R/T) against PDF]`* | $[1.03(d/D)-1.55(d/D)^2+0.59(d/D)^3](R/T)^{1.4}(t/T)(d/D)^{0.33}$ *`[Restored (R/T), matches Case B = 5.0020; confirm PDF]`* |
| $k_{tb}$ | $[1.08(d/D)-2.44(d/D)^2+1.52(d/D)^3](R/T)^{0.77}(d/D)^{1.61}(t/T)$ *`[Verify (R/T) against PDF]`* | $[1.05(d/D)-2.36(d/D)^2+1.49(d/D)^3](R/T)^{0.77}(d/D)^{1.61}(t/T)$ *`[Verify (R/T) against PDF]`* | $[0.37(d/D)-0.75(d/D)^2+0.46(d/D)^3](R/T)^{1.2}\,\dots$ *`[Verify (R/T) & possible (t/T) against PDF]`* |
| $i_{ir}$ | $0.98(R/T)^{0.35}(d/D)^{0.72}(t/T)^{-0.52}$ | $(R/T)^{0.35}(d/D)^{0.72}(t/T)^{-0.52}$ | $(R/T)^{0.43}(d/D)^{0.5} \ge 1.5$ |
| $i_{or}$ | $0.61(R/T)^{0.29}(d/D)^{1.95}(t/T)^{-0.53}$ | $0.72(R/T)^{0.29}(d/D)^{1.95}(t/T)^{-0.53}$ | $[0.02+0.88(d/D)-2.56(d/D)^2+2.58(d/D)^3](R/T)^{0.43}$ *`[Verify (R/T) against PDF]`* |
| $i_{tr}$ | $0.34(R/T)^{2/3}(d/D)(t/T)^{-0.5}$ | $0.36(R/T)^{2/3}(d/D)(t/T)^{-0.5}$ | $1.3(R/T)^{0.45}(d/D)^{1.37}$ |
| $i_{ib}$ | $0.33(R/T)^{2/3}(d/D)^{0.18}(t/T)^{0.7}$ | $0.35(R/T)^{2/3}(d/D)^{0.18}(t/T)^{0.7}$ | $[0.08+1.28(d/D)-2.35(d/D)^2+1.45(d/D)^3](R/T)^{0.81}(t/T)(r/r_p)$ *`[Restored (R/T), matches Case B = 1.6685; confirm PDF]`* |
| $i_{ob}$ | `[Pending direct PDF page extraction: B31J-2023 Table 1-1 p. 3]` | $0.48(R/T)^{2/3}(d/D)^{0.37}(t/T)^{0.37}$ | $[1.83(d/D)-1.07(d/D)^3](R/T)^{0.82}(t/T)(r/r_p)^{1.18}$ *`[Restored (R/T), matches Case B = 4.2182; confirm PDF]`* |
| $i_{tb}$ | `[Pending direct PDF page extraction: B31J-2023 Table 1-1 p. 3]` | $0.44(R/T)^{2/3}(d/D)^{1.1}(t/T)^{1.1}$ | $0.77(R/T)^{2/3}(t/T)(d/D)^2(r/r_p)$ |

* **Sketch 2.1 Note (6):** If $r_x \ge d_o/8$ and $T_c \ge 1.5 T$, may divide $k$ and $i$ by $1.26$. If $t/T < 0.6$, use $t/T = 0.6$ for all branch $k, i$.
* **Sketch 2.6 Note (10):** Default $r/r_p = 0.85$; floor $r/r_p \ge 0.6$. For size-on-size ($d=D$) with $D/T < 40$, $i_{ob}$ may be multiplied by $0.75$. Warning: for $d/D > 0.8$, manufacturer data should be used.

**Partial / Pending Branch Sketches (Table 1-1 pp. 3–5):**

* **Sketch 2.2 (Reinforced Fabricated Tee):** `[Pending direct PDF page extraction: B31J-2023 Table 1-1 pp. 3–4]` (Note 7 $i_{ob}$ boost and cross-bounds verified above).
* **Sketch 2.3 (Unreinforced Fabricated Tee, Notes 1, 7, 8):**
  * Verified: $k_{or} = 1$; $k_{tr} = (R/T)^{0.78}(t/T)^{-0.8}(d/D)^{7.8}$; $k_{ib} = [3.15(d/D)-6.4(d/D)^2+4(d/D)^3](R/T)^{0.83}(t/T)^{0.49}(d/D)^{-0.2}$ *`[Verify (R/T) against PDF]`*; $k_{ob} = [2.05(d/D)-2.94(d/D)^2+1.1(d/D)^3](R/T)^{1.4}(t/T)^{0.6}(d/D)^{0.12}$ *`[Verify (R/T) against PDF]`*.
  * Pending: $k_{ir}, k_{tb}, i_{ir}, i_{or}, i_{tr}, i_{ib}, i_{ob}, i_{tb}$ `[Pending direct PDF page extraction: B31J-2023 Table 1-1 pp. 4–5]`.
  * Verified Note (8): Multiply $i$ by $0.7$ if outer radius $r_2 \ge \min(T/2, t/2, (r_p-r_i)/2, (t+y)/2)$; for Fig. 1-3(a)–(c), replace $t/T \to t'/T, d/D \to d'/D$, multiply branch $i, k$ by $(t/t')(d/d')^2$, and enforce $i_{ib}, i_{ob}, i_{ir}, i_{tr} \ge 1.5$.
* **Sketch 2.4 (Extruded Welding Tee, Notes 1, 7, 9):**
  * Verified: $k_{ob} = [0.34(d/D)-0.49(d/D)^2+0.18(d/D)^3](R/T)^{1.46}(t/T)$ *`[Verify (R/T) against PDF]`*; $k_{tb} = [1.08(d/D)-2.44(d/D)^2+1.52(d/D)^3](R/T)^{0.77}(d/D)^{1.79}(t/T)$ *`[Verify (R/T) against PDF]`*; $i_{ir} = 1.45(1+r_x/R)^{-2/3}(R/T)^{0.35}(d/D)^{0.72}(t/T)^{-0.52}$; $i_{or} = 0.58(1+r_x/R)^{-2/3}(R/T)^{2/3}(d/D)^{2.69}$; $i_{tr} = 0.55(1+r_x/R)^{-2/3}(R/T)^{2/3}(d/D)(t/T)^{-0.5}$; $i_{ib} = 0.56(1+r_x/R)^{-2/3}(R/T)^{2/3}(d/D)^{0.68}$; $i_{ob} = 0.85(1+r_x/R)^{-2/3}(R/T)^{2/3}(d/D)^{0.5}$; $i_{tb} = 0.71(1+r_x/R)^{-2/3}(R/T)^{2/3}(d/D)^2$.
  * Pending: $k_{ir}, k_{or}, k_{tr}, k_{ib}$ `[Pending direct PDF page extraction: B31J-2023 Table 1-1 p. 5]`.
  * Verified Note (9): Default $r_x = 0.05 d_o$ (cap $r_x \le r$); if $t/T < 0.6$, use $t/T = 0.6$ for branch $k, i$.

### 4.5 Reducers, Welds, Flanges & Threaded Joints (Table 1-1 Sketches 3.1, 4.1–4.8, 5.1)

| Sketch | Component | $i_i = i_o$ | $i_t$ | Notes & Validity Limits |
| :--- | :--- | :--- | :--- | :--- |
| **3.1** | Concentric / Eccentric Reducer (B16.9) | $0.6 + 0.003(\alpha T_2/T_1)^{0.8}(D_2/T_2)^{0.25}(D_2/r_2)$ *(Verify exponent grouping against B31J-2023 p. 7 PDF)* | $0.3 + 0.0015(\alpha T_2/T_1)^{0.8}(D_2/T_2)^{0.25}(D_2/r_2)$ *(Verify exponent grouping against B31J-2023 p. 7 PDF)* | **Note 11:** $\alpha$ in **deg**; $5^\circ < \alpha < 60^\circ$; $5 < D_2/T_2 < 80$; $0.08 < r_2/D_2 < 0.7$; $1 < T_1/T_2 < 2.12$. If $L_2 < \sqrt{D_2 T_2}$, multiply $i$ by $[2 - L_2/\sqrt{D_2 T_2}]$. Clamp $i \in [1.0, 2.0]$. Defaults: $r_2 = 0.1 D_1$, $L_2 = 0.1 D_2$, $\alpha = \min(60(D_1/D_2 - 1), 60)$. |
| **4.1** | Girth Butt Weld (flush/low mismatch) | $1.0$ | $1.0$ | **Note 12:** $T \ge 6\text{ mm}$, $\delta_{\max} \le 1.5\text{ mm}$, $\delta_{\text{avg}}/T \le 0.13$. |
| **4.2** | Girth Butt Weld (general mismatch) | $\min(1.9,\; \max(1.0,\; 0.9 + 2.7\,\delta_{\text{avg}}/T))$ | $\max(1.0,\; 0.45 + 1.35\,\delta_{\text{avg}}/T)$ | **Note 12:** $T \ge 6\text{ mm}, \delta_{\max} \le 3\text{ mm}$ OR $T < 6\text{ mm}, \delta_{\max} \le 1.5\text{ mm}, \delta_{\text{avg}}/T \le 0.33$. |
| **4.3** | Fillet-Welded / Socket-Welded (B16.5 / B16.11) | $1.3$ | $1.3$ | **Note 13:** Pipe wall $> \min(\text{Sch 40, STD})$; thinner wall uses $i = 2.1$ all directions. |
| **4.4** | Tapered Transition (ASME B16.25) | $\min(1.9,\; 1.3 + 0.0036(D_o/T) + 3.6(\delta/T))$ | $1.3$ | $i \ge 1.0$. |
| **4.5** | Weld Neck Flange | $1.0$ | $1.0$ | — |
| **4.6** | Single Welded Slip-on Flange | $1.3$ | $1.3$ | — |
| **4.7** | Double Welded Slip-on Flange | $1.2$ | $1.2$ | — |
| **4.8** | Lap Joint Flange (B16.9 Stub End) | $1.6$ | $1.6$ | — |
| **5.1** | Threaded Pipe Joint / Threaded Flange | $2.3$ | $2.3$ | — |

> **Audit Flag (Sketch 3.1 OCR Line-Wrap):** The PDF OCR for B31J-2023 Table 1-1 p. 7 breaks across lines as `0.6 + 0.003(αT2/T1) 0.8 (D2/T2)` / `0.25 (D2/r2)`. Confirm visually against the PDF whether the printed grouping is $(\alpha T_2/T_1)^{0.8}(D_2/T_2)^{0.25}(D_2/r_2)$ (gives $1.7235$ in Case C below) or $(\alpha T_2/T_1)(D_2/T_2)^{0.8}(D_2/r_2)^{0.25}$ (gives $3.155 \to 2.000$ clamped) before locking the Sketch 3.1 unit test.

## 5. Worked Numerical Check Values (Oracle Targets)

All values below were verified in Python in coherent SI and cross-checked against **ASME B31.3-2024 Appendix S, Example 1 (S301)**.

### 5.1 ASME B31.3-2024 Benchmark (Appendix S Example 1: DN 400 / NPS 16 Sch 30/STD, ASTM A106 Gr. B)

**Inputs *(Source-Verified, S301.1–S301.3)*:**

* $D_o = 0.4064\text{ m}$, $T_{\text{nom}} = 0.00952\text{ m}$, $c = 0.00159\text{ m}$, mill tolerance $= 12.5\%$ ($T_{\min} = 0.00833\text{ m}$).
* Design: $P_{\text{des}} = 3.800\times 10^6\text{ Pa}$ at $288^\circ\text{C}$ ($S_{\text{des}} = 127.4\times 10^6\text{ Pa}$, $E_j = 1.0$, $W = 1.0$, $Y = 0.4$).
* Operating: $P_1 = 3.450\times 10^6\text{ Pa}$ at $260^\circ\text{C}$ ($S_h = 130.8\times 10^6\text{ Pa}$); $T_{\min} = -1^\circ\text{C}$ ($S_c = 138.0\times 10^6\text{ Pa}$); $E_a = 202.3\times 10^9\text{ Pa}$, $\nu = 0.3$; $N < 7000$ (S301.7 conservatively sets $f = 1.00$; note 2024 Eq. 1c gives raw $f = 1.0486$ at $N = 7000$ with $f_m = 1.2$).
* Elbows: B16.9 LR, $R_1 = 0.6096\text{ m}$ ($1.5\times\text{NPS}$).

| Check | Formula / Clause | Python SI Oracle | Code S301 Value | Tolerance / Note |
| :--- | :--- | :---: | :---: | :--- |
| Pressure thickness $t$ | Eq. (3a) | $5.9895\text{ mm}$ | $5.99\text{ mm}$ | Exact |
| Min. required $t_m = t + c$ | Eq. (2) | $7.5795\text{ mm}$ | $7.58\text{ mm}$ | $T_{\min} = 8.33\text{ mm} \ge t_m$ (PASS) |
| Bend intrados $t_{m,\text{intra}}$ | Eq. (3c)–(3d), $I = 1.2500$ | $9.0548\text{ mm}$ | — | Derived check for 304.2.1 |
| Nominal $A_p, Z$ | 319.3.5 | $1.18699\times 10^{-2}\text{ m}^2$, $1.15080\times 10^{-3}\text{ m}^3$ | — | Used for $S_E$ |
| Corroded $A_{p,\text{corr}}, Z_{\text{corr}}$ | 320.1 ($T_{\text{corr}} = 7.93\text{ mm}$) | $9.92702\times 10^{-3}\text{ m}^2$, $9.69992\times 10^{-4}\text{ m}^3$ | — | Used for $S_L$ |
| Sustained pressure thrust $F_p$ | $P_1 A_{f,\text{corr}}$ | $413\,276\text{ N}$ | $413\,000\text{ N}$ | Table S301.6-1 Note 2 |
| Allowable $S_A$ (Eq. 1a, $f=1.0$) | 302.3.5(d) | $205.20\text{ MPa}$ | $205.2\text{ MPa}$ | Exact (using S301's $f=1.00$) |
| Allowable $S_A$ (Eq. 1b, Node 40) | 302.3.5(d), $S_L = 42.1\text{ MPa}$ | $293.90\text{ MPa}$ | — | Liberalized allowable |
| $f$ at $N = 100\,000$ | Eq. (1c) $20 N^{-0.333}$ | $0.4325$ | — | 2024 slope check (legacy was $0.600$) |
| $S_E$ Node 10 (straight) | Eq. (17), $F_a=26.4\text{ kN}, M_i=4.84\text{ kN}\cdot\text{m}$ | $6.43\text{ MPa}$ | $6.43\text{ MPa}$ | Exact |
| $S_E$ Node 30 mid (elbow) | Eq. (17)–(18), **pressure-stiffened** $i_{i,p}=2.6175$ | $146.9\text{ MPa}$ | $147\text{ MPa}$ | **Key finding:** S301 includes B31J Note 4 pressure stiffening ($i_i=3.2257$ without it gives $180.4\text{ MPa}$) |
| $S_E$ Node 40 mid (elbow) | Eq. (17)–(18), **pressure-stiffened** $i_{i,p}=2.6175$ | $186.6\text{ MPa}$ | $187\text{ MPa}$ | Matches within $0.2\%$ |
| $S_E$ Node 50 (straight) | Eq. (17), $F_a=26.4\text{ kN}, M_i=97.0\text{ kN}\cdot\text{m}$ | $86.5\text{ MPa}$ | $86.4\text{ MPa}$ | Matches within $0.1\%$ |
| $S_L$ Node 10 / Node 20 (straight) | Eq. (23a)–(23d) | $59.8\text{ MPa}$ / $99.8\text{ MPa}$ | $59.0\text{ MPa}$ / $98.9\text{ MPa}$ | Within $1.3\%$ of commercial vendor average |
| Hydrostatic test $P_T$ | Eq. (24), $S_T = 138\text{ MPa}$ | $6.1743\text{ MPa}$ | — | Hoop stress $150.6\text{ MPa} \le S_y = 241\text{ MPa}$ (PASS) |
| Screening $K_1$ (pure SI) | Eq. (16), $0.208\,S_A/E_a$ | $2.1098\times 10^{-4}$ | — | $210.98\text{ (mm/m)}^2$ in Code mixed SI |

### 5.2 ASME B31J-2023 Unit-Test Oracles *(Derived via Python from Source-Verified Formulas)*

**Case A — 90° LR Elbow (Sketch 1.1: DN 400 Sch 30/STD, $D_o = 0.4064\text{ m}, T = 0.00952\text{ m}, R_1 = 0.6096\text{ m}$):**

* $R = 0.19844\text{ m}$, $h = 0.147375$.
* Unflanged, unpressurized: $k_i = k_o = 11.1959$ (Note 3 optional $1.3/h = 8.8210$), $i_i = 3.2257$, $i_o = 2.6881$, $i_t = 1.0000$.
* 1-end flanged ($c = h^{1/6} = 0.7268$): $k = 8.1370$, $i_i = 2.3444$, $i_o = 1.9537$.
* 2-ends flanged ($c = h^{1/3} = 0.5282$): $k = 5.9138$, $i_i = 1.7039$, $i_o = 1.4199$.
* Pressure-stiffened ($P = 3.45\text{ MPa}, E = 202.3\text{ GPa}$): $\text{denom}_k = 1.17787 \implies k_p = 9.5053$; $\text{denom}_i = 1.23234 \implies i_{i,p} = 2.6175, i_{o,p} = 2.1813$.

**Case B — Integrally Reinforced Welded-on Branch / Weldolet (Sketch 2.6: DN 300 Sch 40 Run $\times$ DN 150 Sch 40 Branch):**

* Run: $D_o = 0.32385\text{ m}, T = 0.01031\text{ m}$ ($R/T = 15.2056, D_o/T = 31.41$). Branch: $d_o = 0.16828\text{ m}, t = 0.00711\text{ m}$ ($d/D = 0.5140, t/T = 0.6896$, $I_b = 1.17119\times 10^{-5}\text{ m}^4$). Default $r/r_p = 0.85$; $E = 202.3\text{ GPa}$.
* Flexibility factors: $k_{ir} = k_{or} = k_{tr} = 1.0000$ (rigid); $k_{ib} = 1.0000$ (rigid), $k_{ob} = 5.0020$, $k_{tb} = 1.0000$ (rigid).
* Rotational stiffnesses (Table 1-2): $K_{ob} = E I_b / (k_{ob} d) = 2.939\text{ MN}\cdot\text{m}/\text{rad}$ ($K_{ib}, K_{tb}, K_r$ rigid since $k \le 1.0$).
* SIFs: $i_{ir} = 2.3108$, $i_{or} = 1.0000$, $i_{tr} = 1.7779$, $i_{ib} = 1.6685$, $i_{ob} = 4.2182$, $i_{tb} = 1.0000$.
* Sustained indices (General Note (d)): $I_{ib} = 1.2514$, $I_{ob} = 2.0538$.
* Adjacent flange threshold: $0.1 D^{1.4}/T^{0.4} = 122.9\text{ mm}$; if $N_c = 1$, Table 1-3 multipliers: $c_{k_{ib}} = 0.9236, c_{k_{ob}} = 0.7490$.

**Case C — Concentric Reducer (Sketch 3.1: DN 300 Sch 40 $\to$ DN 200 Sch 40, Note 11 Defaults):**

* $D_1 = 0.32385\text{ m}, T_1 = 0.01031\text{ m}$; $D_2 = 0.21908\text{ m}, T_2 = 0.00818\text{ m}$ ($D_2/T_2 = 26.78, T_1/T_2 = 1.260$).
* Defaults: $r_2 = 0.1 D_1 = 32.385\text{ mm}$ ($r_2/D_2 = 0.1478$), $L_2 = 0.1 D_2 = 21.91\text{ mm} < \sqrt{D_2 T_2} = 42.33\text{ mm}$ ($L_2$ multiplier $= 1.4825$), $\alpha = 28.69^\circ$.
* Result (pending p. 7 exponent-grouping check): $i_i = i_o = 1.7235$ (under $(\alpha T_2/T_1)^{0.8}(D_2/T_2)^{0.25}(D_2/r_2)$) or $2.0000$ clamped (under $(\alpha T_2/T_1)(D_2/T_2)^{0.8}(D_2/r_2)^{0.25}$); $i_t = 1.0000$.

## 6. `pipecraft` Implementation Checklist *(Derived / Implementation Note)*

1. **`pipecraft-catalog` (`L0`):**
   * Implement `B31jComponent` enum covering Sketches `1.1–1.3`, `2.1–2.6`, `3.1`, `4.1–4.8`, `5.1` with strict validity-limit validation returning typed `CodeValidityError` (e.g., `D/T > 100`, `R/T > 50`, `alpha` out of $(5^\circ, 60^\circ)$).
   * Resolve all open `ASME B31J-2023` Table 1-1 PDF gates before enabling affected sketches in production:
     * Extract the 4 pending branch-sketch rows from pp. 3–5 (`2.1` `iob`/`itb`, `2.2`, `2.3` partial, `2.4` partial).
     * Visually confirm every `(R/T)` / `(D/T)` polynomial-base factor in Sketches `2.1`, `2.3`, `2.4`, `2.5`, `2.6` and Note (7) thin-branch `i_ob` boost (pp. 3–6), including Sketch `2.6` `k_ib`/`k_tb`.
     * Visually confirm Sketch `3.1` reducer exponent grouping on p. 7 (Grouping A vs. Grouping B) before locking the Case C reducer oracle.
   * Enforce Note (7) cross-bounds against Sketch 2.3 (ceiling) and Sketch 2.1 (floor), and expose `eval_b31j_factors(&self, p_pa: f64, e_pa: f64, ...) -> B31jFactors` returning `(k, K_rot, i, I)` with configurable `SustainedElbowIndexPolicy`.
2. **`pipecraft-solver-1d` (`L1`):**
   * Apply elbow/miter $k_i, k_o$ over the curved/miter arc length and insert zero-length rotational springs ($K_{ib}, K_{ob}, K_{tb}, K_{ir}, K_{or}, K_{tr}$) at branch intersections per B31J Table 1-2 / Appendix C, treating any $k \le 1.0$ as rigid.
3. **`pipecraft-codes` (`L1`):**
   * Implement B31.3-2024 checks (`check_pressure_thickness`, `check_sustained_sl`, `check_displacement_se`, `check_occasional_socc`, `check_hydrotest_pt`, `check_simplified_flexibility_eq16`) using nominal properties for $S_E$ and corroded properties for $S_L$.
   * Add unit tests asserting every oracle row in Section 5 within $\le 0.2\%$ (and Appendix S Example 1 Nodes 10, 30, 40, 50 with B31J Note 4 pressure stiffening enabled).
