# ANSYS APDL: Piezoelectric & RF MEMS Simulations

A collection of parametric **ANSYS Mechanical APDL** (`.mac`) scripts for coupled-field finite element modeling of **3D piezoelectric actuators/transducers** and **RF MEMS devices**.

---

## Repository Structure

```text
├── PIEZO 3D/
│   ├── Harmonic.mac       # 3D harmonic response analysis of a piezoelectric actuator
│   ├── Modal.mac          # 3D prestressed modal analysis of a multimorph actuator
│   ├── Static.mac         # 3D static coupled-field bending analysis of a unimorph
│   └── Transient.mac      # 3D transient analysis of a PZT-4 transducer with an RLC circuit
│
├── RF MEMS/
│   ├── AlN_Resonator.mac  # 2D modal & harmonic impedance analysis of an AlN SAW resonator
│   ├── Switch.mac         # 2D transient pull-in & release simulation of an RF MEMS switch
│   └── Varactor.mac       # 3D coupled-field C-V characteristic analysis of a MEMS varactor
│
└── README.md
```

---

## Models Overview

### 1. `PIEZO 3D` — Piezoelectric Actuators & Circuits
Three-dimensional coupled-field models investigating electromechanical behavior of piezoelectric beams and transducers.

| Script | Analysis Type | Elements Used | Description & Outputs |
| :--- | :--- | :--- | :--- |
| **`Static.mac`** | Static (`ANTYPE,STATIC`) | `SOLID5` | 3D bending of a unimorph cantilever beam under DC voltage (`500 V`). Evaluates tip deflection $U_y$. |
| **`Modal.mac`** | Prestressed Modal (`ANTYPE,MODAL`) | `SOLID5` | Extracts the first 5 natural frequencies and mode shapes of a multimorph cantilever actuator under bias voltage. |
| **`Harmonic.mac`** | Harmonic (`ANTYPE,HARM`) | `SOLID5` | Frequency sweep (`0 – 30 kHz`) with Rayleigh damping ($\alpha, \beta$). Plots tip displacement amplitude vs. frequency. |
| **`Transient.mac`** | Transient (`ANTYPE,TRANS`) | `SOLID226`, `CIRCU94` | Coupled PZT-4 plate connected to an external series RLC circuit. Compares numerical capacitor voltage $V_C(t)$ against the exact analytical solution (based on ANSYS Verification Manual *VM237*). |

---

### 2. `RF MEMS` — Radio-Frequency Microelectromechanical Systems
Electrostatic and acoustic coupled-field simulations for RF MEMS components.

| Script | Analysis Type | Elements Used | Description & Outputs |
| :--- | :--- | :--- | :--- |
| **`AlN_Resonator.mac`** | Modal & Harmonic | `PLANE223` | 2D periodic unit-cell model of an Aluminum Nitride ($\text{AlN}$) SAW resonator with $\text{Al}$ interdigital transducers (IDT). Computes electrical impedance $Z(f)$ in the `2.0 – 2.3 GHz` band. |
| **`Switch.mac`** | Nonlinear Transient | `PLANE182`, `PLANE223`, `CONTA178` | 2D pull-in and release dynamics of a clamped-clamped capacitive RF MEMS switch with contact modeling. Plots beam deflection vs. actuation voltage. |
| **`Varactor.mac`** | Nonlinear Static | `SOLID185`, `TRANS126` | 3D electromechanical simulation of a parallel-plate MEMS varactor using reduced-order electrostatic transducers (`EMTGEN`). Plots capacitance-voltage $C(V)$ curve up to `40 V`. |

---

## How to Run

1. Open **ANSYS Mechanical APDL** (tested with versions supporting `SOLID226`, `PLANE223`, and `TRANS126`).
2. Set your working directory (`File -> Change Directory...`).
3. Run any macro via the GUI (`File -> Read Input from...`) or type directly into the APDL command prompt:
   ```apdl
   /INPUT, AlN_Resonator, mac
   ```

---

## Notes
* **Units:** `PIEZO 3D` scripts use standard **SI units** ($\text{m}, \text{kg}, \text{s}, \text{V}, \text{Pa}$), whereas `RF MEMS` scripts use **$\mu\text{MKS}$ units** ($\mu\text{m}, \text{kg}, \text{s}, \text{V}, \text{MPa}, \text{pF}$) to avoid numerical ill-conditioning at the microscale.
