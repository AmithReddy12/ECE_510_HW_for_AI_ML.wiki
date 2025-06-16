
# 🧠 Challenge 19 – Binary Leaky-Integrate-and-Fire (LIF) Neuron

## 🔍 Overview

This repository implements a **binary fixed-point Leaky-Integrate-and-Fire (LIF) neuron** using SystemVerilog. The design simulates the neuron's membrane potential updates across multiple scenarios and verifies its correctness using a simple testbench. All development and testing were done online using **EDA Playground**, allowing easy sharing and experimentation.

🔗 **Live playground link:** [https://edaplayground.com/x/8UqP](https://edaplayground.com/x/8UqP)

---

## 📂 Repository Contents

| File           | Purpose                                                                  |
|----------------|--------------------------------------------------------------------------|
| `lif_neuron.sv`| Parameterized LIF neuron module using Q4.4 fixed-point arithmetic        |
| `lif_tb.sv`    | Testbench that simulates 4 behavior scenarios                            |
| `waveform.png` | Screenshot of membrane potential and spikes using EPWave                |
| `lif.vcd`      | VCD output file from simulation (optional)                               |
| `README.md`    | This file                                                                 |

---

## ⚙️ Design Parameters

- **Bit Width (W):** 8 bits
- **Fixed-point Format (Q):** Q4.4 (4 integer bits, 4 fractional bits)
- **Leak Factor (λ):** 0.75 → 8'sd12
- **Threshold (θ):** 1.00 → 8'sd16

### Membrane Potential Update Rule:
```
P_next = (λ * P + I) >> FRACT;
if (P_next ≥ θ) then spike and reset;
```

- Reset is modeled as `P = P - θ` to simulate refractory drop.

---

## 🧪 Simulation Setup

### ▶️ Running Locally with Icarus Verilog
```bash
# Install tools (once)
sudo apt install iverilog gtkwave

# Compile and simulate
iverilog -g2012 lif_neuron.sv lif_tb.sv -o lif_sim
vvp lif_sim          # Generates lif.vcd

# View waveform (optional)
gtkwave lif.vcd &
```

- Simulation is lightweight and completes in < 1µs
- Produces `lif.vcd` for waveform inspection
- No runtime errors observed

### 🌐 Rerunning in EDA Playground

1. Open the public share link
2. Select tool: `Icarus Verilog` or `Synopsys VCS`
3. Set Top Module = `lif_tb`
4. Click **Run**
5. Open **EPWave** → Load `lif.vcd` → Inspect membrane potential & spike output

---

## 📈 Test Results

| Scenario                  | Input Pattern        | Expected Behavior                      | Observed |
|--------------------------|----------------------|----------------------------------------|----------|
| ① Sub-threshold Stimulus | I = 1 for 10 cycles  | P accumulates < θ, no spike            | ✅        |
| ② Accumulate & Spike     | I = 1 for 20 cycles  | Spike occurs when P ≥ θ                | ✅        |
| ③ Leak Only              | I = 0 for 30 cycles  | P gradually decays toward 0            | ✅        |
| ④ Strong Single Input    | 1 large I spike      | Immediate spike                        | ✅        |

(Refer to `waveform.png` for visual proof)

---

## ✍️ Takeaways

- Q4.4 format keeps all arithmetic **combinational** and simple (multiplications replaced with shifts)
- Parameterization enables dynamic exploration of leak and threshold values
- EDA Playground is highly effective for **quick, shareable digital neuromorphic experiments**
  - Easy simulation, waveform capture, and public sharing in under 30 seconds

---

> 🎯 Push this to GitHub with your test cases, waveforms, and README to show a complete digital neuromorphic modeling example!
