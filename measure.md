side stem: 1.7mm
main stem: 5mm
flat height: 14.1mm
flat width: 14.7mm
height: 5.9mm
inner stem hold: 1.5mm

# check against footprint `Gateron_KS33_Magnetic_Jade`

origin: main stem center, switch bottom view; switch opened for measuring

| what | measured | footprint | verdict |
|---|---|---|---|
| stem center to magnet center | 4.3mm | 4.30mm | match |
| magnet side | opposite LED window | opposite LED window (y +4.3, LED y -5.8) | match |
| side peg center to magnet center | ~6.8mm (hard to reach) | 6.65mm | ok, within measuring error |
| side pegs inner to inner | ~8.8mm | 8.45mm | - |
| side pegs outer to outer | 12mm | 11.85mm | - |
| side peg spacing, center to center | 10.0mm direct, 10.4mm from edges | 10.15mm | inconclusive, datasheet value between both readings |
| side peg diameter, from edges | 1.6mm | hole 1.7mm | 0.1mm clearance |
| main stem diameter | 5mm | hole 5.2mm | ok |
| housing | 14.1 x 14.7mm | datasheet bottom 14.0, top 14.6 | ok |

sensor position confirmed: no PCB change for the magnet

side pegs: test fit 1 switch on bare PCB when boards arrive; if it binds, shave or clip pegs, plate locates the switch anyway

# damping

- non magnetic damper (felt, Sorbothane, silicone, PORON) does not affect sensing; nothing ferrous
- bottom out damper costs travel (3.5mm total) and bottom out flux; per key calibration absorbs it
- keep dampers thin: 0.3-0.5mm per side
- check: caliper depth rod, travel before and after damping
