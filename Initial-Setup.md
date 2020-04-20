1. Populate all components, replacing L<sub>g</sub> with a short. The circuit layout is tight enough that a solder rework station with the nozzle removed can reflow solder all the components at once.
2. Attach the RF antenna (ignore this step if the antenna is an integrated PCB trace).
3. Get the resonance frequency of the RF current source.
    * Option 1: Measure the small-signal response of the circuit using a spectrum analyzer and a RF function generator. We're interested in the resonance frequency, so the measurement can also be done "by hand" using an oscilloscope.
    * Option 2: Calculate the natural frequency using populated parameters. The natural frequency is
<p align="center">
  <img align="center" src="https://github.com/JQIamo/RF-Current-Source/blob/master/Documentation/omega_n.png" 
  alt="Equation 1" width="400"/>
</p>
The transimpedance R<sub>t</sub> will be specified the current-feedback amplifier's datasheet. You can estimate C<sub>t</sub> using the specified bandwidth and recommended R<sub>f</sub> for your gain configuration [SLVA051](https://www.ti.com/lit/an/slva051/slva051.pdf)