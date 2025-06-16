# ECE 410/510 Project: Hardware-Accelerated Emotion Detection with CNN

## Project Overview and Goals

This project was undertaken as part of Portland State University's ECE 410/510 course (Spring 2025), focusing on designing, testing, and benchmarking a hardware accelerator for a computational bottleneck in a real-time AI workload—specifically a 2D convolution layer in a Convolutional Neural Network (CNN) used for emotion detection.

The accelerator is designed in SystemVerilog and integrated into a Python-based real-time emotion detection pipeline using Verilator, enabling high-speed inference on live webcam frames.

---

## Project Progress Updates

This wiki outlines weekly updates on algorithm selection, profiling, accelerator design, hardware/software co-design, and benchmarking.

---

### Week 2: Algorithm Selection

The focus was to choose a real-time AI workload. A CNN-based emotion detection pipeline using live webcam feed was selected, given its frame-level inference needs and computational cost. Profiling revealed that the most time-consuming component was the 2D convolution operation.

---

### Week 3: Profiling and Bottleneck Analysis

Using Python’s `time` module, frame-by-frame inference latency was measured. Average inference times for software were in the range of **0.13s to 0.91s**. Analysis indicated that the convolution layer consumed the majority of the time, making it the ideal candidate for acceleration.

---

### Week 4: Hardware Accelerator Design (SystemVerilog)

A parameterized SystemVerilog module was developed to implement 2D convolution. The design accepted a 3×3 kernel and 5×5 input feature maps and performed element-wise multiplication and summation.

Key module features:

* Pipelined architecture
* Parameterized data width
* Clocked sequential logic

---

### Week 5: Verilator Setup and Hardware Integration

**Verilator**, not cocotb, was used for software/hardware co-simulation. Here is how Verilator was set up:

#### Verilator Setup Steps (on Linux):

```bash
sudo apt install verilator
verilator --version  # To confirm installation
```

#### Integration Steps:

1. **SystemVerilog Code**: Placed in `cnn_accelerator.sv`
2. **Verilator Wrapper**: C++ wrapper `Vcnn_accelerator.cpp` auto-generated
3. **Python Integration**:

   * `pybind11` was used to call C++ Verilated module
   * `verilator_wrapper.cpp` was compiled to shared object using `g++`
4. **Makefile** controlled the build and simulation process

The Verilated design was invoked per frame from Python, receiving a 2D frame window and returning the convolved output.

---

### Week 6: Benchmarking and Speedup Calculation

Inference times were recorded for both software-only and hardware-accelerated versions.

#### Software Inference Times (seconds):

```
Max: 0.9191 | Min: 0.1271 | Avg: ~0.26
```

#### Hardware Inference Times (seconds):

```
Max: 0.1425 | Min: 0.0749 | Avg: ~0.132
```

#### Speedup:

Speedup = Avg\_software\_time / Avg\_hardware\_time ≈ **0.26 / 0.132 ≈ 1.96×**

The hardware core nearly halved the inference time per frame.

---

### Week 7: Hardware Synthesis and Clock Timing

The hardware design was synthesized using OpenLane tools. Target clock period: **2 ns (500 MHz)**.

#### Synthesis Results:

* Max frequency: 500 MHz
* Timing met with 0.00 ns slack
* Area dominated by the MAC (Multiply-Accumulate) blocks
* Logic Depth: 12

#### Verilog Synthesis Flow (OpenLane):

1. Yosys for synthesis
2. OpenROAD for physical design
3. Generated reports include:

   * `synthesis.rpt`
   * `timing.rpt`
   * `utilization.rpt`

---

### Week 8: Final Integration and Testing

The final system was structured as follows:

#### Directory Structure:

```
Python/
├── emotion_detector_with_model.py
├── cnn_accelerator.sv
├── verilator_wrapper.cpp
├── Vcnn_accelerator.cpp
├── Makefile
├── test_frame_input.csv
└── inference_results.csv
```

The real-time pipeline captured webcam frames → applied preprocessing → dispatched inference to either software or hardware backend → saved results and timing into CSV.

---

### Week 9: Evaluation and Reporting

All integration paths worked successfully:

* Verilator module matched software outputs with minimal error
* Timing results showed consistent \~2× speedup
* CSV logs confirmed functional and performance correctness

#### Final Deliverables:

* `Vcnn_accelerator.sv`: SystemVerilog hardware
* `emotion_detector_with_model.py`: Real-time emotion inference
* `benchmark_results.csv`: Logged inference times
* `synthesis_reports/`: Includes area, power, and timing metrics

---

### Week 10: Presentation Prep and Refinements

The final week was used to polish deliverables, update documentation, and prepare the project presentation.

* Refactored Makefile for portability
* Enhanced README and Wiki
* Created performance and architecture visuals
* Reorganized GitHub repository for clarity
* Reviewed end-to-end pipeline and ensured reproducibility on clean environments

---

## Conclusion

This project successfully demonstrated:

* A complete hardware/software co-design for a real-world AI task
* Use of Verilator for Python integration
* Quantifiable speedup through acceleration of 2D convolution

Further improvements could include multichannel support, fully pipelined CNNs, or FPGA prototyping.

---

## Acknowledgments

Portland State University - ECE 410/510 Faculty and TA Team.

Open-source Tools Used:

* Verilator
* pybind11
* OpenLane
* Python + NumPy
* OpenCV

---
