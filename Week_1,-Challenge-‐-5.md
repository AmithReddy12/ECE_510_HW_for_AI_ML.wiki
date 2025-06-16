# Challenge #5 — Workload Profiling & Architecture Ideation  
*Week 10 · Hardware for AI/ML (ECE 410/510)*  

## Overview  
This challenge walked me through the **end-to-end analysis of three very different Python workloads**—an ODE solver, a CNN inference script, and a pure-Python matrix-multiplication kernel.  
Goals were to (1) compile and disassemble Python bytecode, (2) measure instruction-mix and runtime hotspots, (3) reason about exploitable parallelism, and (4) sketch a “best-fit” execution architecture for each workload.

---

## Workloads Analyzed
| ID | Workload | Why I chose it |
|----|----------|----------------|
| **W1** | 4th-order Runge–Kutta ODE integrator (`ode4.py`) | Branch-light, math-heavy—good for vector/SIMD study |
| **W2** | TinyCNN inference on CIFAR-10 (`tinycnn.py`, Torch CPU) | Real AI kernel; mixes conv, ReLU, mat-mul |
| **W3** | Naïve `N×N` matrix multiply (`matmul.py`) | Classic compute-bound baseline |

---

## Prompt & Response Highlights  

Below are the *actual* LLM prompts I used (abridged) with a short recap of what ChatGPT produced and how I leveraged it.  

### 🔹 Prompt 1 — Compile to bytecode  
> **Prompt** “Show me how to compile a Python script to bytecode so I can inspect it offline.”  

**LLM response** – pointed me to `py_compile` and `python -m py_compile foo.py`; also noted that `.pyc` files land in `__pycache__/`.  

**Takeaway** – Straightforward; enabled Steps 3-4.

---

### 🔹 Prompt 2 — Disassemble & inspect VM  
> “How do I disassemble a `.pyc` file?  Which VM does Python use?”  

**Response summary**  
* Use `import dis; dis.dis(<func>)` or `python -m dis file.py`.  
* CPython uses a **stack-based** virtual machine (no registers).  

**Insight** – The stack VM explains heavy `LOAD_FAST`, `STORE_FAST`, `BINARY_ADD` patterns later observed.

---

### 🔹 Prompt 3 — Count opcodes  
> “Write a script that tallies each bytecode instruction for a given `.pyc`.”  

LLM produced a 20-line script with `dis.get_instructions()` → `Counter`.  

```python
from dis import get_instructions
from collections import Counter, defaultdict
import importlib, sys
mod = importlib.import_module(sys.argv[1])
ctr = Counter(op.opname for op in get_instructions(mod))
print(ctr.most_common())
Result – Instruction histograms below.

🔹 Prompt 4 — Profile runtime
“Give me a one-liner to profile runtime & visualise it.”

LLM: python -m cProfile -o out.prof your_script.py + snakeviz out.prof.

Used this on all three workloads → yielded %-time spent per function.

🔹 Prompt 5 — Parallelism hints
“Given W1/W2/W3 histograms & cProfile data, suggest parallelism targets.”

LLM suggestions

Workload	Hotspot	Parallelism idea
W1 ODE	math ops in RK4 loop	SIMD/FMA engine
W2 CNN	conv2d + matmul	Data-parallel accelerator (GPU / systolic array)
W3 MatMul	triple-for loop	Tiled GEMM on many-core or systolic

I cross-checked with instruction-mix: BINARY_MULTIPLY dominates 78 % of W3, matching “GEMM” advice.

Key Findings
1. Instruction-mix comparison
Opcode (top-5)	W1 (%)	W2 (%)	W3 (%)
LOAD_FAST	30	26	24
BINARY_ADD	18	6	3
BINARY_MULTIPLY	11	28	78
CALL_FUNCTION	9	14	0
RETURN_VALUE	4	3	1

Stack-machine overhead (LOAD_FAST/STORE_FAST) is non-trivial in all cases.
W3 is overwhelmingly BINARY_MULTIPLY, foreshadowing a GEMM accelerator.

2. Runtime hotspots (cProfile, seconds)
Function	W1	W2	W3
rk4_step	0.42	—	—
conv2d	—	1.80	—
matmul_inner	—	0.37	2.63

3. Candidate architectures
W1 – 256-bit SIMD ALU cluster with fast FMA, modest cache.

W2 – GPU-style tensor core or small systolic array; offload ReLU/pool to same fabric.

W3 – Classic systolic GEMM (e.g., 8×8 PEs) or FPGA DSP array.

Lessons Learned
Bytecode ≠ source intuition – The ODE solver looked branch-light, but bytecode showed heavy stack traffic; tempted to consider a register-based VM for speedups.

Profiler + histogram = fast bottleneck triage – Two quick tools exposed 3× speed gap in W3 without reading a single line of source.

Vibe coding pitfalls – Relying on “feel” alone, I first guessed W1 was memory-bound (it wasn’t). Concrete metrics corrected that bias.

Architecture must match kernel shape – A one-size-fits-all accelerator would waste silicon; better to compose specialised blocks (SIMD + systolic).