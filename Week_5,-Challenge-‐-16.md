# ⚡ Challenge #16 – CUDA vs PyTorch Feed-Forward Benchmark

## 🧠 Objective
This challenge compares the runtime performance of a simple **multi-layer perceptron (MLP)** implemented using:
- **Hand-written CUDA (C++)**
- **High-level PyTorch (Python)**

The aim is to analyze the efficiency trade-offs between low-level GPU programming and PyTorch’s optimized libraries.

---

## 🔨 Network Architecture
We implemented a basic feed-forward neural network with:
- Input layer: 4 neurons
- Hidden layer: 5 neurons
- Output layer: 1 neuron
- Activation: ReLU (for hidden), identity (for output)
- Inference only (no training)

---

## ⚙️ Tools and Environment
- **PyTorch** version: `2.3.0+cu124`
- **CUDA** version: `12.4`
- **GPU**: NVIDIA Tesla T4 (via Google Colab)
- **Compiler**: `nvcc`
- **Notebook**: `mlp_benchmark.ipynb`

---

## 🚀 Steps Taken

### ✅ 1. CUDA Implementation
- Created a simple kernel-based implementation of a 4-5-1 MLP using CUDA C++.
- Hardcoded weights and manually applied matrix multiplication and ReLU activation.
- Ran inference for batch sizes of \(2^{10}\) to \(2^{20}\).
- Measured and saved timing with `cudaEventRecord`.

File: `ff_cuda.cu`

### ✅ 2. PyTorch Implementation
- Built the same 4-5-1 network using `torch.nn.Linear` layers.
- Moved tensors to CUDA device and ran inference across the same batch sizes.
- Recorded runtimes using Python’s `time.perf_counter`.

File: `mlp_benchmark.ipynb`

### ✅ 3. Performance Comparison
- Generated a CSV file: `timings.csv` with 3 columns:
  - Batch size
  - Total runtime (ms)
  - CUDA kernel-only runtime (for CUDA version)

- Plotted the results using `matplotlib`:
  - Saved as `plot.png`

---

## 📁 Repository Structure
mlp-comparison/
├── ff_cuda.cu # CUDA implementation of 4-5-1 MLP
├── mlp_benchmark.ipynb # PyTorch version + comparison code
├── timings.csv # Benchmark data (batch size vs runtime)
├── plot.png # Performance graph
└── README.md # This file

yaml
Copy
Edit

---

## 📈 Results & Observations
- PyTorch showed optimized performance for large batch sizes due to its cuDNN backend.
- CUDA was initially faster for small batches but scaled less efficiently.
- For batch sizes > \(2^{17}\), PyTorch outperformed raw CUDA in total throughput due to highly optimized GPU memory management.

---

## ✅ Key Learnings
- PyTorch is well-suited for high-level development and scalable performance.
- CUDA allows fine-grained optimization but requires more engineering effort.
- Performance benchmarking is essential to decide between abstraction (PyTorch) and control (CUDA).

---

## 🔗 References
- [PyTorch Official Docs](https://pytorch.org/docs/stable/index.html)
- [CUDA Programming Guide](https://docs.nvidia.com/cuda/)
- [Google Colab](https://colab.research.google.com)