# Build a Statevector Quantum Circuit Simulator from Scratch

**Quantum Computing Virtual Internship — Handbook Project 18 (Intermediate Level — Complete Spec)**  
**Author:** Dileep Bharadwaj S | Alliance University, B.Tech CSE  
**Submission Date:** December 2026

A complete, self-contained **statevector quantum circuit simulator** built from scratch using only **Python and NumPy** — zero Qiskit, Cirq, or PennyLane imports inside either simulation engine. **Qiskit** is used strictly as an independent reference to verify `1.000000000000` state fidelity across all benchmark circuits.

**Run directly in Google Colab:** [Open in Google Colab](https://colab.research.google.com/drive/10sCGr2j-mUERiY-02kQyNHPfc0qeRa0R?usp=sharing)

---

## Repository Contents

- [`Quantum_Circuit_Simulator_from_Scratch.ipynb`](./Quantum_Circuit_Simulator_from_Scratch.ipynb) — Complete Google Colab notebook implementing all Project 18 features, explanations, verification, visualizations, and scaling benchmarks.
- `[Statevector Quantum Simulator.pptx]` — 12-section project presentation covering problem statement, concepts, code, results, observations, limitations, and future scope.
- `README.md` — Project overview, architecture, benchmark summary, how to run, and acknowledgments.

---

## Full Feature Set Implemented (Zero Backlogs)

- **Lightweight Circuit IR (`SimpleQuantumCircuit`):** Records instructions so the exact same circuit runs on `KroneckerEngine`, `TensorEngine`, and Qiskit.
- **Complete Gate Library (unitarity verified via `U @ U† = I`):**
  - Single-qubit fixed gates: `I`, `X`, `Y`, `Z`, `H`, `S`, `T`
  - Parameterized rotation & phase gates: `Rx(θ)`, `Ry(θ)`, `Rz(θ)`, `P(λ)`
  - Multi-qubit gates (arbitrary / non-adjacent qubits): `CX` (`CNOT`), `CZ`, `CP(λ)`, `SWAP`, and 3-qubit `CCX` (Toffoli)
- **Two Competing Simulation Engines (Pure Python + NumPy):**
  - **`KroneckerEngine` (`O(2²ⁿ)` memory):** Builds dense `2ⁿ × 2ⁿ` operators using `np.kron` in little-endian order (`q0` rightmost) and generalized projector decomposition (`P0`, `P1`).
  - **`TensorEngine` (`O(2ⁿ)` memory):** Reshapes the statevector into shape `(2, 2, ..., 2)` and contracts along target axes using `np.tensordot` + `np.moveaxis` (zero dense `2ⁿ × 2ⁿ` matrix allocation).
- **Observables & Measurement Suite:**
  - Exact Born's rule probabilities (`get_probabilities`)
  - Discrete shot sampling (`sample_shots`) matching Qiskit's `get_counts()`
  - Single-qubit marginal probabilities (`marginal_probability`)
  - Multi-qubit Pauli expectation values (`expectation_value`: `⟨ψ|O|ψ⟩` for `"ZZ"`, `"XX"`, `"ZI"`, etc.)
- **Algorithms & Benchmark Circuits:**
  - Single-qubit `H`, 2-qubit **Bell state** (`|Φ⁺⟩`), 3-qubit **GHZ state** (`|GHZ⟩`)
  - **2-qubit Deutsch-Jozsa** (constant vs. balanced oracle)
  - **3-qubit Grover's Search** (target `'101'`, amplified via `CCX`/Toffoli)
  - **4-qubit Quantum Fourier Transform (QFT)** (`|j = 5⟩` = `|0101⟩`)
  - **5-qubit random parameterized rotation + entangling circuit**
- **Validation & Scaling Benchmarks:**
  - Automated fidelity audit (`KroneckerEngine` vs. `TensorEngine` vs. Qiskit `Statevector`) at `atol=1e-12`.
  - Side-by-side measurement histograms (**Bell**, **3-qubit GHZ**, **Grover `'101'`**).
  - **20-layer random circuit** wall-clock runtime (`time.perf_counter`) and peak RAM (`tracemalloc`) scaling plots comparing `KroneckerEngine` (`n = 2..10`) vs. `TensorEngine` (`n = 2..16`).

---

## Verification Summary

| Benchmark Circuit | Qubits | Expected Result | Fidelity (K vs. T vs. Qiskit) |
| :--- | :---: | :--- | :---: |
| Single `H` | 1 | 50/50 superposition | `1.000000000000` |
| Bell State `\|Φ+>` | 2 | `00` and `11` (~50% each), `<ZZ>=<XX>=+1` | `1.000000000000` |
| GHZ State `\|GHZ>` | 3 | `000` and `111` (~50% each) | `1.000000000000` |
| Deutsch-Jozsa | 3 (2+1) | `00` (`CONSTANT`) / `01` (`BALANCED`) | Verified |
| Grover's Search | 3 | Target `'101'` amplified (~94%+) | `1.000000000000` |
| QFT (`j = 5`) | 4 | Uniform magnitudes (`1/16`), exact phases | `1.000000000000` |
| Random Rot + `CX` | 5 | Exact statevector match | `1.000000000000` |

*(Re-run all cells in Google Colab to capture your own Qiskit validation outputs and scaling plots.)*

---

## How to Run

### Option 1: Google Colab (Recommended)
1. Click **[Open in Google Colab](https://colab.research.google.com/drive/10sCGr2j-mUERiY-02kQyNHPfc0qeRa0R?usp=sharing)**.
2. Click **Runtime → Run all**.
3. Cell 1 installs `qiskit` quietly for validation only; `numpy`, `matplotlib`, and `tracemalloc` are built in / preinstalled.

### Option 2: Local Python (3.10+)
```bash
pip install numpy matplotlib qiskit
jupyter notebook Quantum_Circuit_Simulator_from_Scratch.ipynb
```

---

## Technical Limitations & Future Scope

- **Noiseless ideal simulation:** Future work can add density-matrix simulation and depolarizing/readout noise models.
- **CPU / single-node RAM limit:** Beyond ~25–30 qubits, even `O(2ⁿ)` statevectors exceed laptop RAM; future work includes GPU backends (CuPy/JAX) or Matrix Product State (MPS) tensor networks.
- **Circuit optimization:** Gate fusion and transpilation passes could accelerate deep circuits further.

---

## References

- Qiskit Textbook — *Multiple Qubits and Entangled States*
- IBM Quantum Learning — *Basics of Quantum Information (Quantum Circuits)*
- QOSF Mentorship — *Statevector Simulator Screening Task*
- IBM Quantum Documentation — *Tools to Profile, Customize, and Inspect Experiments*

---

## AI Assistance Acknowledgment

I used an AI coding assistant (Antigravity / Gemini) to help structure the Google Colab notebook, generate beginner-friendly explanations and commented starter code for both the `KroneckerEngine` and `TensorEngine` simulators, draft this README, and outline the presentation slides. All code was executed, verified against Qiskit (`Statevector` fidelity = `1.000000000000` across all benchmarks), and reviewed by me so that I understand and can explain the underlying linear algebra, tensor contraction, observables, algorithms, and benchmark results.
