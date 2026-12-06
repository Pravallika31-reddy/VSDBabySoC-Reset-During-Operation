
# VSDBabySoC – Reset Behaviour Analysis

## 1. Hand-Drawn Block Diagram / Pictorial Explanation

The following hand-drawn diagram illustrates the VSDBabySoC reset testing setup and the signals observed during simulation.

**Hand-drawn diagram:**

<!-- Add photo of your handwritten block diagram here -->

3<img width="747" height="1095" alt="WhatsApp Image 2026-12-06 at 2 17 42 PM" src="https://github.com/user-attachments/assets/dfa48d12-190d-47fc-b8aa-77af7a2c2a6d" />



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

<img width="912" height="1279" alt="WhatsApp Image 2026-12-06 at 7 14 11 PM" src="https://github.com/user-attachments/assets/22f2d5fa-ec8e-4662-b495-54cf6eab4849" />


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

**Simulation commands:**

   initial begin
      reset = 0;
      VREFL = 0.0;
      VREFH = 3.3;
      {REF, ENb_VCO} = 0;
      VCO_IN = 1'b0;

      #20 reset = 1;
      #100 reset = 0;

      #39880 reset = 1;
      #75 reset = 0;
   end

**Three-cycle reset stimulus:**

```verilog
#39880 reset = 1;
#75    reset = 0;
```

**Half-cycle reset stimulus:**

```verilog
#39880 reset = 1;
#12.5  reset = 0;
```
**Simulation commands:**

initial begin
    reset = 0;
    VREFL = 0.0;
    VREFH = 3.3;
    {REF, ENb_VCO} = 0;
    VCO_IN = 1'b0;

    #20 reset = 1;
    #100 reset = 0;

    #39885 reset = 1;
    #12.5 reset = 0;
end


### B. Outputs – GTKWave Waveforms and Logs

**1. Original Simulation – Reference Waveform**

<img width="1920" height="1080" alt="Screenshot 2026-12-04 225137" src="https://github.com/user-attachments/assets/bfcd5447-2181-447f-89fa-83c4f4689575" />



**2. Three-Cycle Reset – GTKWave Waveform**

<img width="1920" height="1080" alt="3-cycle" src="https://github.com/user-attachments/assets/8c1cfde8-fcb0-4291-be04-7a2c6f8629c2" />


**3. Half-Cycle Reset – GTKWave Waveform**

<img width="1920" height="1080" alt="half cycle" src="https://github.com/user-attachments/assets/d00b61b2-b9bb-4ad5-a803-86c38ca3362b" />

### C. Waveform Analysis – Observed Behaviour

The following observations were made from the GTKWave simulation results:

- **Original Simulation:** RV_TO_DAC changes during normal execution, with corresponding changes observed at OUT.
- **Three-Cycle Reset:** After reset is asserted at 40 µs, RV_TO_DAC changes from 101 and later reaches 1B3.
- **Half-Cycle Reset:** The short reset pulse produces no immediate change in the observed output.
- **Comparison:** The waveforms illustrate the effect of reset pulse duration on the observed processor and DAC output behaviour.

---

**4. Simulation Logs**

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

The three-cycle reset was predicted to make RV_TO_DAC zero, but the simulation showed that it held `101` and later changed to `1B3`. The half-cycle reset produced no immediate change in the observed output. These results highlight the importance of reset timing relative to the active clock edge. The experiment helped analyse synchronous reset behaviour and understand why an adequate reset pulse width is important for reliable digital system operation.
