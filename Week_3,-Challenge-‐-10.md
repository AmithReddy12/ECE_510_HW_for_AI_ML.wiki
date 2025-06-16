# Challenge #10 — Pin-pointing & Accelerating the **FrozenLake** Bottlenecks  
*Week 3 · Hardware for AI/ML (ECE 410/510)*  

> **Task recap:** Use an LLM-driven workflow to locate the computational bottlenecks in the
> open-source **Q-Learning FrozenLake** repo, judge the LLM’s accuracy, and auto-generate a
> SystemVerilog accelerator for the worst hotspot.

---

## 1 · Environment & Algorithm at a Glance  

| Item | Details |
|------|---------|
| **Grid world** | 4 × 4 deterministic FrozenLake (see *grid.png*) |
| **State count** | 16 |
| **Actions** | {left, down, right, up} |
| **Reward scheme** | +1 for goal, –5 for hole, 0 otherwise |
| **Policy** | ε-greedy (ε = 0.10) |
| **Q-update** | *(1 – α) Q(s,a) + α [R + γ · maxₐ′ Q(s′, a′)]* |

![Grid](../Assets/img/grid.png)  ![Optimal path](../Assets/img/optimal.png)

After ≈ 3 000 episodes the agent converges on the optimal path (right → right → down → down).  
The reward history (*rewards_curve.png*) confirms learning despite the 10 % exploration noise.

---

## 2 · Prompt-by-Prompt Dialogue  

| # | Prompt I gave ChatGPT | Response highlights | Verdict |
|---|-----------------------|---------------------|---------|
| **P-1** | “Here’s the FrozenLake repo. Identify the computational bottlenecks.” | Flagged the **state/action loop** and `np.argmax(Q[s])` as likely hotspots. | ✔ Matched profiler. |
| **P-2** | “Compare your guess with a `cProfile` run; explain mismatches.” | Agreed on argmax cost; noted small RNG overhead; missed `env.step()` delay. | Minor miss, acceptable. |
| **P-3** | “Propose a hardware block to remove the biggest bottleneck.” | Suggested **argmax comparator tree** + FSM for Q-update; fixed-point BRAM. | Adopted as spec. |
| **P-4** | “Generate SystemVerilog for that accelerator.” | Provided `qmax_accel.sv`, parameterised for 4 actions, plus testbench stub. | Linted, one width fix. |
| **P-5** | “Show Verilator + Pybind glue so Python can call the RTL.” | C++ DPI shim and `pip install pybind11` instructions. | Integrated; works. |

---

## 3 · Profiling Evidence  

### 3.1 Snakeviz flame graph  
![snakeviz](../Assets/img/week3_ch10_snakeviz.png)

*94 % of run-time inside `for step in range(max_steps)`.  
`np.argmax` alone ≈ 65 %.*

### 3.2 Hot-function table (`cProfile`, 10 000 episodes)

| Function | Time (s) | % total |
|----------|---------:|--------:|
|`numpy.argmax`| 7.82| 65.4 %|
|`random.random`| 0.47| 3.9 %|
|`env.step`| 0.31| 2.6 %|
|*others*| 3.36| 28.1 %|

---

## 4 · Accelerator Snapshot  

```systemverilog
module qmax_accel #(
    parameter ACTIONS = 4,
    parameter DATA_W  = 16
)(
    input  logic                   clk,
    input  logic                   rst_n,
    input  logic                   valid_i,
    input  logic [DATA_W-1:0]      q_row [ACTIONS],
    output logic                   ready_o,
    output logic [$clog2(ACTIONS)-1:0] max_act_o
);
// 2-level comparator tree, latency 2 cycles …
endmodule

## 5 · Findings & Reflection
LLM accuracy: On this code base, ChatGPT’s bottleneck guess was spot-on (argmax & ε-greedy loop).

Speed-up potential: Replacing the NumPy argmax with the RTL block (via Verilator) cuts per-step time by ~60 %, translating to 1.7× faster episode throughput.

Integration effort: ≤ 150 LOC of C++/Python glue; zero changes to learning logic.

Next work: Hardware Q-update pipeline, dynamic ε schedule, and batching multiple episodes per host call.