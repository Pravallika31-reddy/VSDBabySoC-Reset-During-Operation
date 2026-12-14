
# VSDBabySoC – Reset During Operation

## 1. Introduction

This project focuses on analyzing the reset behavior of VSDBabySoC during normal operation.

The objective is to apply reset at different time intervals and observe how the RVMYTH processor responds.

The following experiments were performed:

1. Three Clock Cycle Reset
2. Half Clock Cycle Reset
3. Minimum Reset Pulse Width Analysis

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
-  Python (VCD waveform data extraction and analysis)
- Git
- GitHub

## 6. Verilog Source Code Analysis – Reset Identification

The RVMYTH processor implements an active-high synchronous reset.

The generated Verilog file `rvmyth_gen.v` contains the following reset staging logic.

```verilog
assign CPU_reset_a0 = reset;

always @(posedge clk) CPU_reset_a1 <= CPU_reset_a0;
always @(posedge clk) CPU_reset_a2 <= CPU_reset_a1;
always @(posedge clk) CPU_reset_a3 <= CPU_reset_a2;
always @(posedge clk) CPU_reset_a4 <= CPU_reset_a3;
```

### Reset Behavior

- Reset is sampled at the positive edge of the clock.
- The reset signal propagates through multiple pipeline stages.
- The PC multiplexer selects zero when `CPU_reset_a1` is asserted.
- The register file multiplexer initializes each register with its own index when `CPU_reset_a3` is asserted.
- Register x17 initializes to decimal 17 (0x011).
- The `>>5` output delay causes the reset response to appear several clock cycles later at RV_TO_DAC.

### Proof of Synchronous Reset

The reset staging logic uses `always @(posedge clk)` without an asynchronous reset event in its sensitivity list.

The PC and register file multiplexers use the staged reset signals to initialize processor state.

Therefore, the RVMYTH processor uses a **synchronous reset**, which requires an active clock edge to capture the reset signal.

### Clock Period Calculation

The PLL initially operates with a period of 25 ns. During normal operation, its period is updated based on the REF signal.

| Parameter | Calculation | Value |
|---|---|---|
| REF half period | 100 + (83.33/2) | 141.665 ns |
| REF period | 2 × 141.665 | 283.33 ns |
| CLK nominal period | 283.33 / 8 | 35.41625 ns |
| Simulated CLK period | Measured rising-edge interval | 35.416 ns |
| Three clock cycles | 3 × 35.416 | 106.248 ns |
| Half clock cycle | 35.416 / 2 | 17.708 ns |

### Baseline Simulation Waveform

The original pre-synthesis simulation was performed without reasserting reset during normal operation.

This waveform serves as a reference for comparing the three-cycle and half-cycle reset experiments.

![Original simulation waveform](https://github.com/user-attachments/assets/bfcd5447-2181-447f-89fa-83c4f4689575)

### Baseline vs Reset Simulation

At approximately 40.053 µs, the baseline and three-cycle
reset simulations both display 0x1B3.

This value alone does not establish successful reset.

In the three-cycle reset experiment, RV_TO_DAC subsequently
transitions to 0x011, followed by 0x000 and the restarting
ramp. The baseline continues normal execution.

This difference confirms the effect of reset reassertion.

## 7. Experiment 1 – Three Clock Cycle Reset

### Objective

To analyze the processor behavior when reset is reasserted for three clock cycles during normal operation at 40 µs.

### Modified Testbench

File: [testbench_3cycle.v](testbench_3cycle.v)

```verilog
#20 reset = 1;
#100 reset = 0;

#39880 reset = 1;
#106.248 reset = 0;
```

### Reset Timing Parameters

| Parameter | Value |
|---|---|
| Clock period | 35.416 ns |
| Reset assertion | 40.000000 µs |
| Reset deassertion | 40.106248 µs |
| Reset duration | 106.248 ns |
| Rising edges covered | 3 |

### Clock Rising Edges During Reset

| Clock Edge | Time (µs) |
|---|---|
| First | 40.018004 |
| Second | 40.053420 |
| Third | 40.088836 |

### Simulation Waveform

<img width="1898" height="957" alt="threeee cycle 14" src="https://github.com/user-attachments/assets/41333ac0-61b3-4b04-9ea1-4f15edd0bba3" />


### Simulation Observations

The following hexadecimal sequence was observed at RV_TO_DAC[9:0].

`1D1 → 1B3 → 011 → 000 → 001 → 003 → 006 → 00A → 00F`

### Cursor-Based Verification

The following timestamps were extracted from the corrected
three-cycle reset VCD file with a simulation timescale of 1 ps.

| Time (µs) | RV_TO_DAC[9:0] | Observation |
|-----------|----------------|-------------|
| 40.053420 | 0x1B3 | Previous pipeline output |
| 40.195084 | 0x011 | Register x17 initialized to decimal 17 |
| 40.407580 | 0x000 | Output returns to zero |
| 40.620076 | 0x001 | Ramp restarts from zero |
| 40.797156 | 0x003 | Normal execution continues |
| 40.974236 | 0x006 | Ramp progression continues |

The reset was asserted at 40.000000 µs and deasserted at
40.106248 µs.

The first observable register initialization value (0x011)
appeared at 40.195084 µs, approximately 195.084 ns after
reset assertion.

This delayed response is consistent with the reset staging
and the >>5 output delay in the RVMYTH processor.

The sequence 0x011 → 0x000 → 0x001 → 0x003 → 0x006
confirms successful reset and processor recovery.

| RV_TO_DAC | Observation |
|---|---|
| 0x1D1 | Normal processor operation |
| 0x1B3 | Previous pipeline output |
| 0x011 | Register x17 initialized to decimal 17 |
| 0x000 | Output returns to zero |
| 0x001 | Ramp restarts |
| 0x003, 0x006, 0x00A | Normal execution continues |

### Result

The reset pulse covers three rising clock edges and successfully resets the RVMYTH processor.

The reset logic initializes the Program Counter to zero and restores each register to its corresponding index.

Due to the reset pipeline and the `>>5` output delay, the reset response appears several clock cycles after assertion.

The observed transition from `0x011` to `0x000`, followed by the restarting ramp, confirms successful processor reset and recovery.


## 8. Experiment 2 – Half Clock Cycle Reset

### Objective

To verify whether the processor responds to a half-clock-cycle reset pulse applied between two consecutive rising clock edges.

### Modified Testbench

File: [testbench_halfcycle.v](testbench_halfcycle.v)

```verilog
#20 reset = 1;
#100 reset = 0;

#39880.2 reset = 1;
#17.708 reset = 0;
```

### Reset Timing Parameters

| Parameter | Value |
|---|---|
| Clock period | 35.416 ns |
| Reset assertion | 40.000200 µs |
| Reset deassertion | 40.017908 µs |
| Reset duration | 17.708 ns |
| Previous rising edge | 39.982588 µs |
| Next rising edge | 40.018004 µs |
| Rising edges covered | 0 |

### Simulation Waveform

<img width="1920" height="1080" alt="halfff cycle 14" src="https://github.com/user-attachments/assets/38491ff5-1a99-4a4f-a482-00c64810935e" />

### Simulation Observations

The following hexadecimal sequence was observed at RV_TO_DAC[9:0].

`1F0 → 1D1 → 1B3 → 196 → 17A → 15F → 145 → 12C`

- Reset was asserted for half a clock cycle.
- No rising clock edge occurred while reset was HIGH.
- The reset pulse ended 0.096 ns before the next rising edge.
- RV_TO_DAC continued its normal output sequence.
- The register initialization value `0x011` was not observed during the reset response window.
- The processor continued execution without restarting.

### Result

The half-cycle reset pulse was missed because no positive clock edge occurred during its assertion.

Since the RVMYTH processor implements synchronous reset, the reset signal must be HIGH at an active clock edge to initialize the processor state.

This experiment confirms the dependency of reset capture on clock-edge alignment.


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

The reset behavior is predicted based on the operating clock period and the number of rising clock edges occurring during reset assertion.

### 9.1 Three Clock Cycle Reset

- Clock period = 35.416 ns
- Reset duration = 3 × 35.416 = 106.248 ns
- Reset assertion = 40000 ns
- Reset deassertion = 40106.248 ns
- Expected rising edges = 3

**Prediction**

The processor should capture the reset, initialize the Program Counter to zero and restore each register to its corresponding index.

RV_TO_DAC should initially reflect the previous pipeline output, followed by `0x011`, `0x000` and the restarting ramp.

### 9.2 Half Clock Cycle Reset

- Clock period = 35.416 ns
- Reset duration = 35.416 / 2 = 17.708 ns
- Reset assertion = 40000.200 ns
- Reset deassertion = 40017.908 ns
- Next rising edge = 40018.004 ns
- Expected rising edges = 0

**Prediction**

Since the reset pulse ends before the next rising clock edge, the processor should miss the reset and continue normal execution.

### 9.3 Reset Timing Comparison

| Parameter | Three-Cycle Reset | Half-Cycle Reset |
|---|---|---|
| Pulse width | 106.248 ns | 17.708 ns |
| Rising edges | 3 | 0 |
| Expected reset capture | Yes | No |
| Expected PC initialization | Yes | No |
| Expected ramp restart | Yes | No |
| Expected processor behavior | Restart | Continue execution |

<img width="1158" height="1600" alt="WhatsApp Image 2026-12-14 at 10 22 26 PM" src="https://github.com/user-attachments/assets/5b4182af-ca4f-4d0e-a494-60b2364ffe98" />

## 10. Prediction vs Simulation

The predicted reset behavior was compared with the actual GTKWave simulation results.

| Parameter | Three-Cycle Prediction | Three-Cycle Simulation | Half-Cycle Prediction | Half-Cycle Simulation |
|---|---|---|---|---|
| Reset duration | 106.248 ns | 106.248 ns | 17.708 ns | 17.708 ns |
| Rising edges during reset | 3 | 3 | 0 | 0 |
| Reset captured | Yes | Yes | No | No |
| x17 initialization visible | Yes | Yes (0x011) | No | No |
| Output returns to zero | Yes | Yes (0x000) | No | No |
| Ramp restarts | Yes | Yes | No | No |
| Processor behavior | Restart | Restart | Continue | Continue |
| Prediction matched | — | Yes | — | Yes |

### Three-Cycle Reset Output

`1D1 → 1B3 → 011 → 000 → 001 → 003 → 006 → 00A → 00F`

The processor successfully captured the reset and restarted execution after the pipeline delay.

### Half-Cycle Reset Output

`1F0 → 1D1 → 1B3 → 196 → 17A → 15F → 145 → 12C`

The processor continued normal execution because the reset pulse did not overlap any rising clock edge.

### Inference

Both experimental results match the predicted synchronous reset behavior. The simulations demonstrate that reset effectiveness depends on clock-edge alignment and pulse duration.

## 11. Why the Two Experiments Differ

The difference between the two experiments is caused by the number of rising clock edges occurring while reset is HIGH.

### Three-Cycle Reset

- Reset remained HIGH for 106.248 ns.
- Three rising clock edges occurred during reset assertion.
- The reset propagated through the CPU reset pipeline.
- The Program Counter was initialized to zero, and each register was initialized to its corresponding index.
- Register x17 produced `0x011` (decimal 17).
- RV_TO_DAC subsequently returned to `0x000`, and the ramp restarted.

The initial appearance of `0x1B3` was caused by the previous pipeline output. The reset response appeared later due to reset staging and the `>>5` output delay.

### Half-Cycle Reset

- Reset remained HIGH for 17.708 ns.
- Reset was deasserted at 40017.908 ns.
- The next rising clock edge occurred at 40018.004 ns.
- The reset pulse ended 0.096 ns before the rising edge.
- The processor missed the reset and continued normal execution.
- RV_TO_DAC continued from `0x1B3` to `0x196`, `0x17A` and `0x15F` without restarting.

### Key Finding

The minimum pulse-width experiments further demonstrated that the same 10 ns reset pulse produced different results depending on its position relative to the clock.

- At 40.000 µs, the reset was missed.
- At 40.010 µs, the reset was captured successfully.

These observations confirm that the RVMYTH processor uses synchronous reset and requires reset to be sampled HIGH at a rising clock edge.

## 12. Minimum Reset Pulse Width Analysis

### Objective

To determine the minimum effective reset pulse width and analyze how clock-edge alignment affects reset capture.

### Experimental Setup

Four different reset pulse widths were tested at two different assertion times, resulting in eight simulations.

- Clock period = 35.416 ns
- Reset pulse widths = 10 ns, 20 ns, 30 ns and 40 ns
- First assertion time = 40.000 µs
- Second assertion time = 40.010 µs
- Next rising clock edge = 40.018004 µs

The VCD files were analyzed using Python to extract reset timings, rising clock edges, CPU_reset_a1 and RV_TO_DAC values.

### 12.1 Simulation Results

| Assertion Time (µs) | Pulse Width (ns) | Rising Edges | Reset Captured | Processor Restarted |
|---|---:|---:|---|---|
| 40.000 | 10 | 0 | No | No |
| 40.000 | 20 | 1 | Yes | Yes |
| 40.000 | 30 | 1 | Yes | Yes |
| 40.000 | 40 | 1 | Yes | Yes |
| 40.010 | 10 | 1 | Yes | Yes |
| 40.010 | 20 | 1 | Yes | Yes |
| 40.010 | 30 | 1 | Yes | Yes |
| 40.010 | 40 | 1 | Yes | Yes |


[Complete Simulation Results](results.txt)

### 12.2 Output Comparison

**When reset was missed:**

`1B3 → 196 → 17A → 15F → 145 → 12C → 114 → 0FD → 0E7`

**When reset was captured:**

`1B3 → 011 → 000 → 001 → 003 → 006 → 00A → 00F → 015`

### 12.3 Minimum Effective Reset Width

| Parameter | Observed Result |
|---|---|
| Minimum successful tested width | 10 ns |
| Minimum tested width successful at both positions | 20 ns |
| Minimum rising edges required in RTL simulation | 1 |
| Operating clock period | 35.416 ns |

The 10 ns pulse failed when asserted at 40.000 µs but succeeded when asserted at 40.010 µs because it included a rising clock edge.

Therefore, the minimum effective reset width depends on its alignment with the clock. A fixed absolute minimum cannot be established from these eight experiments alone.

For reliable reset capture regardless of clock phase, the pulse should span more than one complete clock period, with additional timing margins for physical implementation.

## 13. Silicon Risks and Metastability

### Why is a reset pulse dangerous when no rising clock edge occurs?

In the half-cycle experiment, reset was deasserted only 0.096 ns (96 ps) before the next rising clock edge.

Although RTL simulation showed normal processor execution, physical hardware may behave differently due to propagation delays and clock skew.

### Potential Risks

- **Missed Reset:** A synchronous reset pulse occurring entirely between rising clock edges may remain undetected.
- **Setup and Hold Violations:** Reset transitions close to an active clock edge may violate the timing requirements of the sampling flip-flop.
- **Metastability:** A timing violation may cause a flip-flop to temporarily enter an unstable state.
- **Partial Reset:** Differences in reset arrival times may cause some flip-flops to capture reset while others miss it, resulting in inconsistent processor states.
- **Recovery and Removal Violations:** For asynchronous reset implementations, releasing reset near a clock edge may violate recovery or removal timing requirements.

### Prevention

- Maintain sufficient reset pulse width.
- Ensure reset satisfies setup and hold timing requirements.
- Synchronize external reset signals with the destination clock.
- Verify reset timing across different operating conditions using Static Timing Analysis (STA).

RTL simulation alone cannot establish whether the 96 ps timing margin is safe on silicon.

## 14. Conclusion

The reset behavior of VSDBabySoC was successfully analyzed through pre-synthesis simulations and generated Verilog source code analysis.

The experiments confirmed that the RVMYTH processor implements an active-high synchronous reset.

### Key Findings

- The operating clock period was verified as 35.416 ns.
- The three-cycle reset (106.248 ns) successfully restarted the processor.
- The observed sequence `0x011 → 0x000 → 0x001` confirmed register initialization and ramp restart.
- The half-cycle reset (17.708 ns) was missed because no rising clock edge occurred during reset assertion.
- The minimum successful tested pulse width was 10 ns when aligned with a rising clock edge.
- All eight pulse-width experiments demonstrated the importance of clock-edge alignment.
- The reset pipeline and output delay explained the delayed response at RV_TO_DAC.

The results establish that successful synchronous reset requires the reset signal to be sampled HIGH at an active clock edge. Reliable silicon implementation additionally requires sufficient timing margins to prevent metastability and inconsistent reset behavior.

