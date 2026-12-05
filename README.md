
# TASK 10: RESET DURING OPERATION
### Topic: Clock and Reset | VSDBabySoC

---

## 1. Project Overview

This task investigates the behaviour of the VSDBabySoC processor when reset is asserted again while the system is already running.

The main objective is to understand how the processor responds to different reset pulse widths and how reset propagation depends on the clock.

Two experiments were performed:

1. Re-asserting reset for three clock cycles.
2. Applying a half-clock-cycle reset pulse between two positive clock edges.

The following signals were monitored during simulation:

- REF
- CLK
- reset
- RV_TO_DAC[9:0]
- OUT

## 2. Reference Design and Tools

**Reference Verilog Repository:**  
https://github.com/manili/VSDBabySoC

**Tools Used:**

- Icarus Verilog – RTL simulation
- GTKWave – waveform analysis
- VSDBabySoC – reference SoC design
- TL-Verilog generated Verilog – reset implementation analysis

## 3. Hand-Drawn Block Diagram

The following diagram explains the signal flow and the reset connection in the VSDBabySoC design.

<img width="1080" height="335" alt="WhatsApp Image 2026-12-05 at 10 32 40 PM" src="https://github.com/user-attachments/assets/7df82db8-775a-4270-b70b-58a998f6ef10" />

### Signal Flow

REF → PLL → CLK → RVMYTH → RV_TO_DAC[9:0] → DAC → OUT

The external reset signal is connected to the RVMYTH processor.

## 4. Original Design and Modifications

Initially, the original VSDBabySoC testbench applied reset during the beginning of simulation.

To investigate reset behaviour during normal operation, two separate testbench files were created.

**Original file:**
- `testbench.v`

**Modified testbenches:**
- `testbench_3cycle.v`
- `testbench_halfcycle.v`

The original testbench was preserved. The additional reset stimuli were introduced in separate testbench copies so that the two experiments could be compared independently.

### Why were these changes made?

The first experiment checks the response to a reset pulse lasting three clock cycles.

The second experiment checks whether a short reset pulse can be captured when it occurs entirely between two positive clock edges.

## 5. Step 1 – Baseline Simulation

The original pre-synthesis simulation was executed before modifying the reset stimulus.

### Command

```bash
make pre_synth_sim
```

The generated VCD waveform was opened using GTKWave.

### Signals Observed

- REF
- CLK
- reset
- RV_TO_DAC[9:0]
- OUT

### Baseline Waveform and Observation

| Observation | Waveform |
|---|---|
| At the inspected cursor position of 111.1 ns, reset was HIGH and CLK was running. RV_TO_DAC showed X, while OUT was 0. X represents an unknown simulation value, not logic 0. | ![Baseline waveform](waveforms/baseline_waveform.png) |

The baseline simulation completed at approximately 84.999 µs.

## 6. Step 2 – Experiment 1: Three-Cycle Reset

### Objective

To study the processor response when reset is asserted again during normal operation for three clock cycles.

### Testbench Modification

The following reset stimulus was added to `testbench_3cycle.v`, after the initial reset sequence.

```verilog
#39880 reset = 1;
#75 reset = 0;
```

### Timing Calculations

| Parameter | Value |
|---|---:|
| Reset assertion | 40000 ns |
| Reset deassertion | 40075 ns |
| Clock period | 25 ns |
| Reset pulse width | 75 ns |
| Number of clock cycles | 3 |

Calculation:

Pulse width = 40075 − 40000 = 75 ns

Number of clock cycles = 75 / 25 = 3

### Compilation and Simulation

```bash
mkdir -p output/three_cycle_reset

iverilog -o output/three_cycle_reset/three_cycle_reset.out \
-DPRE_SYNTH_SIM src/module/testbench_3cycle.v \
-I src/include -I src/module -I output/compiled_tlv

cd output/three_cycle_reset
./three_cycle_reset.out
```

### Three-Cycle Reset: Observations and Waveform

| Observations | GTKWave waveform |
|---|---|
| Reset was asserted at 40000 ns and deasserted at 40075 ns. The reset remained HIGH for 75 ns, corresponding to three clock periods. | ![Three-cycle reset waveform](waveforms/three_cycle_reset.png) |
| RV_TO_DAC[9:0] held the value `101` (hex) during the observed reset interval. It did not become 0 or X during that interval. | Refer to waveform |
| The value later changed to `1B3` (hex). OUT was mostly 0 in the inspected view, with a brief small HIGH interval around 45 µs. | Refer to waveform |

### Interpretation

The output did not immediately become zero during the observed reset interval.

This behaviour must be considered along with the processor reset pipeline and datapath timing. A stable output during the reset window alone does not prove that reset was ineffective.

## 7. Step 2 – Experiment 2: Half-Cycle Reset

### Objective

To investigate the behaviour of a short reset pulse applied entirely between two positive clock edges.

### Testbench Modification

The following corrected reset stimulus was used in `testbench_halfcycle.v`.

```verilog
#39885 reset = 1;
#12.5 reset = 0;
```

### Timing Calculations

| Parameter | Value |
|---|---:|
| Reset assertion | 40005 ns |
| Reset deassertion | 40017.5 ns |
| Clock period | 25 ns |
| Reset pulse width | 12.5 ns |
| Pulse duration | Half clock cycle |

Calculation:

Pulse width = 40017.5 − 40005 = 12.5 ns

12.5 / 25 = 0.5 clock cycle

The adjacent positive clock edges were observed at approximately 40000 ns and 40025 ns.

Therefore, no positive CLK edge occurred while reset was HIGH.

### Compilation and Simulation

```bash
mkdir -p output/half_cycle_reset

iverilog -o output/half_cycle_reset/half_cycle_reset.out \
-DPRE_SYNTH_SIM src/module/testbench_halfcycle.v \
-I src/include -I src/module -I output/compiled_tlv

cd output/half_cycle_reset
./half_cycle_reset.out
```

### Half-Cycle Reset: Observations and Waveform

| Observations | GTKWave waveform |
|---|---|
| Reset was asserted at 40005 ns and deasserted at 40017.5 ns. The pulse width was 12.5 ns. | ![Half-cycle reset waveform](waveforms/half_cycle_reset.png) |
| The pulse occurred between the positive clock edges at approximately 40000 ns and 40025 ns. No positive clock edge occurred while reset was HIGH. | Refer to waveform |
| RV_TO_DAC[9:0] held the value `002` (hex) during the observed pulse. It did not become 0 or X during that interval. | Refer to waveform |

### Interpretation

The short reset pulse did not overlap a positive clock edge.

Therefore, the clocked reset pipeline stages did not sample this pulse at a positive clock edge during the HIGH interval.

This conclusion is limited to the observed simulation interval and does not establish the behaviour of every reset-dependent signal.

## 8. Step 4 – Reset Analysis Using Generated Verilog

The generated Verilog was inspected to understand how reset propagates through the RVMYTH processor.

### External Reset Connection

In `output/compiled_tlv/rvmyth.v`:

```verilog
assign CPU_reset_a0 = reset;
```

This shows that the external reset is directly connected to the first reset stage.

### Reset Pipeline

In `output/compiled_tlv/rvmyth_gen.v`:

```verilog
always @(posedge clk) CPU_reset_a1 <= CPU_reset_a0;
always @(posedge clk) CPU_reset_a2 <= CPU_reset_a1;
always @(posedge clk) CPU_reset_a3 <= CPU_reset_a2;
always @(posedge clk) CPU_reset_a4 <= CPU_reset_a3;
```

### Explanation

- `CPU_reset_a0` directly follows the external reset input.
- `CPU_reset_a1` samples `CPU_reset_a0` at the positive clock edge.
- `CPU_reset_a2` receives the previous `CPU_reset_a1` value.
- `CPU_reset_a3` receives the previous `CPU_reset_a2` value.
- `CPU_reset_a4` receives the previous `CPU_reset_a3` value.

### Reset Type – Conclusion

The external reset reaches stage `a0` directly, while propagation through stages `a1` to `a4` is clock-synchronous.

Therefore, the complete reset path should not be described as purely asynchronous or purely synchronous without explaining these two parts.

### RTL Evidence Screenshot

| Evidence | Screenshot |
|---|---|
| Generated Verilog showing the direct reset connection and positive-edge reset pipeline. | ![Generated RTL reset pipeline](waveforms/reset_pipeline_code.png) |

## 9. Minimum Working Reset Pulse Width

The inspected RTL does not specify a numerical minimum working reset pulse width for the complete design.

The Sky130 standard-cell library entry inspected for `sky130_fd_sc_hd__dfxtp_1` contains a `min_pulse_width` timing constraint for its clock pin.

This is a clock pulse-width constraint, not a reset pulse-width specification.

**Conclusion:** A numerical minimum reset pulse width for the complete design has not been established from the inspected RTL and library evidence. It requires checking the actual mapped resettable cells, their reset-pin timing constraints and the relevant timing reports.

## 10. Why Is a Short Reset Pulse Dangerous on Silicon?

A short reset pulse occurring entirely between active clock edges may not be sampled by clocked reset stages.

If reset changes close to an active clock edge, setup and hold timing requirements may be violated, making the sampled state uncertain.

Actual silicon behaviour also depends on the mapped standard cells and their minimum pulse-width requirements.

Behavioural simulation alone cannot establish the physical timing margins of the implemented circuit.

## 11. Handwritten Predictions and Answers

The task requires predictions to be written by hand before simulation.

The handwritten pages should be included here as photographs of the actual paper work.

### Three-Cycle Reset Prediction

![Handwritten three-cycle prediction](handwritten/three_cycle_prediction.jpg)

### Half-Cycle Reset Prediction

![Handwritten half-cycle prediction](handwritten/half_cycle_prediction.jpg)

### Step 4 – Handwritten Answers

![Handwritten answers](handwritten/step4_answers.jpg)

## 12. Source Files and Simulation Evidence

The following files were used or inspected during this task:

| File | Purpose |
|---|---|
| `testbench.v` | Original baseline testbench |
| `testbench_3cycle.v` | Three-cycle reset experiment |
| `testbench_halfcycle.v` | Half-cycle reset experiment |
| `rvmyth.tlv` | RVMYTH TL-Verilog source |
| `rvmyth_gen.v` | Generated reset pipeline logic |
| `rvmyth.v` | Generated RVMYTH Verilog |

Simulation waveforms, relevant terminal outputs and handwritten evidence should be included with the README.

Compiled executable files are not required for documenting the results.

## 13. Final Conclusion

The baseline pre-synthesis simulation was completed, followed by two reset-during-operation experiments. A 75 ns three-cycle reset pulse and a 12.5 ns half-cycle reset pulse were tested. GTKWave showed that RV_TO_DAC retained its observed value during each displayed reset window. Generated Verilog showed a direct external reset connection to stage a0, followed by clocked reset stages a1 to a4. The inspected RTL and library evidence did not establish a numerical minimum reset pulse width for the complete design.

---

**Note:** All image paths must point to actual uploaded photographs or screenshots. Replace or remove any image placeholder that has not yet been captured.
