
# VSDBabySoC – Reset Behaviour Analysis

## 1. Hand-Drawn Block Diagram / Pictorial Explanation

The following hand-drawn diagram illustrates the VSDBabySoC reset testing setup and the signals observed during simulation.

**Hand-drawn diagram:**

<img width="482" height="682" alt="Hand-drawn block diagram" src="https://github.com/user-attachments/assets/7b696609-28b6-4eca-9eb8-7ebe4e85ecb6" />

## 2. Hand-Drawn Solution – Predictions, Calculations and Step 4 Answers

Before performing the reset experiments, the expected behaviour of the VSDBabySoC was analysed manually.

The hand-written work covers the following:

1. **Three-Cycle Reset Prediction:** Expected behaviour of `RV_TO_DAC` and `OUT` when reset is asserted for three clock cycles during normal operation.

2. **Half-Cycle Reset Prediction:** Expected behaviour when a short reset pulse is applied between two clock edges.

3. **Reset Pulse Duration Calculations:** Manual calculation of the reset pulse duration based on the clock period and the applied delay values.

4. **Step 4 – Reset Behaviour Analysis:**
   - Identification of RVMYTH reset as synchronous or asynchronous using the generated Verilog code.
   - Analysis of the minimum reset pulse width required for reliable operation.
   - Explanation of why a short reset pulse can be dangerous in real hardware.

**Handwritten Predictions, Calculations and Analysis:**

<img width="912" height="1279" alt="Handwritten solution" src="https://github.com/user-attachments/assets/22f2d5fa-ec8e-4662-b495-54cf6eab4849" />

## 3. All Code Uploaded

The following files are included for the implementation and verification.

| File | Description |
|---|---|
| `testbench_3cycle.v` | Three-cycle reset testbench |
| `testbench_halfcycle.v` | Half-cycle reset testbench |
| `testbench.v` | Original testbench |
| `rvmyth.tlv` | RVMYTH source file |
| Other existing `.v` files | VSDBabySoC design files |

The original RTL design was retained. Separate testbenches were created to investigate reset behaviour.

## 4. Simulation Snapshots – Inputs and Outputs

### A. Inputs – Commands and Testbench Stimulus

**Original simulation and initial reset stimulus:**

```verilog
initial begin
    reset = 0;
    VREFL = 0.0;
    VREFH = 3.3;
    {REF, ENb_VCO} = 0;
    VCO_IN = 1'b0;

    #20 reset = 1;
    #100 reset = 0;
end
```

**Three-cycle reset stimulus:**

```verilog
#39880 reset = 1;
#75    reset = 0;
```

Reset pulse duration = 75 ns (3 clock cycles).

**Half-cycle reset stimulus:**

```verilog
#39880 reset = 1;
#12.5  reset = 0;
```

Reset pulse duration = 12.5 ns (half clock cycle).

**Half-cycle testbench timing variant:**

```verilog
#39885 reset = 1;
#12.5  reset = 0;
```

### B. Outputs – GTKWave Waveforms and Logs

**1. Original Simulation – Reference Waveform**

<img width="1920" height="1080" alt="Original simulation waveform" src="https://github.com/user-attachments/assets/bfcd5447-2181-447f-89fa-83c4f4689575" />

**2. Three-Cycle Reset – GTKWave Waveform**

<img width="1920" height="1080" alt="Three-cycle reset waveform" src="https://github.com/user-attachments/assets/8c1cfde8-fcb0-4291-be04-7a2c6f8629c2" />

**3. Half-Cycle Reset – GTKWave Waveform**

<img width="1920" height="1080" alt="Half-cycle reset waveform" src="https://github.com/user-attachments/assets/d00b61b2-b9bb-4ad5-a803-86c38ca3362b" />

### C. Waveform Analysis – Observed Behaviour

The following observations were made from the GTKWave simulation results:

- **Original Simulation:** RV_TO_DAC changes during normal execution, with corresponding changes observed at OUT.
- **Three-Cycle Reset:** After reset is asserted during operation, RV_TO_DAC holds `101` and later changes to `1B3`. It does not become zero as predicted.
- **Half-Cycle Reset:** The short reset pulse produces no immediate change in the observed output. RV_TO_DAC remains at `101`.
- **Comparison:** The waveforms demonstrate the importance of reset pulse duration and alignment with the active clock edge.

### D. Simulation Logs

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

## 5. Conclusion – Prediction vs Simulation

### Prediction vs Actual Simulation

| Experiment | Prediction | Actual Simulation |
|---|---|---|
| Three-cycle reset | RV_TO_DAC becomes zero | Held `101` and later changed to `1B3` |
| Half-cycle reset | Expected some effect on output | RV_TO_DAC remained at `101` |

### Why Did the Results Differ?

**Three-Cycle Reset:**

I predicted that RV_TO_DAC would become zero when reset was asserted for three clock cycles. However, the simulation showed that it held its previous value (`101`) and later changed to `1B3`.

This indicates that the output does not necessarily clear immediately when reset is asserted. The internal reset stages and output update logic also affect the observed behaviour.

**Half-Cycle Reset:**

I predicted that the short reset pulse would affect the output. However, RV_TO_DAC remained at `101`.

The 12.5 ns reset pulse did not overlap a rising clock edge. Therefore, the synchronous reset logic did not sample the pulse, resulting in no immediate reset-related change in the observed output.

### Final Observation

The generated Verilog code confirms that the reset signal is passed through clock-triggered stages using `posedge clk`. This indicates that the internal reset propagation in RVMYTH is synchronous.

During the three-cycle reset experiment, reset was HIGH for 75 ns (three clock cycles). However, RV_TO_DAC did not become zero as predicted. It held its previous value (`101`) and later changed to `1B3`.

During the half-cycle reset experiment, reset was HIGH for 12.5 ns. This pulse did not overlap a rising clock edge, so the synchronous reset logic did not sample it. As a result, RV_TO_DAC remained at `101`.

The difference between prediction and simulation demonstrates that reset behaviour depends not only on pulse duration but also on its alignment with the active clock edge and the internal reset implementation.

The exact minimum working reset pulse width was not determined in these experiments. Further testing with different pulse widths and clock-edge alignment is required to establish it.

This experiment helped me understand synchronous reset behaviour, clock-edge dependency, and the importance of proper reset timing for reliable digital system operation.
