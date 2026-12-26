# Solver & Piping Literature Survey

Every finite element, flexibility factor, SIF, restraint law, spring-sizing heuristic, and code
equation in PipeCraft traces to a published engineering standard, textbook, or peer-reviewed
paper — never to commercial software inspection or empirical constant-fitting
([AGENTS.md](../../AGENTS.md)).

## External Codebase Licence Audit

| Codebase | Licence | Status |
|---|---|---|
| `fieldcraft-WARP3D` (`fieldcraft-fem`, `-solver`, `-decks`, `ffs_part9`) | `MIT OR Apache-2.0` | **READ OK** (dependency) |
| `WARP3D` | NCSA / MIT-style | **READ OK** (external adapter) |
| `MFEM`, `FEBio` | `BSD-3-Clause`, `MIT` | **READ OK** (reference only) |
| `CalculiX`, `Code_Aster`, `Elmer`, `OpenRadioss`, `OpenFOAM`, `OpenSees` | GPL / LGPL / AGPL / non-commercial | **FORBIDDEN** — never read or link |

## Part A — Straight Pipe, Timoshenko Beam & Pressure Thrust

- **S. P. Timoshenko (1921, 1922).** On the correction for shear of the differential equation for
  transverse vibrations of prismatic bars. *Phil. Mag.* 41:744–746 & 43:125–131.
- **G. R. Cowper (1966).** The shear coefficient in Timoshenko's beam theory. *J. Appl. Mech.*
  33(2):335–340. DOI `10.1115/1.3625046`.
- **S. P. Timoshenko & J. N. Goodier (1970).** *Theory of Elasticity*, 3rd ed., McGraw-Hill, §28
  (Lamé thick-walled cylinder radial, hoop, and axial stresses).
- **C. P. Sparks (1984).** The influence of tension, pressure and weight on pipe and riser
  deformations and stresses. *J. Energy Resour. Technol.* 106(1):46–54. DOI `10.1115/1.3231023`.
- **J. S. Przemieniecki (1968).** *Theory of Matrix Structural Analysis*, McGraw-Hill (exact
  12-DOF frame/beam stiffness and end-force release matrices).

## Part B — Curved Pipe Ovalization, Miter Bends & ASME B31J Tees

- **T. von Kármán (1911).** Über die Formänderung dünnwandiger Rohre, insbesondere federnder
  Ausgleichsrohre. *Z. Ver. Dtsch. Ing.* 55:1889–1895.
- **I. Vigness (1943).** Elastic properties of curved tubes. *Trans. ASME* 65:105–117.
  DOI `10.1115/1.4018692`.
- **L. Beskin (1945).** Bending of curved thin tubes. *J. Appl. Mech.* 12(1):A1–A7.
  DOI `10.1115/1.4009414`.
- **A. R. C. Markl (1947).** Fatigue tests of welding elbows and comparable double-mitre bends.
  *Trans. ASME* 69:869–876. DOI `10.1115/1.4017576`.
- **A. R. C. Markl (1952).** Fatigue tests of piping components. *Trans. ASME* 74:287–299
  (discussion/closure pp. 299–303). DOI `10.1115/1.4015762`.
- **A. R. C. Markl (1955).** Piping-flexibility analysis. *Trans. ASME* 77:127–143.
  DOI `10.1115/1.4014261`.
- **E. C. Rodabaugh & H. H. George (1957).** Effect of internal pressure on flexibility and
  stress-intensification factors of curved pipe or welding elbows. *Trans. ASME* 79:939–948.
  DOI `10.1115/1.4013198`.
- **M. P. Bond (1975) / E. C. Rodabaugh & S. E. Moore (1978).** Evaluation of the plastic
  characteristics of piping products in relation to ASME Code criteria (`NUREG/CR-0261`).
- **WRC Bulletin 329 (1987) & WRC Bulletin 497 (2004).** Accuracy of stress intensification
  factors for branch connections and tees.
- **ASME B31J-2023.** *Stress Intensification Factors (i-Factors), Flexibility Factors (k-Factors),
  and Their Determination for Metallic Piping Components.*

## Part C — Nonlinear Contact, Friction Cones, Direct Solvers, Springs & Bellows

- **P. Alart & A. Curnier (1991).** A mixed formulation for frictional contact problems prone to
  Newton-like solution methods. *Comput. Methods Appl. Mech. Eng.* 92(3):353–375.
  DOI `10.1016/0045-7825(91)90022-X`.
- **P. Wriggers (2006).** *Computational Contact Mechanics*, 2nd ed., Springer.
- **J. W. H. Liu, E. G. Ng & B. W. Peyton (1993).** On finding supernodes for sparse matrix
  computations. *SIAM J. Matrix Anal. Appl.* 14(1):242–252.
- **T. A. Davis (2006).** *Direct Methods for Sparse Linear Systems*, SIAM.
- **MSS SP-58.** *Pipe Hangers and Supports — Materials, Design, Manufacture, Selection,
  Application, and Testing.*
- **EJMA Standards.** *Standards of the Expansion Joint Manufacturers Association* (bellows spring
  rates and internal pressure thrust $P \cdot A_{\text{eff}}$).

## Part D — Dynamics, Seismic Response Spectrum, Transients & Soil Springs

- **R. G. Grimes, J. G. Lewis & H. D. Simon (1994).** A shifted block Lanczos algorithm for
  solving sparse symmetric generalized eigenproblems. *SIAM J. Matrix Anal. Appl.* 15(1):228–272.
  DOI `10.1137/S0895479888151111`.
- **A. Der Kiureghian (1981).** A response spectrum method for random vibration analysis of MDF
  systems. *Earthquake Eng. Struct. Dyn.* 9(5):419–435. DOI `10.1002/eqe.4290090503`
  (CQC modal combination, paired with U.S. NRC Regulatory Guide 1.92 missing-mass correction).
- **H. M. Hilber, T. J. R. Hughes & R. L. Taylor (1977).** Improved numerical dissipation for time
  integration algorithms in structural dynamics. *Earthquake Eng. Struct. Dyn.* 5(3):283–292.
  DOI `10.1002/eqe.4290050306`.
- **American Lifelines Alliance (ALA, 2001/2005).** *Guidelines for the Design of Buried Steel Pipe*
  (bilinear pipe-soil springs for ASME B31.8 / B31.4).

## Part E — Design Codes, Equipment Standards, NRC Benchmarks & Phase 3 3D/FFS

- **Piping & Material Codes:** ASME B31.3, B31.1, B31.4, B31.8; EN 13480-3; ASME B36.10M, B36.19M,
  B16.5, B16.9, B16.10, B16.11, B16.47; MSS SP-97; ASME BPVC Section II Part D.
- **Equipment Nozzle Standards:** API 610 (centrifugal pumps), NEMA SM 23 (steam turbines),
  API 617 (compressors), API 650 (storage tanks), API 661 (air-cooled heat exchangers).
- **Public NRC Piping Benchmarks:**
  - P. Bezler et al., **`NUREG/CR-1677`** (1980, Vol. 1; 1985, Vol. 2), *Piping Benchmark Problems*,
    Brookhaven National Laboratory.
  - M. Subudhi et al., **`NUREG/CR-2137`** (1981/1984), *Dynamic Piping Benchmark Problems*,
    Brookhaven National Laboratory.
- **Phase 3 3D Submodeling & Fracture FFS:**
  - S. P. Timoshenko & S. Woinowsky-Krieger (1959). *Theory of Plates and Shells*, 2nd ed.,
    McGraw-Hill (cylindrical shell attenuation decay length $L_{\text{cut}} \ge 2.5\sqrt{R t}$).
  - ASME BPVC Section VIII Division 2, Part 5 / Annex 5-A (stress linearization).
  - API 579-1 / ASME FFS-1 Part 9 & Annex 9D (crack-like flaws, weld residual stress, FAD).
  - C. F. Shih, B. Moran & T. Nakamura (1986). Energy release rate along a three-dimensional crack
    front in a thermally stressed body. *Int. J. Fract.* 30(2):79–102.
    DOI `10.1007/BF00034019`.
