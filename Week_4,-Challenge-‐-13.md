
# 🚀 SAXPY Benchmarking with CUDA on Google Colab

## 📌 Challenge Overview
This challenge aimed to benchmark the performance of the **SAXPY (Single-Precision A·X Plus Y)** operation using **CUDA** on the GPU. We explored performance scaling as the input size increased and profiled both total execution time and kernel-only execution time.

---

## 🧠 What is SAXPY?
SAXPY stands for:

> **Single-Precision Alpha X Plus Y**  

Mathematically: `Y = α * X + Y`

This is a foundational operation in linear algebra, used widely in machine learning and numerical computing.

---

## ⚙️ Environment Setup (Google Colab)
Google Colab was used to leverage an NVIDIA Tesla T4 GPU with minimal setup. Key steps:

```bash
!apt-get update -qq
!apt-get install -y nvidia-cuda-toolkit
!nvcc --version
```

---

## 🧩 Steps Followed

### ✅ 1. Cloned the Example Repo
```bash
git clone https://github.com/NVIDIA-developer-blog/code-samples.git
```

### ✅ 2. Created `saxpy_bench.cu`
- Modified SAXPY code to loop over sizes from `2^15` to `2^25`
- Added CUDA profiling using `cudaEventRecord`
- Output written to `saxpy_times.csv`

### ✅ 3. Compiled and Executed
```bash
!nvcc saxpy_bench.cu -o saxpy
!./saxpy
```

### ✅ 4. Visualization with Matplotlib
- Parsed CSV in `saxpy_colab.ipynb`
- Plotted a bar graph comparing:
  - Total execution time
  - Kernel execution time
- Saved as `plot.png`

---

## 📁 Repository Structure
```
saxpy-challenge/
├── saxpy_bench.cu            # CUDA benchmark code
├── saxpy_colab.ipynb         # Colab notebook for running and plotting
├── saxpy_times.csv           # Output timing data
├── plot.png                  # Visual comparison chart
└── README.md                 # Challenge summary and documentation
```

---

## 📊 Observations
- GPU parallelism scales effectively with problem size
- Memory transfers become significant at higher scales
- Optimal size range observed: around `2^20` to `2^24`

---

## ✅ Key Takeaways
- Learned to profile CUDA kernels using events
- Observed how total execution time includes both computation and memory transfer
- Demonstrated end-to-end performance benchmarking using free GPU resources

---

## 🌐 References
- [CUDA SAXPY Blog](https://developer.nvidia.com/blog/easy-introduction-cuda-c-and-c)
- [Google Colab](https://colab.research.google.com)
