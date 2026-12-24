# Build a Statevector Quantum Circuit Simulator from Scratch

**Quantum Computing Virtual Internship — Handbook Project 18 (Intermediate Level — Full Specification)**  
**Author:** Dileep Bharadwaj S | Alliance University, B.Tech CSE  
**Submission Date:** December 2026

A complete, self-contained **statevector quantum circuit simulator** built from scratch using only **Python and NumPy** — zero Qiskit, Cirq, or PennyLane imports inside either simulation engine. **Qiskit** is used strictly as an independent reference to verify `1.000000000000` state fidelity across all benchmark circuits.

**Run directly in Google Colab:** [Open in Google Colab](https://colab.research.google.com/drive/10sCGr2j-mUERiY-02kQyNHPfc0qeRa0R?usp=sharing)

---

## Repository Contents

- [`Statevector_Quantum_Simulator.ipynb`](./Statevector_Quantum_Simulator.ipynb) — Complete Google Colab notebook written as a step-by-step learning & build log, with all executed Colab outputs, Qiskit checks, and embedded plots saved inside.
- [`Statevector Quantum Simulator.pptx`](./Statevector%20Quantum%20Simulator.pptx) — Project presentation covering problem statement, concepts, code, results, observations, limitations, and future scope.
- `README.md` — Project overview, architecture, benchmark results, how to run, references, and acknowledgments.

---

## Features Implemented

- **Lightweight Circuit IR (`SimpleQuantumCircuit`):** Records instructions so the exact same circuit runs on `KroneckerEngine`, `TensorEngine`, and Qiskit.
- **Complete Gate Library (unitarity verified via `U @ U† = I`):**
  - Single-qubit fixed gates: `I`, `X`, `Y`, `Z`, `H`, `S`, `T`
  - Parameterized rotation gates & phase helper: `Rx(θ)`, `Ry(θ)`, `Rz(θ)`, `P(λ)`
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

## Verification Summary (Google Colab Results)

| Benchmark Circuit | Qubits | Observed Colab Result | Fidelity (`K` vs. `T` vs. Qiskit) |
| :--- | :---: | :--- | :---: |
| Single `H` | 1 | 50/50 superposition | `1.000000000000` (`PASS`) |
| Bell State `\|Φ+>` | 2 | `{'00': 511, '11': 513}`, `<ZZ>=+1.0`, `<XX>=+1.0`, `<ZI>=0.0` | `1.000000000000` (`PASS`) |
| GHZ State `\|GHZ>` | 3 | `{'000': 0.5, '111': 0.5}` | `1.000000000000` (`PASS`) |
| Deutsch-Jozsa | 3 (2+1) | `('00', 'CONSTANT')` / `('01', 'BALANCED')` | Verified |
| Grover's Search | 3 | Target `'101'` amplified to **`968 / 1024`** (~94.5%) | `1.000000000000` (`PASS`) |
| QFT (`j = 5`) | 4 | Uniform magnitudes (`1/16`), exact phases | `1.000000000000` (`PASS`) |
| Random Rot + `CX` | 5 | Exact statevector match | `1.000000000000` (`PASS`) |

### Performance & Peak RAM Scaling (20-Layer Random Circuit — Google Colab)

*Measured in Google Colab (NumPy `2.4.6`) using `time.perf_counter()` and `tracemalloc`:*

| Qubits (`n`) | `KroneckerEngine` Time & Peak RAM | `TensorEngine` Time & Peak RAM |
| :---: | :---: | :---: |
| `n = 2` | `37.7 ms` • `0.02 MB` | `43.7 ms` • `0.018 MB` |
| `n = 4` | `306.9 ms` • `0.03 MB` | `62.7 ms` • `0.030 MB` |
| `n = 6` | `3,707.9 ms` • `0.27 MB` | `194.8 ms` • `0.044 MB` |
| `n = 8` | `7,000.5 ms` • `4.00 MB` | `517.6 ms` • `0.021 MB` |
| `n = 10` | **`35,661.4 ms` • `64.02 MB`** | **`640.3 ms` • `0.058 MB`** |
| `n = 12` | OOM-skipped | `290.8 ms` • `0.198 MB` |
| `n = 14` | OOM-skipped | `336.0 ms` • `0.761 MB` |
| `n = 16` | OOM-skipped (`>68 GB/matrix`) | **`1,130.4 ms` • `3.009 MB`** |

At `n = 10`, `TensorEngine` was **~56× faster** and used **~1,104× less peak RAM** than `KroneckerEngine`.

---

## How to Run

### Option 1: Google Colab (Recommended)
1. Click **[Open in Google Colab](https://colab.research.google.com/drive/10sCGr2j-mUERiY-02kQyNHPfc0qeRa0R?usp=sharing)**.
2. Click **Runtime → Run all**.
3. Cell 1 installs `qiskit` quietly for validation only; `numpy`, `matplotlib`, and `tracemalloc` are built in / preinstalled.

### Option 2: Local Python (3.10+)
```bash
pip install numpy matplotlib qiskit
jupyter notebook Statevector_Quantum_Simulator.ipynb
```

---

## Technical Limitations & Future Scope

- **Noiseless ideal simulation:** Future work can add density-matrix simulation and depolarizing/readout noise models.
- **CPU / single-node RAM limit:** Beyond ~25–30 qubits, even `O(2ⁿ)` statevectors exceed laptop RAM; future work includes GPU backends (`CuPy`/`JAX`) or Matrix Product State (MPS) tensor networks.
- **Circuit optimization:** Gate fusion and transpilation passes could accelerate deep circuits further.

---

## References

- [IBM Quantum Learning — Basics of Quantum Information (Single Systems, Circuits, Multiple Systems, Qiskit)](https://quantum.cloud.ibm.com/learning/courses/basics-of-quantum-information)
- [IBM Quantum Learning — Fundamentals of Quantum Algorithms](https://quantum.cloud.ibm.com/learning/courses/fundamentals-of-quantum-algorithms)
- [3Blue1Brown — Essence of Linear Algebra (Ch. 3 & 4)](https://3blue1brown.com/topics/linear-algebra)
- [Quantum Country](https://quantum.country/)
- [NPTEL — Quantum Algorithms and Qiskit](https://nptel.ac.in/courses/106106232)
- [NumPy Docs — `tensordot`, `moveaxis`, `kron`](https://numpy.org/doc/stable/reference/generated/numpy.tensordot.html)
- Qiskit Textbook — *Multiple Qubits and Entangled States*
- QOSF Mentorship — *Statevector Simulator Screening Task*

---

## AI Assistance Acknowledgment

I used an AI coding assistant (Antigravity / Gemini) to help structure the Google Colab notebook, refine my plain-English explanations and commented code for both the `KroneckerEngine` and `TensorEngine` simulators, draft this README, and outline the presentation slides. All code was executed and verified against Qiskit (`Statevector` fidelity = `1.000000000000` across all benchmarks), and I reviewed every section so that I can explain the linear algebra, tensor contraction, observables, algorithms, and benchmark results.
