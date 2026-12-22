# PROX_SENSOR

Flexible capacitive proximity sensor PCB for wearable on-body detection. The design uses an Azoteq IQS7223C sensor IC and two sensing areas with separate reference electrodes.

<p align="center">
  <img src="docs/pcb-3d-perspective.png" alt="3D view of the PROX_SENSOR flexible PCB with two sensing electrodes, IQS7223C and an eight-contact FPC tail" width="850">
</p>

<p align="center"><em>Altium Designer 3D render of the component and electrode side.</em> <a href="docs/pcb-3d.png">Full bottom view</a></p>

## Hardware overview

- IQS7223C001QNR in a 3 x 3 mm QFN-20 package
- Two copper layers, with sensing electrodes and assembled components on the bottom side
- Two sensing electrodes (PAD1 and PAD2) and two reference electrodes (REF1 and REF2)
- Eight-contact FPC tail with 0.50 mm pitch
- I2C interface, RDY interrupt, and MCLR reset
- Electrodes support self-capacitive or mutual-capacitive sensing configurations, as shown in the schematic

| Electrode | IC connection | PCB net |
| --- | --- | --- |
| PAD1 | CRx0 (pin 5) | SNS_PAD1 |
| REF1 | CRx1/CTx1 (pin 6) | SNS_REF1 |
| PAD2 | CRx2 (pin 7) | SNS_PAD2 |
| REF2 | CRx3/CTx3 (pin 8) | SNS_REF2 |

## Schematic

[![PROX_SENSOR schematic showing the FPC interface, two capacitive sensing channels and reference electrodes, and IQS7223C power and communication connections](docs/schematic.png)](docs/schematic.png)

Click the schematic to view it at full resolution.

## Design files

| File | Purpose |
| --- | --- |
| [FPC_PROX_SENSOR.PrjPcb](FPC_PROX_SENSOR.PrjPcb) | Altium project |
| [FPC_PROX_SENSOR.SchDoc](FPC_PROX_SENSOR.SchDoc) | Schematic |
| [FPC_PROX_SENSOR.PcbDoc](FPC_PROX_SENSOR.PcbDoc) | PCB layout |
| [FPC_PROX_SENSOR.SchLib](FPC_PROX_SENSOR.SchLib) | Project schematic symbols |
| [FPC_PROX_SENSOR.PcbLib](FPC_PROX_SENSOR.PcbLib) | Project footprints |
| [FPC_PROX_SENSOR.OutJob](FPC_PROX_SENSOR.OutJob) | Output generation configuration |

## Open the design

Open `FPC_PROX_SENSOR.PrjPcb` in Altium Designer 26. The project includes its local symbol and footprint libraries. Compile the project and open the schematic or PCB to inspect the design.

## Fabrication and assembly

This repository contains the editable design snapshot. Four schematic electrode symbols are implemented as copper features on the PCB. Generate fresh Gerber, NC Drill, BOM, and pick-and-place files from the current project for a manufacturing release. Confirm the polyimide/coverlay and stiffener specification, design rules, and BOM parameters with the selected FPC manufacturer.

## Reference

[Azoteq IQS7223C product documentation](https://www.azoteq.com/product/iqs7223c/)
