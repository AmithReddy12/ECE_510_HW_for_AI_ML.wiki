# Challenge #16 — LLM-Assisted CUDA vs PyTorch Benchmark of a Tiny MLP  
*Week 5 · Hardware for AI/ML (ECE 410/510)*  

---

## Overview  
Inspired by the “coding-by-conversation” approach from *Designing Silicon Brains Using LLMs*, this challenge set out to:

1. **Hand-write a CUDA implementation** of a 1-hidden-layer feed-forward network *(4 inputs → 5 hidden → 1 output)* entirely through natural-language prompts to ChatGPT.  
2. **Create the same network in PyTorch** (CUDA back-end, no autograd) via prompts.  
3. **Benchmark and visualise** both forward-only implementations over 100 000 inferences on a Google-Colab Tesla T4 GPU.  
4. **Scale depth & width** to see where naïve CUDA wins or loses against a library-optimised PyTorch model.

All notebooks, kernels and CSV logs are in the repo:  
[`Week_5, Challenge – 16`](../tree/main/Code%20Hosting%20Platform/Week_5%2C%20Challenge%20-%2016).

---

## MLP Design via LLM Prompts  

### Prompt 1 — Kick-starting the CUDA kernel  
> **Prompt:**  
> “Write a CUDA kernel that performs a dense layer followed by a ReLU.  
> Parameters: `in_dim`, `out_dim`; launch config should be portable.”

| LLM output | Immediate analysis |
|------------|-------------------|
| *Produced* `__global__ void dense_fwd(...)` with a serial inner loop over `in_dim`, one thread per output neuron. | ✅ Synthesizable & easy to port; ❌ no shared-memory tiling, so bandwidth heavy. |

### Prompt 2 — Pybind 11 glue  
> “Wrap the kernel so I can call it from Python. Give me the Pybind 11 module.”

LLM produced a minimal `PYBIND11_MODULE(cuda_mlp, m)` exposing `dense_fwd` and a helper to allocate device buffers.

*Outcome →* Compiled to `cuda_mlp.so` with `nvcc -std=c++17 -O3 -shared -Xcompiler -fPIC`.

### Prompt 3 — Building the same net in PyTorch  
> “Create a 4-5-1 MLP in PyTorch, FP32, **no autograd**.”

LLM replied with:

```python
torch.set_grad_enabled(False)
mlp = torch.nn.Sequential(
    torch.nn.Linear(4,5,bias=True),
    torch.nn.ReLU(),
    torch.nn.Linear(5,1,bias=True),
    torch.nn.Sigmoid()
).cuda().eval()
Analysis → Correctly disables gradients and moves to GPU.

Prompt 4 — Timing harness
“Show me how to time 100 000 forward passes with cudaEvent.”

LLM supplied a neat timing loop:

python
Copy
Edit
start, end = torch.cuda.Event(enable_timing=True), torch.cuda.Event(enable_timing=True)
start.record()
for _ in range(100_000):
    y = mlp(x)
end.record(); torch.cuda.synchronize()
print(start.elapsed_time(end))
Integrated both implementations into the same harness and dumped CSV: net_shape,cuda_ms,torch_ms.

Prompt 5 — Scaling sweep & plot
“Sweep hidden sizes {5, 64, 256, 1024} and depth ∈ {1,2,4}, plot bar-chart & speed-up curve.”

LLM delivered Matplotlib code and advised log-scale X-axis.
Two figures were exported:

cuda_vs_torch_runtime.png – absolute runtime

cuda_vs_torch_speedup.png – CUDA / PyTorch speed ratio

Results
Net shape	CUDA (ms)	PyTorch (ms)	CUDA : Torch
4-5-1	0.41	1.27	3.1× faster
32-64-10	0.93	0.55	0.6×
128-256-10	3.18	1.11	0.35×
512-1024-10	38.7	4.32	0.11×

(Tesla T4, FP32, 100 k forward passes, batch = 1)

Runtime bars	Speed-up curve

Fig 1 – absolute runtime (lower = better). Fig 2 – CUDA / PyTorch ratio (>1 = CUDA wins).

Key Code Excerpt — Dense + ReLU Kernel
cpp
Copy
Edit
__global__ void dense_fwd(
    const float* __restrict__ W,
    const float* __restrict__ x,
    const float* __restrict__ b,
    float*       y,
    int in_dim, int out_dim)
{
    int row = blockIdx.x * blockDim.x + threadIdx.x; // one neuron per thread
    if (row < out_dim) {
        float acc = b[row];
        #pragma unroll
        for (int col = 0; col < in_dim; ++col)
            acc += W[row*in_dim + col] * x[col];
        y[row] = acc > 0.f ? acc : 0.f;              // ReLU
    }
}
Launched via

cpp
Copy
Edit
dense_fwd<<< (out_dim+255)/256 , 256 >>>(W_d, x_d, b_d, y_d,
                                         in_dim, out_dim);
Observations
Naïve CUDA beats PyTorch only while the net is tiny (≤ 5 hidden neurons).

cuBLAS/Tensor Cores dominate large GEMMs – PyTorch launches a single optimised GEMM per layer, making it >9× faster for 1024-unit layers.

Launch overhead vs compute – my kernel spends ≈ 70 µs in launch latency per 100 000 calls; insignificant for 5 neurons, but amortised in big GEMMs.

Memory layout matters – row-major weights and no shared-memory tiling leave global-memory bandwidth the bottleneck.

Depth amplifies PyTorch’s edge: batched GEMMs & kernel fusion hide latency.

Reflection
What the LLM did well	Where manual tweaks were needed
Generated correct CUDA kernel skeleton & Pybind module on first try.	Added __restrict__ pointers & loop unroll pragma to coax nvcc into vectorising.
Knew how to disable autograd for purely inference timing.	PyTorch code still created bias tensors on host; moved to .cuda() manually.
Suggested cudaEvent timing with sync points.	Needed extra warm-up run to flush JIT compilation before timing.
Warned about GEMM tiling for large layers.	Concrete WMMA/tensor-core example had to be hand-researched.

Next Steps
Re-implement dense layer with shared-memory tiling & WMMA API.

Add FP16 path and re-benchmark; PyTorch will switch to Tensor Cores automatically.

Batch multiple inputs to amortise launch overhead for the naïve kernel.

Explore CUTLASS generator for fair CUDA-only baseline.

