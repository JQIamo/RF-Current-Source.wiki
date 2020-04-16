![circuit diagram:](https://github.com/JQIamo/RF-Current-Source/blob/master/Documentation/schematic.png)

### Explanation

The figure above shows the circuit diagram for the RF voltage-controlled current source (VCCS).
R<sub>in</sub> and C<sub>in</sub> set the low-frequency corner and impedance match to an external RF source, such as a DDS.
C<sub>in</sub> can be omitted if the RF source can tolerate a DC bias and your application requires DC currents.
The antenna is represented by L<sub>c</sub>, R<sub>p</sub>, and C<sub>p</sub>.
The RF VCCS will work with a variety of antenna designs provided that the antenna is an inductive or resistive load at low frequency.
U<sub>1</sub> servos the voltage across R<sub>s</sub> (and therefore the current through L<sub>c</sub>).
The DC transconductance is (1+R<sub>f</sub>/R<sub>g</sub>)/R<sub>s</sub>, which should be set to match the dynamic range of the RF source to the desired antenna current range.
The gain compensation inductor L<sub>g</sub> flattens the peak in the response caused by the RLC circuit formed by L<sub>c</sub> and the output impedance of the current-feedback amplifier.
L<sub>g</sub> needs to be tuned empirically for each antenna to achieve the best performance.
We have found that a good initial guess is L<sub>g</sub> = 2*R<sub>g</sub>/&omega;<sub>n</sub> (see [[Initial Setup|Initial Setup]]).   