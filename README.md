# 1 V 6T SRAM Bitcell | SkyWater 130 nm CMOS

A standalone, single-bit SRAM cell designed in Xschem, laid out in Magic, checked with Netgen, and simulated in ngspice using the SKY130A PDK. Pre-layout and post-layout simulations verified both logic states at 1.0 V. The post-layout simulations used extracted parasitic capacitances.

## Schematic

![Xschem schematic of the six-transistor SRAM bitcell](images/design/Schematicxsch.jpg)

| Device | Count | Width (µm) | Length (µm) |
| --- | ---: | ---: | ---: |
| Pull-up PMOS | 2 | 1.7 | 0.15 |
| Pull-down NMOS | 2 | 1.0 | 0.15 |
| Access NMOS | 2 | 2.0 | 0.15 |

## Physical layout

![Magic layout showing the SRAM cell and its labeled wordline, bitlines, storage nodes, and supply rails](images/design/layout.jpg)

The standalone layout measures **37.14 × 23.68 µm**, with a bounding-box area of **879.475 µm²**. Magic DRC reported **0 violations**. Netgen LVS matched **6 of 6 devices** and **7 of 7 nets**.

## Post-layout results

The transient results use the TT corner at **1.0 V and 27 °C**, with **20 fF external capacitance per bitline**. Read access time is measured at a **50 mV bitline differential** at the bitcell. Both states passed write, hold, and non-destructive read.

| Measurement | Result |
| --- | ---: |
| Read access time, 0 / 1 | 52.386 ps / 52.376 ps |
| Mean read access time | 52.381 ps |
| Write delay, 0 / 1 | 78.327 ps / 232.904 ps |
| Maximum read disturbance | 131.33 mV |
| Standby cell supply current | 36.09 pA |
| Standby cell supply power | 36.09 pW |

### Hold and read static noise margins

![ngspice DC transfer curves used to characterize hold and read static noise margins](images/results/readholdsnm.jpg)

Static noise margins (SNM) were characterized at **1.0 V and 27 °C** across five process corners.

| Process corner | Hold SNM (mV) | Read SNM (mV) |
| --- | ---: | ---: |
| TT | 417.87 | 202.18 |
| FF | 398.73 | 193.36 |
| SS | 433.37 | 201.48 |
| FS | **323.68** | 269.07 |
| SF | 369.37 | **116.72** |

### Static write trip voltage

![ngspice DC bitline sweeps showing the write-1 transition on the left and write-0 transition on the right](images/results/writemargin.jpg)

Both write directions had a bitline trip voltage of **304.476 mV**. The DC sweep measured the bitline voltage when the previously high storage node crossed 0.5 V.

### Characterization scope

The reported results cover nominal transient operation and five-corner DC stability. Minimum operating voltage, data-retention voltage, read/write energy, full PVT characterization, and full interconnect RC extraction are pending.
