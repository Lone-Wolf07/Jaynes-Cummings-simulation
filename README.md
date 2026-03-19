# Cavity QED Simulation: Jaynes-Cummings Model using QuTiP

A computational physics project simulating the Jaynes-Cummings model — the foundational framework for understanding quantum emitter-cavity interactions relevant to quantum photonics hardware.

---

## Physics Background

We know that when an atom is in the excited state, the excited electron occupies a vacant higher state. After some time, the atom returns back to its deexcited state by releasing a photon.

In traditional optoelectronic devices such as an LED, we let this photon emit out into the environment. Now what would happen if the emitted photon were kept trapped in a cavity, isolated from its external environment? The photon gets absorbed by the atom, thereby exciting the electron again.

> *"A cavity is a structure that confines photons long enough to interact coherently with a quantum emitter. In silicon photonics, this is realized as a microring resonator — a circular waveguide where photons circulate and repeatedly interact with embedded quantum emitters."*

It gets excited → emits a photon → photon trapped → atom absorbs it → gets excited again → emits → absorbs → emits → absorbs... This continuous loop is the **Jaynes-Cummings model**.

In an ideal case, there is no loss of energy and this loop goes on forever. But in reality, cavities have leakage into the environment where photons are lost. This is modelled through the decay rates **κ** (cavity photon loss) and **γ** (atom spontaneous emission) in the **Lindblad master equation**.

---

## Key Original Findings

These findings were derived computationally through parameter sweeps, not taken from literature.

| # | Finding | Physical Meaning |
|---|---------|-----------------|
| 1 | **Delay ∝ (κ − γ) linearly** | Asymmetric decay rates break the symmetry of energy exchange between atom and cavity, producing a measurable time delay between their respective peaks |
| 2 | **Empirical law: delay ≈ 53.77(κ − γ) + 0.40** | Quantitative relationship derived by fitting simulation data across 20 values of κ with fixed γ = 0.01. Near-zero intercept confirms zero delay when κ = γ |
| 3 | **Number of coherent oscillations ∝ g (linear)** | Rabi frequency scales directly and linearly with coupling strength g, confirmed across g = 0.05 to 2.0 |
| 4 | **Oscillations ∝ √C where C = g²/(κγ)** | The cooperativity figure of merit captures the tradeoff between coupling and decay — the system sustains more coherent operations as C increases |
| 5 | **Strong coupling regime demonstrated** | At large g (g >> κ, γ), the system sustains significantly more coherent oscillations before decoherence — validating the quantum hardware design principle of maximizing g while minimizing κ and γ |

---

## Simulations

The project is organized as a single Jupyter notebook with clearly separated phases:

### Phase 1 — Ideal Rabi Oscillations
- Implements the Jaynes-Cummings Hamiltonian using QuTiP
- Solves using `sesolve` (Schrödinger equation, closed system)
- Demonstrates perfect anti-correlated oscillations between atom excitation and cavity photon number

### Phase 2 — Dissipative Open Quantum System
- Adds cavity decay (κ) and atom decay (γ) via collapse operators
- Solves using `mesolve` (Lindblad master equation, open system)
- Shows damped oscillations and the emergence of a time delay between atom and cavity peaks

### Phase 3 — Parameter Sweeps and Original Analysis
- **κ sweep**: Measures time delay between atom minimum and cavity peak across 20 values of κ
- **Linear fit**: Derives the empirical law relating delay to (κ − γ)
- **g sweep**: Counts coherent oscillations as a function of coupling strength
- **Cooperativity analysis**: Plots oscillations vs C = g²/(κγ), demonstrating the strong coupling regime

---

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/Lone-Wolf07/jaynes-cummings-simulation.git
cd jaynes-cummings-simulation
```

**2. Create and activate the conda environment**
```bash
conda create -n JC_model python=3.10
conda activate JC_model
pip install -r requirements.txt
```

**3. Launch Jupyter**
```bash
jupyter notebook
```

Open `jaynes_cummings.ipynb` and run all cells sequentially.

---

## Dependencies

```
qutip==5.2.3
numpy
matplotlib
scipy
jupyter
```

Or install directly:
```bash
pip install qutip numpy matplotlib scipy jupyter
```

---

## Project Structure

```
jaynes-cummings-simulation/
│
├── jaynes_cummings.ipynb    # Main simulation notebook
├── requirements.txt         # Python dependencies
└── README.md                # This file
```

---

## References

1. Jaynes, E. T. & Cummings, F. W. (1963). *Comparison of quantum and semiclassical radiation theories with application to the beam maser*. Proceedings of the IEEE.
2. QuTiP Documentation — [qutip.org](https://qutip.org)
3. Haroche, S. & Raimond, J. M. (2006). *Exploring the Quantum: Atoms, Cavities, and Photons*. Oxford University Press.

---

## Author

**Alok** — B.Tech ECE (VLSI Design and Technology), NIT Warangal  
GitHub: [Lone-Wolf07](https://github.com/Lone-Wolf07)