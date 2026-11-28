<img src="assets/banner.svg" alt="Raj Mali: FPGA & VLSI, hardware for low-power AI" width="100%">

I'm a final-year Electronics & Computer Science student at **Vidyalankar Institute of Technology, Mumbai** (B.Tech 2023–2027, CGPA 9.44). I build digital hardware from the RTL up, mostly on small Artix-7 FPGAs, and I care about one question: **how little power and silicon does it take to make a useful decision?**

Right now that means binarized neural networks, real-time image pipelines and brain-inspired (neuromorphic) hardware, verified bit-exact against software models on the actual board.

## Featured work

| Project | What it is | Highlights |
|---|---|---|
| **[fpga-zebra-crossing-camera](https://github.com/Rajmali-22/fpga-zebra-crossing-camera)** | Live zebra-crossing detection: OV7670 camera + 1-bit CNN in hand-written Verilog on an Artix-7 | 34 ms per frame at **0.29 W**, ~27× less energy per decision than a Jetson Nano detector, 639/639 test images bit-exact on hardware |
| **[fpga-canny-bitexact](https://github.com/Rajmali-22/fpga-canny-bitexact)** | Full Canny edge detector in Verilog, including iterative hysteresis | **0 of 345,600 pixels** differ from the Python golden model on the board, processes 20 MP images |
| **[ov7670-interfacing-with-artix-7-sdram-](https://github.com/Rajmali-22/ov7670-interfacing-with-artix-7-sdram-)** | Live camera-to-VGA video with an SDRAM frame buffer | 640×480 @ 60 Hz, clock-domain crossing through SDRAM |
| **[Prod_layer](https://github.com/Rajmali-22/Prod_layer)** | Desktop AI layer that works across apps, with shared memory and switching between 11+ LLM providers | Electron + Python, encrypted key storage, real-time streaming |
| **[GHOSTYPE](https://github.com/Rajmali-22/GHOSTYPE)** | AI typing assistant with voice input and screenshot analysis | Multi-process Electron/Python, &lt;200 ms latency, 42 unit tests |

## Research

- **Voltage Scaling and Stability Trade-offs in 6T versus 12T SRAM Cells**: 180 nm CMOS, Cadence Virtuoso. The 12T cell removes read disturb and runs below 0.5 V with **9× lower dynamic power** and 2.6× better SNM, at 4.82× the area.
- **Ongoing**: hardware-efficient neural network inference and spiking neural networks (SNN spike generators on FPGA, floating-gate and sub-threshold MOSFET neuron models).

## Toolbox

**Hardware:** Verilog, VHDL, FPGA design (Xilinx Artix-7), RISC-V, FSMs, testbenches and bit-exact verification, CMOS and SRAM design<br>
**EDA:** Xilinx Vivado, Cadence Virtuoso, Intel Quartus, MATLAB/Simulink, EasyEDA<br>
**Software:** Python, PyTorch, C/C++, JavaScript, Electron, SQL, Flutter<br>
**Lab:** PCB design and soldering, oscilloscopes, logic analyzers

## Also

- R&D Intern at **Prosmart Solutions** (May–Aug 2025): hardware prototypes and a Flutter inventory app
- 1st prize, DigiGo Hardware Hackathon · 3rd prize, Zero-True International Hackathon · NPTEL Silver Medal (IIT Madras)

## Contact

Open to research collaborations and internships in FPGA, VLSI and AI hardware.

[Portfolio](https://rajmali-22.github.io/Portfolio/) · [LinkedIn](https://linkedin.com/in/raj-mali) · [Email](mailto:22.raj.mali@gmail.com)
