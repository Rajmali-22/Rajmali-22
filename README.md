<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Raj Mali: FPGA & VLSI, hardware for low-power AI, neuromorphic computing" width="100%">
</picture>

<p align="center">
  <a href="https://rajmali-22.github.io/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-rajmali--22.github.io-0f172a?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/raj-mali"><img src="https://img.shields.io/badge/LinkedIn-raj--mali-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:22.raj.mali@gmail.com"><img src="https://img.shields.io/badge/Email-22.raj.mali%40gmail.com-0891b2?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Based_in-Mumbai,_India-475569?style=flat-square" alt="Mumbai, India">
</p>

I'm a final-year **Electronics & Computer Science** student at **Vidyalankar Institute of Technology, Mumbai** (B.Tech 2023–2027, CGPA 9.44/10). I design digital hardware from the RTL up, mostly on small Xilinx Artix-7 FPGAs, around one question:

> **How little power and silicon does it take to make a useful decision?**

- 🔭 **Building:** binarized neural networks and real-time vision pipelines in hand-written Verilog
- 🧠 **Researching:** brain-inspired (neuromorphic) hardware, spiking neural networks and low-voltage SRAM
- ✅ **How I work:** every design gets a Python golden model, and the hardware has to match it **bit for bit**, in simulation and on the real board
- 🤝 **Looking for:** research collaborations and internships in FPGA, VLSI and AI hardware

---

## 🔬 Featured hardware

<table>
<tr>
<td width="50%" valign="top">

### [Zebra-crossing detection camera](https://github.com/Rajmali-22/fpga-zebra-crossing-camera)

<a href="https://github.com/Rajmali-22/fpga-zebra-crossing-camera"><img src="assets/zebra-vga.png" alt="VGA output of the FPGA camera detecting a zebra crossing" width="100%"></a>

OV7670 camera + a **1-bit CNN** in hand-written Verilog. No CPU, no GPU, no multipliers: weights are single bits, so multiplies become XNOR gates and sums become popcounts.

| | |
|---|---|
| Latency | **34 ms** per frame, every frame |
| Power | **0.29 W** whole design |
| Energy / decision | **~11 mJ**, 27× less than a Jetson Nano detector |
| Verified | **639 / 639** images bit-exact on the board |

</td>
<td width="50%" valign="top">

### [Bit-exact Canny edge detector](https://github.com/Rajmali-22/fpga-canny-bitexact)

<a href="https://github.com/Rajmali-22/fpga-canny-bitexact"><img src="assets/canny-loop.png" alt="Aerial photo of a hairpin road loop with cars, and its FPGA Canny edge map" width="100%"></a>

All five Canny stages in Verilog, including the **iterative hysteresis** step that most FPGA versions skip or approximate. Large images are streamed through in tiles over UART.

| | |
|---|---|
| Accuracy | **0 of 345,600** pixels differ from Python |
| Largest image | **20.3 MP** on the board |
| Size | ~780 LUTs, 29 BRAM, 2 DSP |
| Link | 50 MHz core, 2 Mbaud UART |

</td>
</tr>
</table>

## 🛠️ More projects

| Project | What it does | Stack |
|---|---|---|
| [**Live edge detection on camera video**](https://github.com/Rajmali-22/Canny-edge-live-video-) | Sobel edges on live 640×480 video, threshold adjustable from the board's buttons | Verilog · SDRAM · VGA |
| [**OV7670 camera with SDRAM**](https://github.com/Rajmali-22/ov7670-interfacing-with-artix-7-sdram-) | Camera to VGA at 60 Hz with an SDRAM frame buffer across clock domains | Verilog · I2C · Artix-7 |
| [**Prod_layer**](https://github.com/Rajmali-22/Prod_layer) | One AI layer over every app: shared memory and switching between 11+ LLM providers | Electron · Python |
| [**GhostType**](https://github.com/Rajmali-22/GHOSTYPE) | AI typing assistant with voice input and screenshot analysis, under 200 ms latency | Electron · Python · Mistral |
| [**Rubik's cube solver**](https://github.com/Rajmali-22/rubix_cube_solver) | Webcam reads the cube, Kociemba solves it, an ESP32 turns six stepper motors | FastAPI · OpenCV · Three.js · ESP32 |
| [**Portfolio**](https://github.com/Rajmali-22/Portfolio) | Personal site with research, projects and experience | HTML · CSS · JS |

## 📄 Research

**Voltage Scaling and Stability Trade-offs in 6T versus 12T SRAM Cells**<br>
<sub>H. More\*, S. Sonavane\*, **R. Mali**\*, Prof. A. Masurkar · Vidyalankar Institute of Technology · 180 nm CMOS, Cadence Virtuoso</sub>

The 12T cell removes read disturb completely and keeps working below 0.5 V, with **9× lower dynamic power** and **2.6× better static noise margin** than 6T, at 4.82× the area. That makes it a good fit for ultra-low-power IoT, biomedical chips and neuromorphic memory.

**Ongoing:** hardware-efficient neural network inference, and spiking neural networks on FPGA (stochastic spike generators, floating-gate and sub-threshold MOSFET neuron models).

## 🧰 Toolbox

<p>
  <img src="https://img.shields.io/badge/Verilog-1f2937?style=flat-square" alt="Verilog">
  <img src="https://img.shields.io/badge/VHDL-1f2937?style=flat-square" alt="VHDL">
  <img src="https://img.shields.io/badge/Xilinx_Vivado-1f2937?style=flat-square&logo=amd&logoColor=white" alt="Vivado">
  <img src="https://img.shields.io/badge/Cadence_Virtuoso-1f2937?style=flat-square" alt="Cadence Virtuoso">
  <img src="https://img.shields.io/badge/Intel_Quartus-1f2937?style=flat-square&logo=intel&logoColor=white" alt="Quartus">
  <img src="https://img.shields.io/badge/RISC--V-1f2937?style=flat-square&logo=riscv&logoColor=white" alt="RISC-V">
  <img src="https://img.shields.io/badge/MATLAB-1f2937?style=flat-square" alt="MATLAB">
  <br>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32">
</p>

**In the lab:** PCB design and soldering · oscilloscopes · logic analyzers · I2C / UART / SDRAM / VGA bring-up

## 🏆 Highlights

- 🥇 **1st prize**, DigiGo Hardware Hackathon · 🥉 **3rd prize**, Zero-True International Hackathon
- 🥈 **NPTEL Silver Medal**, Joy of Computing using Python (IIT Madras)
- 💼 **R&D Intern, Prosmart Solutions** (May–Aug 2025): hardware prototypes from discrete logic, a Flutter inventory app, PCB repair
- 🏸 District badminton champion · 🏏 under-13 national-level cricket

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rajmali-22/Rajmali-22/output/snake-dark.svg">
    <img src="https://raw.githubusercontent.com/Rajmali-22/Rajmali-22/output/snake-light.svg" alt="Contribution graph being eaten by a snake" width="100%">
  </picture>
</p>
