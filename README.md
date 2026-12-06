
# VSDBabySoC – Reset During Operation

## 1. Project Overview

VSDBabySoC is a RISC-V based System-on-Chip (SoC) design that integrates a processor core with supporting modules such as a PLL and a DAC.

The project provides an integrated environment to understand processor operation, clock generation, digital signal processing and SoC-level integration.

### Main Components

- **RVMYTH:** RISC-V processor core responsible for instruction execution.
- **PLL:** Generates the clock signal required for processor operation.
- **DAC:** Converts the digital processor output into an analog signal.
- **VSDBabySoC:** Integrates the processor and supporting modules.

## 2. Task Description – Reset During Operation

### Objective

The objective of this task is to investigate the reset behaviour of the RVMYTH processor when reset is asserted while the processor is already executing.

The task focuses on analysing the effect of different reset pulse durations and understanding the relationship between the reset signal and the clock.

### Assigned Requirements

1. Apply reset during normal processor operation.
2. Observe the processor response to a three-clock-cycle reset pulse.
3. Apply a short half-clock-cycle reset pulse.
4. Monitor REF, CLK, reset, RV_TO_DAC[9:0] and OUT.
5. Determine whether the processor reset behaviour is synchronous or asynchronous.
6. Investigate the minimum working reset pulse width.

## 3. Existing Design Analysis

Before implementing the task, the existing VSDBabySoC architecture and RTL source files were studied.

The following signals were selected for waveform analysis:

| Signal | Description |
|---|---|
| REF | Reference signal |
| CLK | Processor clock |
| reset | Reset input |
| RV_TO_DAC[9:0] | 10-bit processor output |
| OUT | SoC output signal |

The existing processor and SoC architecture were retained for the reset experiments.

## 4. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Verilog | RTL and testbench development |
| Icarus Verilog | Pre-synthesis simulation |
| GTKWave | Waveform analysis |
| Python | Simulation flow support |
| VSDBabySoC RTL | Existing SoC design |

## 5. Implementation Methodology

The following activities were performed:

1. Inspected the existing VSDBabySoC source files.
2. Studied the reset implementation in RVMYTH.
3. Examined the generated Verilog to understand reset propagation.
4. Created separate testbenches for three-cycle and half-cycle reset experiments.
5. Executed pre-synthesis simulations.
6. Opened the generated VCD waveforms using GTKWave.
7. Analysed clock, reset and processor output behaviour.

## 6. Code Modifications and Testbench Development

The existing VSDBabySoC RTL design was retained without modifying the original processor architecture.

To investigate reset behaviour under different conditions, two separate testbench files were created.

### 6.1 Three-Cycle Reset Testbench

**File:** `src/module/testbench_3cycle.v`

A separate testbench was developed to apply reset during normal processor operation.

The reset stimulus was configured to maintain reset HIGH for 75 ns.

```verilog
#39880 reset = 1;
#75    reset = 0;
```

**Purpose:**
- Assert reset during processor operation.
- Maintain reset for three rising clock edges.
- Observe processor output after reset deassertion.

### 6.2 Half-Cycle Reset Testbench

**File:** `src/module/testbench_halfcycle.v`

Another testbench was created to investigate the effect of a short reset pulse.

The reset stimulus was configured for 12.5 ns.

```verilog
#39880 reset = 1;
#12.5  reset = 0;
```

**Purpose:**
- Apply a short reset pulse.
- Place the pulse between two rising clock edges.
- Observe whether the processor responds to the short pulse.

### 6.3 Existing RTL Analysis

The generated Verilog was inspected to understand reset propagation.

The following reset assignment was identified:

```verilog
assign CPU_reset_a0 = reset;
```

The internal reset stages were also examined.

For example:

```verilog
always @(posedge clk)
    CPU_reset_a1 <= CPU_reset_a0;
```

These clock-triggered stages helped analyse the synchronous reset behaviour.

### Summary of Code Changes

| File | Action |
|---|---|
| `testbench_3cycle.v` | Created |
| `testbench_halfcycle.v` | Created |
| Existing RVMYTH RTL | Inspected, not modified |
| Existing VSDBabySoC RTL | Retained |
| Generated Verilog | Inspected for reset analysis |
| Original SoC architecture | Unchanged |


### Objective

To investigate processor behaviour when reset is asserted during normal operation and maintained for three clock cycles.

### Implementation

A separate testbench was created:

`src/module/testbench_3cycle.v`

The reset pulse was applied as follows:

- Reset assertion: Approximately 40000 ns
- Reset deassertion: Approximately 40075 ns
- Reset duration: 75 ns
- Rising clock edges during reset: 3

### Simulation Waveform

<img width="1920" height="1080" alt="3-cycle" src="https://github.com/user-attachments/assets/8627fe86-4b64-446a-aecd-51d75742fe49" />


### Observations

- Reset was asserted during normal processor operation.
- Reset remained HIGH for three rising clock edges.
- The reset signal was deasserted after 75 ns.
- RV_TO_DAC[9:0] was observed holding `101` during the reset interval.
- After reset deassertion, the observed processor output changed to `1B3`.

## 7. Test Case 2 – Half-Cycle Reset

### Objective

To analyse the processor response when a short reset pulse is applied between two rising clock edges.

### Implementation

A separate testbench was created:

`src/module/testbench_halfcycle.v`

The reset pulse was applied as follows:

- Reset assertion: Approximately 40005 ns
- Reset deassertion: Approximately 40017.5 ns
- Reset duration: 12.5 ns
- Rising clock edges during reset: 0

### Simulation Waveform

<img width="1920" height="1080" alt="half cycle" src="https://github.com/user-attachments/assets/ce6af227-6d25-4228-b3cc-da1da545db58" />


### Observations

- A short reset pulse of 12.5 ns was applied.
- Reset was asserted between two rising clock edges.
- No rising clock edge occurred while reset was HIGH.
- RV_TO_DAC[9:0] remained unchanged during the observed short pulse.
- No reset-triggered output change was observed.

## 8. Overall Simulation Waveform

The complete pre-synthesis simulation waveform was inspected to understand the normal SoC operation and the transitions of the monitored signals.

<img width="1920" height="1080" alt="rest timing" src="https://github.com/user-attachments/assets/66729a17-31f9-428e-9c34-818b8bf1b8f0" />


The waveform includes:

- Reference signal (REF)
- Clock signal (CLK)
- Reset signal
- Processor output (RV_TO_DAC[9:0])
- SoC output (OUT)

## 9. Reset Logic Analysis

The generated Verilog was inspected to understand the reset propagation through the RVMYTH processor.

The following assignment was identified:

```verilog
assign CPU_reset_a0 = reset;
```

The reset signal is passed through clock-triggered stages.

For example:

```verilog
always @(posedge clk)
    CPU_reset_a1 <= CPU_reset_a0;
```

The subsequent reset stages also use positive clock edges.

### Analysis

The internal reset propagation is clock-dependent because the reset stages are updated on positive clock edges.

Based on the generated Verilog examined in this task, the processor's internal reset behaviour is synchronous.

## 10. Synchronous vs Asynchronous Reset

| Synchronous Reset | Asynchronous Reset |
|---|---|
| Responds at an active clock edge | Can respond independently of the clock |
| Requires clock alignment | Does not require a clock edge for assertion |
| Reset sampling depends on clock | Reset assertion is independent of clock |

The generated RVMYTH Verilog shows clock-triggered internal reset stages, supporting synchronous reset behaviour.

## 11. Minimum Reset Pulse Width Analysis

A synchronous reset must be active at an appropriate clock edge to be sampled by the sequential logic.

In the half-cycle experiment, the 12.5 ns reset pulse occurred entirely between two rising clock edges.

Therefore, the expected clock-sampled reset response was not observed.

The exact minimum working reset pulse width was not established by these two experiments.

Further simulation with different pulse widths and clock alignments, along with sequential-cell timing constraints, is required to determine the exact minimum pulse width.

## 12. Final Simulation Results and Observations

| Parameter | Three-Cycle Reset | Half-Cycle Reset |
|---|---|---|
| Reset duration | 75 ns | 12.5 ns |
| Reset asserted | Yes | Yes |
| Rising clock edges during reset | 3 | 0 |
| Reset sampled at rising edge | Yes | No |
| RV_TO_DAC during observed reset interval | 101 | Unchanged |
| Post-reset observation | Changed to 1B3 | No reset-triggered change observed |

### Key Findings

1. The three-cycle reset pulse covered three rising clock edges.
2. The half-cycle reset pulse did not overlap with a rising clock edge.
3. The short pulse did not produce the expected clock-sampled reset response.
4. Clock alignment plays an important role in synchronous reset operation.
5. Generated Verilog analysis helped identify the clock-triggered internal reset stages.

## 13. Handwritten Explanation

A handwritten explanation was prepared to illustrate the reset operation and timing behaviour.

The handwritten diagrams include:

- VSDBabySoC block architecture.
- Clock and reset relationship.
- Three-cycle reset timing diagram.
- Half-cycle reset timing diagram.
- Important waveform observations.

### Hand-Drawn Diagrams

<img width="1030" height="1599" alt="WhatsApp Image 2026-12-05 at 10 30 57 PM" src="https://github.com/user-attachments/assets/d4f0b064-743a-4ed9-83b5-199cf4875786" />


## 14. Conclusion

This task provided practical understanding of reset behaviour in a RISC-V based System-on-Chip.

Two different reset conditions were implemented and simulated: a three-cycle reset pulse and a short half-cycle reset pulse.

The generated Verilog was examined to understand reset propagation, and GTKWave was used to analyse the clock, reset and processor output signals.

The experiments demonstrated the importance of clock alignment in synchronous reset operation and provided practical experience in RTL analysis, testbench development and pre-synthesis verification.

---

## Repository Structure

```text
VSDBabySoC/
│
├── README.md
│
├── images/
│   ├── simulation_overview.png
│   ├── three_cycle_reset_waveform.png
│   ├── halfcycle_reset_waveform.png
│   ├── handwritten_reset_explanation.jpg
│   └── reset_timing_overview.png
│
└── src/
    └── module/
        ├── testbench_3cycle.v
        └── testbench_halfcycle.v
```

**Tools:** Verilog | Icarus Verilog | GTKWave | VSDBabySoC
