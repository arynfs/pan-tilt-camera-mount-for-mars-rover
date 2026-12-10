# Pan Tilt Camera Mount for Mars Rover

A small pan/tilt camera mount for a Mars rover project, built around two MG90S micro servos and a 6810-2RS thin-section bearing. This is version 11 of the design. The parts were modelled in SolidWorks and printed in plastic. This repo has the CAD source and the STL files for printing.

## How it works

The base servo turns the inner plate of the bearing, which gives the pan motion. The 6810-2RS bearing carries the weight of the upper parts, so the servo shaft only has to supply torque and does not take the side load. The U bracket sits on top of the bearing plate and holds the second servo, which tilts the camera plate.

## Folder layout

```
Camera MountV11/
├── Camera Mount.SLDASM        full assembly (open this first)
├── Bearing Inner PLate.SLDPRT plate fixed to the bearing inner ring
├── MG90s Plate.SLDPRT         base plate that holds the pan servo
├── U Bracket.SLDPRT           tilt bracket on top of the bearing
├── plate.SLDPRT               camera plate
├── Part1.SLDPRT               spacer / small fitting part
├── Servo-MG90S.SLDPRT         MG90S servo model (reference only)
├── Microservo horn.SLDPRT     servo horn models (reference only)
├── Microservo horn2.SLDPRT
├── MG90S horn 2.STEP
├── 6810 Bearing/              68102RS bearing model (balls, rings, seal)
└── Cam_Mount_v11_stl/         STL exports of the printed parts
```

## Parts to print

All STL files are in `Cam_Mount_v11_stl/`:

| File | Qty |
|---|---|
| Bearing Inner PLate.STL | 1 |
| MG90s Plate.STL | 1 |
| U Bracket.STL | 1 |
| plate.STL | 1 |
| Part1.STL | 1 |

PLA or PETG should both work. Check the hole sizes against your own printer before printing the whole set, since the servo and bearing fits are tight.

## Bought parts

| Part | Qty |
|---|---|
| MG90S micro servo (metal gear) | 2 |
| 6810-2RS bearing (50 x 65 x 7 mm) | 1 |
| M2 / M3 screws for the servo and plates | as needed |
| Servo driver or microcontroller (Arduino, ESP32 etc.) | 1 |

## Opening the files

The assembly needs SolidWorks (made in a 2024-2025 version, older versions may not open it). If you do not have SolidWorks, the STL files open in any slicer and the STEP horn file opens in most CAD programs.

## Status

This is version 11 of the design. The servo control code is not part of this repo.
