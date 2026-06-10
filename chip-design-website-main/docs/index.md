![Chip Design with Laxmidhar: Learn VLSI Design & Hardware Verification](assets/images/hero-banner.png)

## About Your Instructor { id="about" }

<div class="instructor-grid">
  
  <div class="instructor-cell-1">
    <img src="assets/images/laxmidhar.png" alt="Laxmidhar" class="instructor-photo">
    
    <a href="https://github.com/Blaxmidhar" class="md-button md-button--primary instructor-button" target="_blank" rel="noopener noreferrer">
      Visit My GitHub
    </a>
    <a href="https://www.linkedin.com/in/Laxmidhar Barik" class="md-button instructor-button" target="_blank" rel="noopener noreferrer">
      LinkedIn Profile
    </a>
  </div>
  
  <div class="instructor-cell-2">
    <h3>Hello! I'm Laxmidhar Barik.</h3>
    <p>I am a VLSI Design and Embedded Systems engineer with a specialization in <strong>Digital Design, Hardware Verification, and Analog IC Design</strong>. I hold an M.Tech in VLSI Design & Embedded Systems from <strong>NIT Raipur</strong> (CGPA: 9.30) and a B.Tech in Electrical & Electronics from BPUT, Odisha (CGPA: 9.04).</p>
    
    <p>My work spans <strong>RTL design in Verilog/SystemVerilog</strong>, class-based and UVM testbench development, analog circuit design using Cadence Virtuoso and LTspice, and open-source EDA tools including Yosys, OpenSTA, and Magic Layout Editor. I have also co-authored research publications on MOSHEMT-based biosensors and pH sensors presented at IEEE conferences.</p>
    
    <p>I have served as a <strong>Teaching Assistant</strong> for Hardware Design using Verilog (HDV) and C++ Programming at NIT Raipur, and I am passionate about making VLSI concepts accessible to students and early-career engineers through clear, practical explanations.</p>
  </div>
</div>

---

!!! success "What You'll Find Here"
    
    This site organizes learning resources on VLSI design, digital verification, and analog circuits — drawn from hands-on academic and research experience at NIT Raipur.
    
    * **RTL Design:** Practical Verilog and SystemVerilog design examples with simulation walkthroughs.
    * **Hardware Verification:** Class-based and UVM testbench development, from flip-flops to complex modules.
    * **Analog IC Design:** PLL, OTA, and MOSHEMT sensor design using Cadence Virtuoso and LTspice.
    * **Open-Source EDA:** Guides on Yosys, OpenSTA, Magic Layout Editor, Ngspice, and more.
    * **Research Insights:** Sensor design, biosensors, and MOSHEMT device analysis from published IEEE work.
    * **Interview Prep:** Core concepts in digital design, verification, and STA explained clearly.

---

## The VLSI Design Roadmap: From RTL to Silicon

My curriculum is focused on **VLSI Design and Hardware Verification**, covering both the digital front-end and analog/mixed-signal domains. I believe in teaching with real design examples and working code.

The design journey covered here starts with **Digital Design fundamentals** (combinational and sequential logic), moves through **RTL coding in Verilog and SystemVerilog**, then into **Hardware Verification** using class-based testbenches and UVM. On the analog side, we cover **CMOS circuits**, amplifier design, and PLL implementation using industry tools like Cadence Virtuoso and LTspice.

Open-source EDA tools — including Yosys, OpenSTA, Magic, and Ngspice — are also covered to help students get hands-on experience without expensive tool licenses.

---
### Who This Is For

This roadmap is designed for three groups:

*   **University Students (Bachelor's & Master's):** Bridge the gap between classroom theory and the practical skills needed for VLSI job interviews — covering RTL design, testbench writing, and tool flows.
*   **Early-Career Engineers:** Sharpen your understanding of verification methodologies, timing analysis, and analog design so you can move from following instructions to making confident design decisions.
*   **Researchers & Hobbyists:** Explore open-source EDA flows and analog circuit simulation using Cadence Virtuoso, LTspice, and TCAD tools — without needing expensive commercial licenses.

---

## Track 1: Digital Design & RTL Coding

This track covers the fundamentals of digital logic design and RTL implementation using Verilog HDL. Topics include combinational logic, sequential circuits, FSMs, and complete module designs simulated using Xilinx ISE, Vivado, and EDA Playground.

Projects in this track include a Vending Machine (FSM), FIFO/LIFO design, sequence detectors (Moore & Mealy), and a Positive Edge Detector — all implemented and simulated in Verilog.

**Key topics and projects:**

* [Vending Machine Design using FSM (Verilog + Xilinx ISE)]{: target="_blank" rel="noopener noreferrer" }

* [FIFO and LIFO RTL Design (Synchronous, Verilog)]{: target="_blank" rel="noopener noreferrer" }

* [Sequence Detector — Moore and Mealy FSM (Verilog)]{: target="_blank" rel="noopener noreferrer" }

* [Positive Edge Detector Circuit (Verilog)]{: target="_blank" rel="noopener noreferrer" }


---

## Track 2: Hardware Verification (SystemVerilog & UVM)

This track covers functional verification using SystemVerilog class-based testbenches and UVM methodology. Each project uses a layered architecture — generator, driver, monitor, and scoreboard — with randomized stimulus and self-checking validation.

**SystemVerilog Testbench Projects:**

* [D Flip-Flop Testbench — class-based, randomized, self-checking scoreboard]{: target="_blank" rel="noopener noreferrer" }

* [T Flip-Flop Testbench — interface-based DUT, scoreboard-driven validation]{: target="_blank" rel="noopener noreferrer" }

* [Full Adder Testbench — transaction-level inputs, all binary combinations checked]{: target="_blank" rel="noopener noreferrer" }

* [8:1 Multiplexer Testbench — stimulus-driven with assertions and waveform analysis]{: target="_blank" rel="noopener noreferrer" }

* [1:8 Demultiplexer Testbench — randomized inputs, dynamic assertion checks]{: target="_blank" rel="noopener noreferrer" }

* [4:2 Priority Encoder Testbench — functional verification of highest-priority input encoding]{: target="_blank" rel="noopener noreferrer" }

* [4:16 Decoder Testbench — one-hot output verification with structured testbench]{: target="_blank" rel="noopener noreferrer" }

**UVM Concepts & Practical Work:**

UVM testbench architecture including test, env, agent, driver, monitor, sequencer, sequence, and scoreboard. Covers `uvm_config_db`, TLM ports, factory registration, and UVM phasing. Currently implementing a UVM-based testbench for a simple adder with custom transactions and scoreboard checking.

---

### Track 3: Analog IC Design & Simulation

This track covers analog circuit design using Cadence Virtuoso and LTspice, focusing on real implementation and simulation of key building blocks.

**Projects:**

* **PLL (Phase-Locked Loop)** — Full PLL design including Phase Detector, Charge Pump, VCO, and Loop Filter, implemented in both LTspice and Cadence Virtuoso.

* **Operational Transconductance Amplifier (OTA)** — Miller OTA design with AC analysis; simulation of input offset voltage, ICMR, output swing, open-loop gain, BW, GBW, phase margin, and gain margin.

**Open-Source EDA Tools:**

* Synthesis and STA: Yosys, OpenSTA, Opentimer
* Layout: Magic Layout Editor
* SPICE simulation: Ngspice, LTspice, HSPICE
* Device simulation: Silvaco TCAD

---

### Track 4: Research & Publications

Academic contributions in the area of MOSHEMT-based sensors for biomedical and chemical sensing applications.

* **Laxmidhar Barik, S. Samal, A. Kumar** — "Analysis and Optimisation of Sensitivity of AlN/β-Ga₂O₃ based MOSHEMT pH Sensor," *journal of biochemistry* (Communicated).

* **S. Samal, Laxmidhar Barik, A. Kumar, G. P. Mishra** — "GaN Heterostructure-Based MOSHEMT with an Embedded Cavity for Neutral Biomolecule Detection," *2025 Devices for Integrated Circuit (DevIC), IEEE*, Apr. 2025, pp. 380–384. [doi: 10.1109/DevIC63749.2025](https://doi.org/10.1109/DevIC63749.2025){: target="_blank" rel="noopener noreferrer" }

* **Yogendra Kumar, Laxmidhar Barik, S. Samal, A. Kumar** — "Sensitivity Analysis of pH Sensor using AlGaN/GaN MOS-HEMT Device for SiO₂, Al₂O₃, HfO₂," *2025 2nd International Conference on Electronics and Computer Engineering, EDAS Malaysia* (Accepted).



---

<style>
  .instructor-grid {
    display: grid;
    grid-template-columns: 1fr; /* This is the mobile-first style: 1 column */
    gap: 25px;
    margin-top: 20px;
  }

  /* When the screen is wider than 768px (desktop), switch to 2 columns */
  @media screen and (min-width: 769px) {
    .instructor-grid {
      /* 200px for first col, 1fr (flexible) for second */
      grid-template-columns: 200px 1fr; 
      align-items: flex-start; /* Aligns text to the top */
    }
  }

  /* --- SHARED STYLES (for all screen sizes) --- */
  .instructor-photo {
    width: 100%; /* Will be 100% of its container */
    max-width: 200px; /* The photo will never get bigger than 200px */
    display: block;
    margin-left: auto;
    margin-right: auto;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  }
  
  /* On desktop, make the photo align left */
  @media screen and (min-width: 769px) {
      .instructor-photo {
        margin-left: 0;
      }
  }

  .instructor-button {
    display: block;
    width: 100%;
    margin: 10px 0 0 0;
    box-sizing: border-box;
  }
</style>
