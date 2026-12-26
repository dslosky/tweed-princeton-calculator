# Tweed Princeton 5F2-A • power-stage design notebook

A first-pass sensitivity study for the 290AX / 5Y3GT supply, 6V6GT and 1760C.
Run from the extracted folder with Python 3.9+ and no external packages.

```sh
python3 -m princeton
python3 -m unittest discover -v
```

Edit princeton.json for your baseline or copy it and pass
`python3 -m princeton --config alternate.json --out results/alternate`.
The selected output folder's summary.txt, sweep.csv and reservoir.cir are
regenerated on each run. The example folder contains the first run.
Tests use tests/reference.json so edits to the project inputs are independent.

## Reading the results

Start with summary.txt. The baseline assumes a 35 mA plate, 3 mA screen,
1.5 mA combined preamp, 470 Ω cathode and 32 µF combined C1+C2.
Check how the same hypothetical currents affect B+ and dissipation.
Open sweep.csv in a spreadsheet and compare rows differing by one variable.
Its fixed axes replace four baseline fields for this table only:

- 290AX taps of 275 and 325 V per half
- 1760C primary loads of 5 and 8 kΩ with the matching secondary tap
- 16 and 32 µF reservoir banks
- 30, 35, 40 and 45 mA assumed plate currents, including deliberately excessive cases

The generator keeps screen and preamp currents fixed. It does **not** find
the tube's self-biased operating point. R3 changes the implied grid bias,
not the assumed currents. Add plate and screen characteristic interpolation,
preamp load modeling and a coupled DC solver before predicting bias.
Load-line intercepts extend an ideal resistive AC line through the assumed point.
They do not predict clean power, tone or clipping.

## Model and checks

- The 290AX no-load RMS half-winding voltage scales with line voltage.
  high_peak_v applies the additional line and turns stress factors only to
  the open-circuit ideal peak. Leave line_v nominal when using line_factor.
  This excludes transients. The 450 V input is from the draft schematic.
- The half-cycle reservoir solver uses a one-way linear resistance proxy.
  400 Ω comes from a single 50 V / 125 mA rectifier point, not a fitted
  tube curve. 140 Ω is an assumed effective winding and source resistance
  per conducting path, not factory data. Vary both. Only the reservoir
  has dynamics. C3 and C4 are treated as open circuits at DC. The model
  excludes heater warmup, inrush, real diode curves and magnetic saturation.
  Do not use pulse_proxy_ma to validate the rectifier.
- B+_A is the reservoir mean. R1 feeds screen plus preamp. R2 feeds the
  preamp. Only plate current flows through T2's primary DC resistance.
  Plate and screen voltages are measured against the cathode in the model.
- 40 mA is the 1760C maximum primary DC. 12 W is a project screening budget.
  The 20 µF flag requests a source impedance check. None of these flags
  certifies a design. Check the specific tube limits, filter voltages,
  transformer margins and physical fit independently.

Optional cross-check with ngspice installed: `ngspice -b results/reservoir.cir`.
Compare avg_a and ripple_a with bplus_a_v and ripple_a_pp_v.
This deck repeats the same reservoir approximation with a smaller time step.
It has not been run in the packaging environment. It omits the amplifier itself.

## References

- [Hammond 290AX](https://www.hammfg.com/files/parts/pdf/290AX.pdf) • secondary no-load data and tolerance
- [Hammond 1760C](https://www.hammfg.com/files/parts/pdf/1760C.pdf) • DC resistance, taps and current
- [RCA 5Y3GT](https://frank.pocnet.net/sheets/049/5/5Y3GT.pdf) • page 2 and peak-current curves
- [6V6GT](https://r-type.org/pdfs/6v6gt.pdf) • example operating conditions
- [Fender 5F2-A](https://el34world.com/charts/Schematics/files/fender/Fender_PRINCETON_5F2A.pdf) • circuit reference

For offline analysis only. This is not a construction or energization guide.
Tube amplifiers can retain lethal voltages after disconnection.
# tweed-princeton-calculator
