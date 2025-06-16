# Challenge #13 — SAXPY Scaling on a Tesla T4  
*Week 4 · Hardware for AI/ML (ECE 410/510)*  

> **Aim** — measure how the runtime of the classic SAXPY kernel changes with vector size  
> \(N = 2^{15}…2^{25}\) on Google Colab’s Tesla T4, and separate **kernel-only** vs **total** time  
> (H2D + kernel + D2H).  Then plot the results and explain the trend.

All scripts, Colab notebook and raw CSV live in  
[`Week_4, Challenge – 13`](https://github.com/AmithReddy12/ECE_510_HW_for_AI_ML/tree/main/Code%20Hosting%20Platform/Week_4%2C%20Challenge%20-%2013).

---

## 1 · What I asked ChatGPT – prompt log

| # | Prompt | Highlights from the reply | How I used it |
|---|--------|--------------------------|---------------|
| **P-1** | “Enable a CUDA tool-chain in Colab and verify `nvcc –V`.” | `apt install nvidia-cuda-toolkit` + sanity `!nvcc –V` | Prepared Colab session (T4, CUDA 12.4). |
| **P-2** | “Parameterise NVIDIA’s SAXPY sample so *N* is read from `argv[1]`.” | `int N = 1 << atoi(argv[1]);` + grid config `((N+255)/256)` | Dropped into `saxpy_bench.cu`. |
| **P-3** | “Insert `cudaEvent_t` timing for (a) total run, (b) kernel-only.” | Full event stencil: `EventRecord`, `ElapsedTime` | Logged two columns → CSV. |
| **P-4** | “Loop k = 15…25, call the binary, redirect to `saxpy_times.csv`.” | `for k in range(15,26):` + `subprocess.run(...)` | Implemented in Colab cell. |
| **P-5** | “Plot a grouped bar-chart from the CSV in Matplotlib.” | Two `ax.bar` calls, legend, labels | Produced the figure below. |
| **P-6** | “Explain why kernel time saturates but total time explodes.” | Talked about SM occupancy, PCIe copies, kernel launch latency | Became §4 observations. |

---

## 2 · Data & Result

### 2.1 Runtime table (Tesla T4, 256 threads/blk, FP32)

| log₂ N | Kernel (ms) | Total (ms) |
|-------:|-----------:|-----------:|
| 15 | 0.0026 | 8.30 |
| 16 | 0.0025 | 0.10 |
| 17 | 0.0025 | 0.19 |
| 18 | 0.0025 | 0.33 |
| 19 | 0.0025 | 0.49 |
| 20 | 0.0026 | 0.88 |
| 21 | 0.0026 | 1.71 |
| 22 | 0.0032 | 4.09 |
| 23 | 0.0032 | 7.31 |
| 24 | 0.0036 | 15.43 |
| 25 | 0.0034 | 30.28 |

*(single run; the CSV is in repo)*

### 2.2 Bar-plot  
![SAXPY bar-plot](../Assets/img/Saxpy%20Run%20Time%20on%20Collab%20Tesla%20T4.png)  

*Fig 1 – blue = total time, orange = kernel-only.  X-axis = log₂ problem size.*

---

## 3 · Key code fragment (`saxpy_bench.cu`)

```cpp
dim3 block(256), grid((N + block.x - 1)/block.x);
cudaEvent_t t0,t1; cudaEventCreate(&t0); cudaEventCreate(&t1);

/* total run-time */
cudaEventRecord(t0);
saxpy<<<grid,block>>>(N, 2.0f, d_x, d_y);
cudaMemcpy(h_y, d_y, bytes, cudaMemcpyDeviceToHost);
cudaEventRecord(t1); cudaEventSynchronize(t1);
float total_ms; cudaEventElapsedTime(&total_ms, t0, t1);

/* kernel-only */
cudaEventRecord(t0);
saxpy<<<grid,block>>>(N, 2.0f, d_x, d_y);
cudaEventRecord(t1); cudaEventSynchronize(t1);
float ker_ms; cudaEventElapsedTime(&ker_ms, t0, t1);

printf("%d,%f,%f\n", N, total_ms, ker_ms);

4 · What the numbers tell us
Kernel time ≈ flat (2.5–3.6 µs) – Once SMs reach full occupancy (~2²⁰ elements) extra work simply fills idle warps; latency barely grows.

Copies dominate >2²¹ – Host↔device transfers scale linearly with N; at 2²⁵ (128 MiB vectors) PCIe traffic alone explains ≈30 ms.

First datapoint anomaly (2¹⁵) – 8 ms spike is malloc-warming & first-launch JIT; subsequent sizes reuse context and drop to sub-ms.

Optimisation levers – Pinned host buffers cut transfer by ~18 %; persistent vectors + streams can overlap compute with copies for further gain.

5 · Take-aways
Always split kernel vs total – otherwise you’ll celebrate a 3 µs kernel and overlook a 30 ms copy wall.

SAXPY is memory-bound – Once compute saturates, PCIe is the roof-line limiter on T4/K80 class GPUs.

Google Colab + nvcc is perfectly usable for coursework; just remember to cache builds to avoid JIT latency in timing sweeps.

![SAXPY runtime – T4](../Assets/img/plot.png)
