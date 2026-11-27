# Fixed-Point Sine and Cosine on FPGAs

A combinational Verilog datapath that computes sine and cosine for four angle inputs in parallel. I built the MATLAB reference model and test vectors, generated four fixed-point implementations with HDL Coder, and compared their mapped resource use on AMD Artix-7 and Intel Cyclone V FPGAs.

**65.1% fewer Artix-7 LUTs and 32.0% fewer Cyclone V ALMs** for the narrower angle range at the same 6-bit output width. For the narrower range, increasing the output width from 6 to 10 bits made each output quantization step 16× smaller while using the same LUT, ALM, and DSP counts.

![Four fixed-point variants compared on Artix-7 LUTs and Cyclone V ALMs](docs/images/resource-comparison.png)

## Datapath and numeric formats

The MATLAB model evaluates `sin(A)` and `cos(A)` elementwise for four angles in radians. The generated RTL implements each lane with lookup tables and interpolation, followed by fixed-point quantization. The top module, `Main_fixpt`, exposes four angle inputs and eight outputs. It has zero sequential registers in both tool reports.

| Variant | Reference inputs (rad) | Angle encoding | Output encoding | Output step |
| --- | --- | --- | --- | ---: |
| [Narrow · 6-bit](rtl/narrow_6) | 0.2, 0.4, 0.8, 1.0 | Unsigned, 5 fractional bits | Unsigned, 6 fractional bits | 1/64 |
| [Narrow · 10-bit](rtl/narrow_10) | 0.2, 0.4, 0.8, 1.0 | Unsigned, 9 fractional bits | Unsigned, 10 fractional bits | 1/1024 |
| [Wide · 6-bit](rtl/wide_6) | 1, 5, 10, 20 | Unsigned, 5 integer bits | Signed, 5 fractional bits | 1/32 |
| [Wide · 10-bit](rtl/wide_10) | 1, 5, 10, 20 | Unsigned, 5 integer bits | Signed, 9 fractional bits | 1/512 |

To decode a raw value, divide its integer representation by 2 raised to the number of fractional bits. For signed outputs, interpret the raw bits as two’s complement first.

## FPGA implementation results

| Variant | Artix-7 LUTs | Artix-7 DSPs | Cyclone V ALMs | Cyclone V DSP blocks | I/O pins |
| --- | ---: | ---: | ---: | ---: | ---: |
| Narrow · 6-bit | 1,236 | 24 | 990 | 32 | 72 |
| Narrow · 10-bit | 1,236 | 24 | 990 | 32 | 120 |
| Wide · 6-bit | 3,545 | 24 | 1,456 | 48 | 68 |
| Wide · 10-bit | 3,544 | 24 | 1,457 | 48 | 100 |

- **Input range changes the hardware.** The two reference sets led HDL Coder to choose different fixed-point formats. The wider-angle builds also used 16 additional Cyclone V DSP blocks at both widths.
- **More fractional bits cost I/O in these builds.** The 10-bit narrow variant kept the same logic and DSP counts as its 6-bit counterpart while increasing top-level pins from 72 to 120. The 16× figure describes the quantization step. It does not measure worst-case trigonometric error.

The counts come from [placed Vivado utilization reports and Quartus Fitter summaries](results). See the [exported metrics](results/resource-usage.csv) for the part numbers and tool versions. These are EDA implementation results. The verification scope is RTL simulation with the included vectors.

## RTL verification

All four configurations passed the generated self-checking testbenches in ModelSim. Each testbench drives its four encoded angle values and compares the eight resulting outputs against the generated reference values. The captures below show the successful simulation step for each build.

| | 6-bit output | 10-bit output |
| --- | --- | --- |
| **Narrow** | ![6-bit narrow-range ModelSim verification succeeded](docs/images/sim-narrow-6.png) | ![10-bit narrow-range ModelSim verification succeeded](docs/images/sim-narrow-10.png) |
| **Wide** | ![6-bit wide-range ModelSim verification succeeded](docs/images/sim-wide-6.png) | ![10-bit wide-range ModelSim verification succeeded](docs/images/sim-wide-10.png) |

### Run a simulation

From the repository root, run the following with ModelSim or Questa available on your PATH. Substitute `narrow_10`, `wide_6`, or `wide_10` to test another configuration. Compile one configuration at a time because the generated module names are shared.

```sh
cd rtl/narrow_6
vlib work
vlog Main_fixpt.v Main_fixpt_tb.v
vsim -c work.Main_fixpt_tb -do "onbreak {quit -f}; run -all; quit -f"
```

Check for `TEST COMPLETED (PASSED)` before the testbench stops. MATLAB is optional for RTL simulation. To run the reference model, open the [MATLAB sources](matlab) and run `test_narrow` or `test_wide`.

### Repeat the utilization comparison

Create a project for one variant and add its `Main_fixpt.v` as a design source with `Main_fixpt` as the top. Use Vivado 2021.2 with part `xa7a100tcsg324-1I`, then run synthesis and implementation and open the placed utilization report. Use Quartus Prime Lite 24.1 with part `5CGXFC3B6F23C6`, run compilation, and open the Fitter summary. Repeat for each variant using the same tool settings.

## Repository contents

| Path | Contents |
| --- | --- |
| [`matlab/`](matlab) | Floating-point reference model and the two input sets |
| [`rtl/`](rtl) | Four HDL Coder exports with their self-checking Verilog testbenches |
| [`results/`](results) | Resource counts and supporting tool reports |
| [`docs/images/`](docs/images) | Resource comparison and original verification captures cropped to their results |
