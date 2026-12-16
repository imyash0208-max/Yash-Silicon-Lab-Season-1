# Yash-Silicon-Lab-Season-1
# Yash Silicon Lab 🔌⚡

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
| **01** | **D Latch vs D Flip-Flop** | Level-sensitive vs edge-triggered, `LDCE` vs `FDRE`, accidental latch inference | [`Episode 1 ( S1 )`](./Episode%201%20(%20S1%20)) | *Coming Soon* |
| **02** | **Mealy vs Moore (101 Detector)** | Overlapping FSMs, output latency (1 clock diff), input glitch pass-through | [`Episode 2 ( S1 )`](./Episode%202%20(%20S1%20)) | *Coming Soon* |
| **03** | **Gray Code & Input Thresholds** | Single-bit transitions, async FIFO pointers, $V_{IL}$ / $V_{IH}$ hysteresis, floating pins | [`Episode 3 ( S1 )`](./Episode%203%20(%20S1%20)) | *Coming Soon* |
| **04** | **Control FSM + Mini Datapath** | Control path vs datapath, 4-bit accumulator overflow, wrap-around vs saturation | `Episode 4 ( S1 )` *(Upcoming)* | *Coming Soon* |
| **05** | **Upcoming Episode** | *Topic to be announced* | `Episode 5 ( S1 )` *(Upcoming)* | *Coming Soon* |

---

## 🛠️ Tools & Hardware Setup

### Software Toolchain
* **Simulation:** [Icarus Verilog (`iverilog`)](http://icarus.com) & [GTKWave](http://sourceforge.net)
* **RTL Synthesis:** Xilinx Vivado
* **Microcontroller IDE:** Arduino IDE (Serial Monitor / Serial Plotter @ `115200 baud`)

### Hardware Bill of Materials (BOM)
* Arduino Uno R3 (ATmega328P) + USB Cable
* Breadboard & Jumper Wires
* `10kΩ` Potentiometer & `0.1µF` Decoupling Capacitor
* Tactile Pushbuttons, LEDs (Red, Yellow, Green), and `220Ω` Resistors

---

## 🚀 How to Run the Verilog Simulations

Make sure `iverilog` and `gtkwave` are installed and added to your system PATH, then run:

```bash
# Example for Episode 1
cd "Episode 1 ( S1 )"
iverilog -o sim.vvp latch_vs_dff.v latch_vs_dff_tb.v
vvp sim.vvp
gtkwave dump.vcd
```


---

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details. Feel free to use, modify, and learn from the code with attribution.

