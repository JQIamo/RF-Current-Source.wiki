## Assembly and Testing

1. Populate all components, replacing L<sub>g</sub> with a short. The circuit layout is tight enough that a solder rework station with the nozzle removed can reflow solder all the components at once.
2. Attach the RF antenna (ignore this step if the antenna is an integrated PCB trace).
3. Get the resonance frequency of the RF current source.
    * Option 1: Measure the small-signal response of the circuit using a spectrum analyzer and a RF function generator. We're interested in the resonance frequency, so the measurement can also be done "by hand" using an oscilloscope.
    * Option 2: Use the Qucs simulations in the [RF_VtoI_prj](https://github.com/JQIamo/RF-Current-Source/tree/master/RF_VtoI_prj) subfolder to estimate the resonance frequency. Update the simulation's circuit diagram with your component values and set L<sub>g</sub> = 0 (optionally, also set C<sub>p</sub> = 0).
    * Option 3: Calculate the natural frequency using populated component values. The transimpedance R<sub>t</sub> will be specified the current-feedback amplifier's datasheet. You can estimate C<sub>t</sub> using the specified bandwidth and recommended R<sub>f</sub> for your gain configuration. See J. Karki, [Voltage feedback vs current feedback op amps](https://www.ti.com/lit/an/slva051/slva051.pdf) for more information on estimating C<sub>t</sub>. The natural frequency is
<p align="center">
  <img align="center" src="https://github.com/JQIamo/RF-Current-Source/blob/master/Documentation/omega_n.png" 
  alt="Equation 1" width="400"/>
</p>

4. Remove the short across L<sub>g</sub> and place L<sub>g</sub> = 2*R<sub>g</sub>/&omega;<sub>n</sub>.
5. Remeasure the response of the circuit and adjust L<sub>g</sub> until you're satisfied.

**Note:** Placing the RF antenna close to a large conductor (such as an electromagnet or vacuum chamber) will change L<sub>c</sub> and therefore the value for L<sub>g</sub> that yields the flattest transadmittance.

## Note on Components

To get the best performance, L<sub>g</sub> must have a high self-resonant frequency. We have found that chip inductors from Coilcraft yield good performance. The pads on our circuit are for Coilcraft's 1008 chip inductor package.