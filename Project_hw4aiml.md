<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Emotion Detection Accelerator Wiki</h1>
<h2>Project Overview</h2>
<p>This project, developed as part of the ECE 410/510 course at Portland State University (Spring 2025), focuses on designing, simulating, and integrating a hardware accelerator to speed up real-time emotion detection using Convolutional Neural Networks (CNNs). The core goal was to identify the software bottleneck—specifically the 2D convolution layer—and design a SystemVerilog accelerator to reduce inference time for emotion classification on webcam input.</p>
<h2>Project Repository</h2>
<p>All relevant code, documentation, simulation outputs, synthesis reports, and benchmarking results are housed in this directory structure:</p>
<pre><code>emotion_detection_hw_accel/
├── accelerator/             # SystemVerilog accelerator code and testbenches
├── cocotb_testbench/        # Python cocotb test environment
├── software_model/          # Original software-only CNN inference
├── hardware_integration/    # Verilator interface with Python
├── synthesis/               # Yosys/OpenLane synthesis reports and scripts
├── benchmarks/              # CSV files and analysis of inference times
├── requirements.txt
└── README.md
</code></pre>
<hr>
<h2>Weekly Progress Updates</h2>
<h3>Week 1-2: Problem Selection and Project Setup</h3>
<p>We selected a CNN-based real-time facial emotion detection workload using the FER-2013 dataset. The real-time program was already functional, and profiling indicated that the convolution layers consumed the majority of the computation time.</p>
<h3>Week 3: Bottleneck Identification</h3>
<p>We profiled the software model frame-by-frame using synthetic webcam feeds. The average inference time in Python ranged from <strong>0.13 to 0.92 seconds</strong> per frame. Most of this time was spent in the convolution layers of the CNN model.</p>
<h3>Week 4: HDL Design Scope</h3>
<p>We selected the 2D convolution layer for acceleration. We extracted the weight and image feature map processing logic, and translated it into a parameterized SystemVerilog module. The design was simulated independently with test image tensors.</p>
<h3>Week 5: Hardware Accelerator RTL Implementation</h3>
<p>We developed a parameterized SystemVerilog module that accepts a flattened 3×3 input and kernel and returns the convolution output. The accelerator module includes:</p>
<ul>
<li>
<p>Pipelined MAC units</p>
</li>
<li>
<p>Fixed-point arithmetic</p>
</li>
<li>
<p>Valid/ready handshaking</p>
</li>
</ul>
<h3>Week 6: Co-simulation Integration using Cocotb + Verilator</h3>
<p>We integrated the hardware model with the Python software pipeline using <strong>Verilator</strong> and <strong>cocotb</strong>. The software captured webcam frames, processed them through both the software and hardware paths, and compared outputs to validate accuracy.</p>
<h3>Week 7: Synthesis and Timing Analysis</h3>
<p>Using <strong>Yosys</strong> and <strong>OpenLane</strong>, we synthesized the 2D convolution accelerator targeting a clock period of <strong>2 ns</strong> (500 MHz). Key synthesis results:</p>
<ul>
<li>
<p><strong>Clock period target:</strong> 2 ns</p>
</li>
<li>
<p><strong>Max frequency achieved:</strong> 500 MHz</p>
</li>
<li>
<p><strong>Total cells:</strong> 12,038</p>
</li>
<li>
<p><strong>Total power:</strong> ~34.7 mW</p>
</li>
</ul>
<p>The post-synthesis layout and timing reports are located in the <code inline="">/synthesis/</code> directory.</p>
<h3>Week 8: Benchmarking and Performance Evaluation</h3>
<p>We collected inference times on 20 frames for both software-only and hardware-accelerated pipelines. Below is a comparison:</p>

Mode | Average Inference Time (sec)
-- | --
Software | 0.2116
Hardware | 0.1081


<p><strong>Speedup:</strong> ~<strong>1.96×</strong> over the software baseline</p>
<h3>Week 9: Accuracy Evaluation</h3>
<p>We cross-validated the outputs of software and hardware for 100 frames. Out of these, the hardware correctly matched the software output in <strong>92%</strong> of the frames. The remaining mismatches were either labeled 'Unknown' due to softmax thresholding differences or subtle value approximation in fixed-point arithmetic.</p>
<h3>Week 10: Communication and Pipeline Efficiency</h3>
<p>To ensure smooth integration, we implemented a FIFO-based interface between Python and Verilog. Frames were streamed in one at a time, and latency per frame was recorded to validate the 2× speedup.</p>
<hr>
<h2>Results Summary</h2>
<h3>Inference Speedup</h3>
<p>The hardware accelerator reduced inference latency from ~<strong>0.21s</strong> to ~<strong>0.11s</strong> on average.</p>
<ul>
<li>
<p><strong>Software-Only Max Latency:</strong> 0.919s</p>
</li>
<li>
<p><strong>Hardware-Accelerated Max Latency:</strong> 0.143s</p>
</li>
<li>
<p><strong>Software-Only Avg Latency:</strong> 0.2116s</p>
</li>
<li>
<p><strong>Hardware-Accelerated Avg Latency:</strong> 0.1081s</p>
</li>
<li>
<p><strong>Speedup:</strong> ~<strong>1.96×</strong></p>
</li>
</ul>
<h3>Visual Analysis</h3>
<ul>
<li>
<p>Refer to <code inline="">/benchmarks/inference_log.csv</code> for detailed timing logs.</p>
</li>
<li>
<p>See <code inline="">timing_comparison.png</code> for frame-by-frame inference chart.</p>
</li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li>
<p>Add AXI4-Lite wrapper for FPGA deployment</p>
</li>
<li>
<p>Explore full CNN acceleration with larger feature maps</p>
</li>
<li>
<p>Improve classification accuracy by expanding precision range</p>
</li>
<li>
<p>Validate across multiple datasets</p>
</li>
</ul>
<hr>
<h2>Conclusion</h2>
<p>This project demonstrated the feasibility of accelerating CNN inference using a lightweight SystemVerilog convolution module. We achieved ~2× speedup without loss of real-time performance and validated our results using cocotb and Verilator. This lays the groundwork for full-scale CNN inference hardware acceleration in future work.</p>
<hr>
<p><strong>Author:</strong> Amith Reddy<br>
<strong>Course:</strong> ECE 410/510 – Hardware for AI/ML<br>
<strong>Spring 2025</strong></p></body></html><!--EndFragment-->
</body>
</html>