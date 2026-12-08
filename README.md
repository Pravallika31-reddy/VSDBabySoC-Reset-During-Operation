
# VSDBabySoC – Reset During Operation

## 1. Introduction

This project focuses on analyzing the reset behavior of VSDBabySoC during normal operation.

The objective is to apply reset at different time intervals and observe how the RVMYTH processor responds.

Two experiments were performed:
1. Three Clock Cycle Reset
2. Half Clock Cycle Reset

## 2. Task Description

The objective of this task is to analyse the reset behaviour of the VSDBabySoC during normal operation. The reset signal is applied while the system is running, and its effect is observed on the REF, CLK, reset, RV_TO_DAC[9:0], and OUT signals using Icarus Verilog simulation and GTKWave.

The task involves applying reset for three clock cycles and for a half-clock-cycle duration, comparing the waveform responses, understanding synchronous and asynchronous reset behaviour, and investigating the minimum reset pulse width required for reliable operation.

## 3. Types of Reset

### Synchronous Reset

A synchronous reset is activated only at the active clock edge. The reset operation depends on the clock signal.

### Asynchronous Reset

An asynchronous reset is activated independently of the clock. It does not wait for the next clock edge.


## 4. Handwritten Block Diagram and Pictorial Explanation

<img width="482" height="682" alt="Hand-drawn block diagram" src="https://github.com/user-attachments/assets/7b696609-28b6-4eca-9eb8-7ebe4e85ecb6" />

- Understand the interaction between the PLL, RISC-V CPU, and DAC.
- Study how the clock and reset signals are supplied to the processor.
- Trace instruction execution inside the RISC-V processor.
- Understand how processor output data reaches the DAC through `RV_TO_DAC[9:0]`.
- Observe how the DAC converts digital data into an analog output.
- Understand the overall data flow between the SoC blocks.

## 5. Tools Used

- Ubuntu / WSL2
- Icarus Verilog
- GTKWave
- SandPiper SaaS
- Git
- GitHub

## 6. Verilog Source Code Analysis

The following source files were analyzed:

- rvmyth.tlv
- rvmyth.v
- rvmyth_gen.v
- testbench.v
- vsdbabysoc.v

Important reset logic identified:

```verilog
assign CPU_reset_a0 = reset;
```

The generated Verilog contains sequential reset stages updated using positive clock edges.

```verilog
always @(posedge clk)
begin
    CPU_reset_a1 <= CPU_reset_a0;
    CPU_reset_a2 <= CPU_reset_a1;
    CPU_reset_a3 <= CPU_reset_a2;
    CPU_reset_a4 <= CPU_reset_a3;
end
```

This demonstrates clock-edge-based reset staging in the generated design.

<img width="1920" height="1080" alt="Original simulation waveform" src="https://github.com/user-attachments/assets/bfcd5447-2181-447f-89fa-83c4f4689575" />

## 7. Experiment 1 – Three Clock Cycle Reset

Clock period = 25 ns

Reset pulse width = 75 ns

Testbench stimulus:

```verilog
#39880 reset = 1;
#75 reset = 0;
```

### Observation

- Reset was applied during normal operation.
- Reset remained HIGH for 75 ns.
- Three positive clock edges occurred during the reset pulse.
- RV_TO_DAC initially showed 101.
- Later, RV_TO_DAC showed 1B3.

### Simulation Waveform

<img width="1920" height="1080" alt="Three-cycle reset waveform" src="https://github.com/user-attachments/assets/8c1cfde8-fcb0-4291-be04-7a2c6f8629c2" />

## 8. Experiment 2 – Half Clock Cycle Reset

Clock period = 25 ns

Reset pulse width = 12.5 ns

Testbench stimulus:

```verilog
#39880 reset = 1;
#12.5 reset = 0;
```

### Observation

- Reset was applied between clock edges.
- Reset remained HIGH for 12.5 ns.
- No positive clock edge occurred while reset was HIGH.
- RV_TO_DAC remained at 101 in the observed interval.

### Simulation Waveform

<img width="1920" height="1080" alt="Half-cycle reset waveform" src="https://github.com/user-attachments/assets/d00b61b2-b9bb-4ad5-a803-86c38ca3362b" />

### 8.1. Simulation Logs

**1. Original Simulation Log**

```text
VCD info: dumpfile pre_synth_sim.vcd opened for output.
src/module/testbench.v:63: $finish called at 84999000 (1ps)
```

**2. Three-Cycle Reset Simulation Log**

```text
VCD info: dumpfile pre_synth_sim.vcd opened for output.
src/module/testbench_3cycle.v:67: $finish called at 84999000 (1ps)
```

**3. Half-Cycle Reset Simulation Log**

```text
VCD info: dumpfile pre_synth_sim.vcd opened for output.
src/module/testbench_halfcycle.v:66: $finish called at 84999000 (1ps)
```

All three simulations reached the `$finish` statement, and their corresponding VCD waveform files were generated for GTKWave analysis.



## 9. Prediction and Calculations

Handwritten predictions, calculations and answers are provided below.

<img width="912" height="1279" alt="Handwritten solution" src="https://github.com/user-attachments/assets/22f2d5fa-ec8e-4662-b495-54cf6eab4849" />

## 10. Prediction vs Simulation

| Experiment | Prediction | Simulation Observation |
|---|---|---|
| Three-cycle reset | Reset should be recognized at clock edges | RV_TO_DAC initially showed 101 and later 1B3 |
| Half-cycle reset | Reset may not be sampled without an active clock edge | RV_TO_DAC remained at 101 in the observed interval |

## 11. Why Prediction and Simulation Are Different

The prediction and simulation results may differ because:

- Reset passes through internal sequential stages.
- Reset propagation takes clock cycles.
- The processor output does not necessarily change immediately.
- Internal processor execution affects the observed output.
- Simulation timing and clock-edge alignment are important.

## 12. Minimum Reset Pulse Width

Clock period = 25 ns.

Three-cycle reset:

75 ns = 3 × 25 ns

Half-cycle reset:

12.5 ns = 25 / 2 ns

These two experiments do not establish the exact minimum working reset pulse width. Additional pulse-width testing is required to determine it.

## 13. Conclusion

In this project, I studied the reset behavior of VSDBabySoC during normal operation.

I performed two experiments using Icarus Verilog and analyzed the waveforms using GTKWave.

The three-cycle reset and half-cycle reset experiments helped me understand clock-edge dependency and internal reset propagation.

I also analyzed the generated Verilog source code to understand the reset implementation.

Finally, I compared the predicted and simulated results and understood the importance of reset timing and pulse width.

### Key Observations

1. In the three-cycle experiment, reset remained HIGH for three positive clock edges. The `RV_TO_DAC` value changed from `101` to `1B3`.
2. In the half-cycle experiment, reset remained HIGH for 12.5 ns without including a positive clock edge. The `RV_TO_DAC` value remained `101` during the observed interval.
3. These experiments demonstrate how reset pulse duration and its timing relative to the clock affect the observed behaviour.
4. The minimum reset pulse width is not determined by these two experiments alone. Further testing is required.


