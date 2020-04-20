## Loop Antenna

![Loop Antenna](https://github.com/JQIamo/RF-Current-Source/blob/master/Documentation/Loop_antenna_data.png)

The picture above shows data for and simulations of the RF current source driving a loop antenna (see [RF_antenna.brd and RF_antenna_B.brd](https://github.com/JQIamo/RF-Current-Source/tree/master/RF-antenna)).
The blue and red curves correspond to low-signal and large-signal response, respectively.
The dashed curve is a lumped-element simulation of the RF-Current-Source as depicted in [[Circuit Diagram]] with L<sub>c</sub> and C<sub>p</sub> adjusted to fit the data.

#### Populated components

| Component                 | Value    |
| ------------------------- | -------- |
| R<sub>s</sub><sup>*</sup> | 10 Ohm   |
| R<sub>f</sub>             | 215 Ohm  |
| R<sub>g</sub>             | 23.7 Ohm |
| L<sub>g</sub>             | 220 nH   |

<sup>*</sup> R<sub>s</sub> is effectively 8.33 Ohm due to the parallel impedance of the spectrum analyzer.

## linked-D antennas

![D antennas](https://github.com/JQIamo/RF-Current-Source/blob/master/Documentation/D_antenna_data.png)

The picture above shows data for the "linked-D" antennas (see [RF_antenna.brd and RF_antenna_B.brd](https://github.com/JQIamo/RF-Current-Source/tree/master/RF-antenna)).
The blue and red curves show the small-signal response of the two different antenna layouts on each board.
The two current sources were setup with all the same component values, so the different response of the two antennas is likely caused by slightly different inductance.

#### Populated components

| Component                 | Value    |
| ------------------------- | -------- |
| R<sub>s</sub><sup>*</sup> | 10 Ohm   |
| R<sub>f</sub>             | 422 Ohm  |
| R<sub>g</sub>             | 46.4 Ohm |
| L<sub>g</sub>             | 180 nH   |

<sup>*</sup> R<sub>s</sub> is effectively 8.33 Ohm due to the parallel impedance of the spectrum analyzer.