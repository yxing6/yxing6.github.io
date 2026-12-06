+++
date = '2026-09-13'
draft = false
title = 'RFIC Low Noise Amplifier'
weight = 2
+++

## RFIC Design: Low Noise Amplifier (CMOS 45 nm)

**UBC ELEC 404**

<figure class="fig">
  <img src="/images/projects/lna-schematic.png" alt="Inductor-degenerated common-source cascode LNA schematic in Cadence Virtuoso">
  <figcaption>Inductor-degenerated common-source cascode LNA schematic in Cadence Virtuoso</figcaption>
</figure>

- Using Cadence Virtuoso, designed and simulated a fully integrated, inductor-degenerated Common-Source Cascode LNA at a center frequency of 5.25 GHz.
- Achieved a forward gain (S<sub>21</sub>) of 15.7 dB and a Noise Figure (NF) of 2.12 dB, meeting project specification.
- Implemented an output tap capacitor and added C<sub>gs</sub> at the input to achieve input (S<sub>11</sub>) and output (S<sub>22</sub>) matching of −10.5 dB and −14.5 dB, respectively, across a ±100 MHz bandwidth.
- Characterized performance with a third-order input intercept point (IIP3) of −7.0 dBm using two-tone QPSS simulations.
- Minimized total power consumption to 3.7 mW at a 1.0 V supply, significantly exceeding project efficiency targets while maintaining all performance metrics.

## Simulation Results

<figure class="fig">
  <img src="/images/projects/lna-simulation-results.png" alt="Cadence plots of IIP3, noise figure and S-parameters">
  <figcaption>Cadence simulation results: IIP3 from two-tone QPSS, noise figure, S<sub>11</sub>/S<sub>22</sub> matching, and S<sub>21</sub>/S<sub>12</sub> gain and isolation</figcaption>
</figure>
