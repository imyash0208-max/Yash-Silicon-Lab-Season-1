# Yash-Silicon-Lab-Season-1
# YT Silicon Lab 🔌⚡

**Digital Electronics on Real Hardware** — Turning core ECE digital design concepts into executable experiments using **Verilog (Icarus + GTKWave)**, **Xilinx Vivado**, and an **Arduino Uno R3**.

* 📺 **YouTube Channel:** [Yash Silicon Lab](https://youtube.com) *(update with your exact handle link)*
* 🎬 **Season 1 Playlist:** [Digital Electronics on Real Hardware | Verilog + Arduino](https://youtube.com) *(update with your playlist link)*
* 👨‍💻 **Author:** Yash Tyagi (2nd-Year B.Tech ECE)

---

## 🔬 The Lab Loop (Used in Every Episode)
Every topic in this repository follows a 4-step engineering workflow:
1. **Simulate (`Icarus Verilog` + `GTKWave`):** Write synthesizable RTL and self-checking testbenches to verify cycle-by-cycle waveforms.
2. **Synthesize (`Xilinx Vivado`):** Inspect elaborated vs. synthesized schematics, hardware primitives (`LDCE`, `FDRE`, LUTs), and compiler warnings.
3. **Prove on Desk (`Arduino Uno R3`):** Run real-time physical demonstrations with buttons, LEDs, and Serial Plotter traces.
4. **Break It on Purpose:** Demonstrate real-world hardware failure modes (inferred latches, 1 ns input glitches, floating pins, and accumulator overflow).

---

## 📂 Season 1: Digital Circuits & Systems

| Ep | Topic | Core Concepts | Folder | Video |
|:---:|---|---|---|:---:|
| **01** | **D Latch vs D Flip-Flop** | Level-sensitive vs edge-triggered, `LDCE` vs `FDRE`, accidental latch inference | [`ep01-d-latch-vs-d-flip-flop`](./season-1-digital-electronics/ep01-d-latch-vs-d-flip-flop) | *Coming Soon* |
| **02** | **Mealy vs Moore (101 Detector)** | Overlapping FSMs, output latency (1 clock diff), input glitch pass-through | [`ep02-mealy-vs-moore`](./season-1-digital-electronics/ep02-mealy-vs-moore) | *Coming Soon* |
| **03** | **Shift Registers & SPI** | SIPO & PISO RTL, `74HC595` bit-banging vs hardware SPI, `CPOL`/`CPHA` | [`ep03-shift-registers-spi`](./season-1-digital-electronics/ep03-shift-registers-spi) | *Coming Soon* |
| **04** | **Gray Code & Input Thresholds** | Single-bit transitions, async FIFO pointers, $V_{IL}$ / $V_{IH}$ hysteresis, floating pins | [`ep04-gray-code-thresholds`](./season-1-digital-electronics/ep04-gray-code-thresholds) | *Coming Soon* |
| **05** | **Control FSM + Mini Datapath** | Control path vs datapath, 4-bit accumulator overflow, wrap-around vs saturation | [`ep05-control-fsm-datapath`](./season-1-digital-electronics/ep05-control-fsm-datapath) | *Coming Soon* |

---

## 🛠️ Tools & Hardware Setup

### Software Toolchain
* **Simulation:** [Icarus Verilog (`iverilog`)](http://icarus.com) & [GTKWave](http://sourceforge.net)
* **RTL Synthesis:** Xilinx Vivado
* **Microcontroller IDE:** Arduino IDE (Serial Monitor / Serial Plotter @ `115200 baud`)

### Hardware Bill of Materials (BOM)
* Arduino Uno R3 (ATmega328P) + USB Cable
* Breadboard & Jumper Wires
* `74HC595` 8-Bit Shift Register IC
* `10kΩ` Potentiometer & `0.1µF` Decoupling Capacitor
* Tactile Pushbuttons, LEDs (Red, Green, Orange, Purple), and `220Ω` Resistors

---

## 🚀 How to Run the Verilog Simulations

Make sure `iverilog` and `gtkwave` are installed and added to your system PATH, then run:

```bash
# Example for Episode 1
cd season-1-digital-electronics/ep01-d-latch-vs-d-flip-flop
iverilog -o sim.vvp latch_vs_dff.v latch_vs_dff_tb.v
vvp sim.vvp
gtkwave dump.vcd
```

---

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details. Feel free to use, modify, and learn from the code with attribution.

