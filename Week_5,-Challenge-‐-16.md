
# ⚡ Challenge 16 – CUDA vs PyTorch Feed‑Forward Benchmark

## 🧠 Objective
Compare the runtime performance of a minimal multi-layer perceptron (MLP) implemented two ways:
- A hand-written CUDA kernel
- A high-level PyTorch version using `torch.nn.Linear`

Both implementations perform forward propagation on a large batch of 1 million samples through a 4-5-1 fully connected neural network. This challenge explores efficiency, GPU utilization, and optimization strategies between the two approaches.

---

## 📁 What This Repo Contains

- `ff_cuda.cu`: Hand-written CUDA C++ implementation (forward pass using 2 kernels)
- `mlp_benchmark.ipynb`: Reproducible Google Colab notebook with PyTorch comparison
- `timings.csv`: Benchmark data — columns: `N, total_ms, kernel_ms` (for various width scales)
- `plot.png`: Bar chart showing runtime vs. width scaling
- `README.md`: This documentation file

---

## 🎯 Learning Goals

- Understand how forward propagation can be implemented both in CUDA and PyTorch
- Benchmark and visualize performance differences
- Identify when low-level control (CUDA) is beneficial vs. when high-level abstraction (PyTorch/cuBLAS) is more efficient

---

## ⚙️ Environment

- Platform: Google Colab (Free Tier)
- GPU: NVIDIA Tesla T4 (15 GB VRAM)
- CUDA: 12.4 (installed via `apt`)
- PyTorch: 2.3.0 + cu124
- Compiler: `nvcc` 12.x

---

## 🛠️ How to Reproduce

### ✅ One-liner
Open `mlp_benchmark.ipynb` in Colab → **Runtime** > **Change runtime type** > **GPU** → Run All Cells.

---

### 🧩 Manual Steps

#### Step 0: GPU Setup
```bash
!nvidia-smi
!apt-get update -qq
!apt-get install -y nvidia-cuda-toolkit
!nvcc --version
```

#### Step 1: Compile & Run CUDA Version
```bash
!nvcc -O3 ff_cuda.cu -o ff_cuda
!./ff_cuda  # Outputs: "CUDA forward pass: X.XXX ms"
```

#### Step 2: Run PyTorch Version
```python
import torch, time
# PyTorch code in mlp_benchmark.ipynb
```

Each implementation processes **1,000,000 random input samples** through a 4 → 5 → 1 neural network.

---

## 📈 Key Results (Tesla T4, Batch = 1M)

| Implementation     | Time (ms)     |
|--------------------|---------------|
| CUDA C++ kernels   | ⚡ ~47.76 ms   |
| PyTorch (cuBLAS)   | ⚡ ~36.54 ms   |

> Note: Your actual timings may vary slightly. In general, PyTorch performs faster on larger and wider layers due to cuBLAS optimizations.

For width-scaling experiments (4·k → 5·k → 1, k = 1 to 16), see `plot.png`.

---

## 🔍 Observations

- For tiny networks, hand-written CUDA can be faster due to minimal overhead.
- PyTorch becomes significantly more efficient for larger width/depth, as cuBLAS fuses and optimizes the matmul operations using shared memory.
- Matrix-vector ops are better handled in cuBLAS due to tiling, caching, and internal thread-level optimizations.
- CUDA code only remains competitive for narrow nets with very light workloads.

---

## ✅ Takeaways

- **Use CUDA** for tight control and micro-optimizations on small models or special hardware.
- **Use PyTorch/cuBLAS** for rapid deployment, large batch training, or production inference with optimized GEMV.
- Writing a **fused/tiled kernel or using WMMA on Tensor Cores** can close the performance gap — but that is beyond this challenge's scope.

---

## 📊 Repository Structure

```
mlp-cuda-pytorch-benchmark/
├── ff_cuda.cu               # CUDA implementation of forward pass
├── mlp_benchmark.ipynb      # Google Colab notebook using PyTorch
├── timings.csv              # Runtime results (total, kernel only)
├── plot.png                 # Bar chart showing speedup comparisons
└── README.md                # This file
```

---

## 🔗 References

- [Easy CUDA Intro Blog (NVIDIA)](https://developer.nvidia.com/blog/easy-introduction-cuda-c-and-c)
- [PyTorch Docs](https://pytorch.org/docs/stable/index.html)
- [cuBLAS Library](https://docs.nvidia.com/cublas/)
- [Google Colab](https://colab.research.google.com)

---
