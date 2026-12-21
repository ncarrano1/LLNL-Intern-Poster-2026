# Developing an FPGA-Based Arbitrary Waveform Generator Replacement

Poster from my summer 2026 RF engineering internship at Lawrence Livermore
National Laboratory (HiPER Lab). Release number: **LLNL-POST-2023325**.

**Authors:** Nicholas Carrano, John Lancaster, PhD (Mentor), Jacob Morentz, Simon Schoennauer

[**View the poster (PDF)**](LLNL-POST-2023325_FPGA_AWG_Poster.pdf)

## Summary

A compact, low-cost replacement for a commercial arbitrary waveform generator
(AWG), built to drive a Master Oscillator Power Amplifier (MOPA) laser in the
100 MHz to 10 GHz range. Commercial instruments for this bandwidth cost upwards
of $250,000 and do far more than the application needs. This system targets
only the two functions required: pulse train generation and exponential
envelope shaping.

## How it works

- **Single Shot Mode:** an FPGA clock is split, one copy is delayed by a
  programmable delay line (11 ps steps, 6 ns max), and the two are XORed to
  produce a pulse on every clock edge.
- **Pulsed CW Mode:** an external CW source and an FPGA-controlled DAC level
  feed a comparator to generate pulses.
- **Shared RF path:** amplification, DC bias, and a voltage variable attenuator
  driven by an external DAC for the exponential envelope.
- **Software:** Python GUI → embedded C on the Zynq ARM core (UDP) → Verilog
  in the FPGA fabric (AMD Xilinx Zynq 7020 on an Avnet MicroZed).

## Results

- Measured a 20 MHz pulse train with 12% duty cycle from a 10 MHz clock and a
  6 ns delay.
- Simulated the exponential rise envelope (1.5 GS/s, 9-bit DAC).

## Future work

1. Debug the shared RF path hardware to get the pulse train off the board
2. Integrate exponential envelope generation into the system
3. System testing with a MOPA laser

Prepared by LLNL under Contract DE-AC52-07NA27344.
