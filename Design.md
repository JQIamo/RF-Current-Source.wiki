## New Integrated Antennas

A minimal footprint of the RF current source can be found in [RF-VtoI.sch and RF-VtoI.brd](https://github.com/JQIamo/RF-Current-Source/tree/master/RF-antenna). The RF-VtoI eagle files are designed to be imported into another eagle project that contains the PCB antenna design (see [RF_antenna.brd and RF_antenna_B.brd](https://github.com/JQIamo/RF-Current-Source/tree/master/RF-antenna) for examples). The output of the current feedback amplifier just needs to be connected to R<sub>s</sub> via a PCB trace that defines the antenna.

## Note on Components

To get the best performance, L<sub>g</sub> must have a high self-resonant frequency. We have found that chip inductors from Coilcraft yield good performance. The pads on our circuit are for Coilcraft's 1008 chip inductor package.